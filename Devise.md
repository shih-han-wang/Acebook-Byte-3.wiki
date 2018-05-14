A Ruby gem that handles issues related to user authentication

## Getting started
https://github.com/plataformatec/devise#getting-started

1. gem 'devise', bundle install
2. rails generate devise:install // Runs generator. Will ask for configuration settings
3. rails generate devise <user> // add devise to model (use the name of the users class from app)
4.rails db:migrate, restart app

## Using Devise
### Signing up
https://guides.railsgirls.com/devise
sign_up (Devise::RegistrationsController#create) - Permits authentication keys plus password and password_confirmation

### Adding more fields to database
A good tutorial on adding username to default devise user configuration before_action https://github.com/plataformatec/devise/wiki/How-To:-Allow-users-to-sign-in-using-their-username-or-email-address

