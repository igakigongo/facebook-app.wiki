## Associations

After scaffolding the application I add the models and run the migrations accordingly. I have finally come up with the following models, but you can refine them to suit your needs.

For a more fine-grained process, you can follow the commits' history since everything is introduced gradually.

### User
This is the base model for the application - everything revolves around the user.

```ruby
require 'digest/md5'

class User < ApplicationRecord
  # devise modules
  # :omniauthable
  # :confirmable,
  devise :database_authenticatable, :lockable, :registerable,
         :recoverable, :rememberable, :timeoutable, :trackable, :validatable
  devise :omniauthable, omniauth_providers: %i[facebook]

  # associations
  has_many :likes, dependent: :destroy
  has_many :posts
  has_many :friendships, dependent: :destroy
  has_many :friends, through: :friendships

  # callbacks
  before_save :transform_email, :create_image_url

  # validations
  validates :date_of_birth, presence: true
  validates :first_name, presence: true
  validates :gender, presence: true
  validates :surname, presence: true

  # helpers
  def full_name
    "#{first_name} #{surname}"
  end

  def friend_with?(other_user)
    Friendship.confirmed.where(user: self).where(friend: other_user).exists?
  end

  def pending_friend_request_to?(other_user)
    Friendship.pending_requests.where(user: self).where(friend: other_user).exists?
  end

  def pending_friend_request_from?(other_user)
    Friendship.pending_requests.where(user: other_user).where(friend: self).exists?
  end

  def pending_friend_requests
    0
  end

  def self.from_omniauth(auth)
    where(provider: auth.provider, uid: auth.uid).or(where(email: auth.info.email)).first_or_create do |user|
      user.email = auth.info.email
      user.password = Devise.friendly_token[0, 20]
      user.first_name = auth.info.name.split.first
      user.surname = auth.info.name.split.last
      user.gender = 'custom'
      user.date_of_birth = 100.years.ago
    end
  end

  def self.new_with_session(params, session)
    super.tap do |user|
      data = session['devise.facebook_data']
      if data && session['devise.facebook_data']['extra']['raw_info']
        user.email = data['email'] if user.email.blank?
      end
    end
  end

  protected

  def create_image_url
    hash = Digest::MD5.hexdigest(email)
    self.image_url = "https://www.gravatar.com/avatar/#{hash}"
  end

  def transform_email
    self.email = email.downcase
  end
end
```

### Friendship

Defines an association between a user and a friend
```ruby
class Friendship < ApplicationRecord
  # associations
  belongs_to :user
  belongs_to :friend, class_name: 'User'

  # scopes
  scope :confirmed, -> { where(confirmed: true) }
  scope :pending_requests, -> { where(confirmed: false) }

  # validations
  validates :user, presence: true
  validates :friend, presence: true, uniqueness: { scope: :user }
  validate :reflexiveness

  # confirm a relationship
  # create the other relation (friend as me -> user as other)
  def confirm
    transaction do
      update(confirmed: true)
      Friendship.create(confirmed: true, friend: user, user: friend)
    end
  end

  # end a relationship
  # destroy both relations [(friend, user), (user, friend)]
  def terminate
    transaction do
      destroy
      @other = Friendship.find_by(friend: user, user: friend)
      @other&.destroy
    end
  end

  # helper methods
  def self.confirmed_friends_for(user)
    confirmed.where(user: user).map(&:friend)
  end

  private

  # validate self-referencing
  def reflexiveness
    errors.add(:friendship_is_reflexive, 'you can not be a friend to yourself') if user == friend
  end
end
```

### Post

Defines information that a user can post on their timeline

```ruby
class Post < ApplicationRecord
  # associations
  belongs_to :creator, class_name: 'User', foreign_key: 'user_id'
  has_many :comments
  has_many :likes, as: :likeable, dependent: :destroy

  # helper methods
  def self.for_users_timeline(user)
    where(user_id: user)
      .or(where(user_id: Friendship.confirmed_friends_for(user)))
      .includes(:creator).order(updated_at: :desc)
      .includes(comments: [:commentor])
      .includes(:likes)
  end

  # validations
  validates :text, presence: true, allow_blank: false
end
```

### Comment

```ruby
class Comment < ApplicationRecord
  # associations
  belongs_to :commentor, class_name: 'User', foreign_key: 'user_id'
  belongs_to :post
  has_many :likes, as: :likeable, dependent: :destroy

  # validations
  validates :text, presence: true, allow_blank: false
end
```
### Like
Used to store information about what likeable items a user is associated with

```ruby
class Like < ApplicationRecord
  belongs_to :likeable, polymorphic: true
  belongs_to :user

  def self.dislike(user, resource_type)
    like = resource_type.likes.find_by(user: user)
    like.destroy
  end

  def self.like(user, resource_type)
    raise ArgumentError, 'resource cannot be null' unless resource_type

    resource_type.likes.create(user: user)
  end
end
```

