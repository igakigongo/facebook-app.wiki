## Configuring Devise and Facebook OAUTH

Take the following steps to set up Facebook authentication

### 1. Create an application on Facebook
- You are required to open up a developer account on Facebook, visit this [link](https://developers.facebook.com)
- Watch this [video](https://www.youtube.com/watch?v=mT3dFdPMLps) on how to set up the account.
- Follow this [video tutorial](https://www.youtube.com/watch?v=-XME8Q25omQ) on how to set up the application, get an App ID and App Secret.

### Install devise
- Refer to the [devise tutorials](https://github.com/heartcombo/devise#getting-started) on how to install devise
- We will be most interested in the devise config file located in the **`config/initializers`** directory

### Setting up the App ID and App Secret
Open up the **`devise.rb`** and update the following section

### Setting config vars in Heroku
Please visit this [link](https://www.youtube.com/watch?v=XL9cNMMJf7A)




```ruby
# ==> OmniAuth
# Add a new OmniAuth provider. Check the wiki for more information on setting
# up on your models and hooks.
config.omniauth :facebook, ENV['FACEBOOK_APP_ID'], ENV['FACEBOOK_APP_SECRET'], scope: 'email', info_fields: 'email,name', callback_url: '<domain-name>/users/auth/facebook/callback'
```
- you can paste in the APP_ID and APP_SECRET from Facebook, but for more secure deployments, please use Heroku Configs section and read them from the configs section as specified above

- replace the **`domain-name`** in the callback_url section with the actual domain name of your website


