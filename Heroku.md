# Heroku
- [Rails Hosts: Amazon AWS vs. Digital Ocean vs. Heroku vs. Engine Yard](https://www.airpair.com/ruby-on-rails/posts/rails-host-comparison-aws-digitalocean-heroku-engineyard)

## Getting Started with Rails 5.x on Heroku
- https://devcenter.heroku.com/articles/getting-started-with-rails5

### [Local workstation setup](https://devcenter.heroku.com/articles/getting-started-with-rails5#local-workstation-setup) (macOS)
- [HEROKU TOOLBELT](https://devcenter.heroku.com/articles/heroku-cli)

`brew install heroku/brew/heroku`

### [Deploy your application to Heroku](https://devcenter.heroku.com/articles/getting-started-with-rails5#deploy-your-application-to-heroku)

`heroku create`

```
$ heroku create
  Creating fierce-sierra-3668... done, stack is cedar
  http://fierce-sierra-3668.herokuapp.com/ | git@heroku.com:fierce-sierra-3668.git
  Git remote heroku added
```

### Verify that the remote was added to the project by running:

`git config --list | grep heroku`

### The next step is to deploy your Rails app, which is done merely by pushing your code to the Git remote that was automatically configured for you. Deploy your code by running:

`git push –u heroku master`

### [Migrate your database](https://devcenter.heroku.com/articles/getting-started-with-rails5#migrate-your-database)

`heroku run rake db:migrate`

- check heroic db, run:
`heroku pg:psql`

### [Visit your application](https://devcenter.heroku.com/articles/getting-started-with-rails5#visit-your-application)

### [For an existing Heroku app](https://devcenter.heroku.com/articles/git#for-an-existing-heroku-app)
If you have already created your Heroku app, you can easily add a remote to your local repository with the heroku git:remote command. All you need is your Heroku app’s name:
`heroku git:remote -a thawing-inlet-61413`

### Auto-migration when creating a test environment via pull requests

We previously thought that we needed to add the commands in the `app.json` file.

[Mentalized: Rails migrations on Heroku Deploy](https://mentalized.net/journal/2017/04/22/run-rails-migrations-on-heroku-deploy/)

It turns out that we need to edit the `Procfile` so that it knows that it prepares the app before release.