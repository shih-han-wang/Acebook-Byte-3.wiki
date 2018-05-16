# Day 1: Tuesday 9th May

## Standup

We first spent some time to set up the project as per coach requirements.

We decided to do some initial research for the first few hours to get some idea of what needs to be implemented for the project. We have recorded all tasks on waffle.io for the GitHub integration, as all of us has used Trello for the last two weeks.

Our first tasks we've split up is to look into some of the main technologies that we will have to use. We used the Maker's premade Trello Board as a good start for objectives to cover.

## Progress

After getting the basics like `rubocop` and `simplecov` installed, we focused on working through implementing Travis CI. We came to a summary that Travis CI is a virtual testing environment that takes in a repo and tries to run everything. In order to get this to work for the repo at it's current state, we needed to get Travis CI to make the required databases on it's virtual environment.

We made a `.travis.yml` file, and then added some dependency information as well as command line stuff that we did when we manually set everything up.

## Retro

Possibility of pairing came up as a topic, but we've agreed that it might not be viable until we're writing logic? We can ask the coach on this.

Good that we've set deadlines for when to stop research and start writing code, as it is easy to simply keep doing a load of reading.

### Things to do in Day 2:
* Setup Heroku
* Setup Docker
* Research Active Record for RoR MVC.
* Maybe look into applying rails application for user login/logout.

Meet up at 9.30am for Day 2 Stand-up!

---

# Day 2: Wednesday 10th May

## Daily Surgery

### What is the difference between a CI and a Docker???

Travis autoruns the test. Docker wraps everything into a container. Project has a lot of dependencies. In order to work on the project we need to have all the correct dependencies. Instea of using our local machines, we can use a virtual machine and pull the container that has the correct dependencies.

### Testing

Unit tests (isolated) should cover 100% of the codebase.
Integration tests (are like unit tests, but involves integrating different components together.
Controller tests.
Feature tests (testing from the user's perspectives).

In rails, we only do unit tests and feature tests, as feature tests also cover integration and controller tests.

A controller test focuses on the response results, but in rails apps we only care about the feature testing that focuses on what the client side sees.

Models come in as part of the unit test. Models will have the logic that's required to manipulate data that the app needs.
`ActiveRecord` is a gem that turns ruby methods and classes into SQL commands.

Rails auto-generates controller and models tests.
Rails also requires all files!!

`puts object.active_record_method.to_sql`: The `.to_sql` method can be used to check what the ActiveRecord method does in SQL.

### Does the repo owner need to setup Heroku?

Heroku repo needs to have collaborators assigned by the creator.
Travis CI passing can then deploy to Heroku, or it can wait for CI to pass on GitHub before deploying to Heroku from GitHub.

## Standup

We agreed that we will work on setting up Heroku, linking it to Travis or Github, and then setting up a Docker afterwards.

## Progress

### Heroku setup

We set up Heroku using Shih Han's machine and account. We initially thought that we had some errors in getting it up, but realised that we were deploying something that has no homepage. We specified the route `/post` and verified that it worked.
We also verified that the Heroku database is working, and we figured out that we can access it via `heroku pg:psql`.

We have managed to get the Heroku repos to link to our local machine remotes.

Ed the coach helped explain a lot in regards to Git/GitHub workflow, and how that integrates to Travis CI automated testing and Heroku pipeline review app triggers. He also explained a little bit how Rails sorts out the routing.

## Retro

* We had some issues with finding the right commands/syntaxing in the `app.json` file that the different Heroku environments uses. We need to be able to setup databases in each.
* We decided to look into integrating docker at a later stage.
* We should spend some time to read into how Rails work.
* After this reading, we can start on implementing user stories tomorrow.

---

# Day 3: Thursday 10th May

## Daily Surgery

### Where do we go from where we are right now?

* Look into the list of features that we need to add to the project
* Choose one of those features and then break that down into smaller problems in a diagram
* Once there is a problem that's easy enough to solve, take that problem and start the TDD cycle.

## Standup

* We have decided that we have a solution with database integration with different Heroku environments, so we do not need to configure the `app.json` file to do this manually. 

As a reminder, the manual command we need to run is `heroku run rake db:migrate --app heroku-environment-name`.

## Progress

### Setting up Devise

As the Devise documentation is extremely good, we followed the set-up instructions. This sorted out the routing,  ORM/database migration

#### Managing databases within Devise using Active Record

When we have setup the database migration, it would use the migration file once and then never use it again.
`rails g migration filename` creates a migration file. We can add setup instructions. From there, we can run the migration to carry out the changes to the database.

#### Testing the sign up/login/logout

We went into the test environment set up on Heroku to try out the features provided by Devise. We realised that the blue background we had made it really difficult to see any buttons on the page. We changed the webpage to grey instead!

We've noticed that when we try to logout, we can't do it. Devise seems to create routes for sign up and sign in, but not for signing out (deleting sessions).

## Retro

We asked Ed for some feedback, and he said that we should switch around our process of learning: Do then document instead of reading then doing. The documenting will help us refer to revelations that we had in regards to our experiments.

Tomorrow, we feel like we would want to continue with fleshing out the feature of logging out of AceBook.

# Day 4 Friday 11th May

## Standup

We decided to split off: Jihin will look into the auto-migration issue with Heroku for 20 minutes, Shih Han and Irbe will look into the implementation of logging out. Once one thing has been done, we can join together on the incompleted task and mob it to completion.

## Progress

### Auto-migration when creating a test environment via pull requests

We previously thought that we needed to add the commands in the `app.json` file.

[Mentalized: Rails migrations on Heroku Deploy](https://mentalized.net/journal/2017/04/22/run-rails-migrations-on-heroku-deploy/)

It turns out that we need to edit the `Procfile` so that it knows that it prepares the app before release.

Password: 123456
Email: test2@gmail.com

User with a username:
Username: TestUser
Email: testingagain@gmail.com
Password: TestTest123

# Day 5, Monday 14th May 

## Standup
We have a backlog of tasks to be finsihed over a 2 days sprint. We have spent some time splitting tasks into smaller units and classifying them by importance. We started the day with reviewing user signout that we semi-finished last week. We will now work on small tasks individually- Jihin will add date and time to posts, Shih Han will work on adding user ids to posts and Irbe will work on storing usernames.

## Progress

### Adding date and time to post view -Jihin
A line within the `@posts.each do` loop has been added to the `index.html.erb` file. This takes the information from the relevant database column name. Right now I have `updated_at` showing. Later on we can have an if statement to show `created_at` if both column time and date is the same, and if not, show `updated_at`.
We can also use the same method to show usernames for the posts.


# Day 6 Tuesday 15th May

## Progress

We've managed to implement edit and delete onto the posts, and also included some basic restrictions to prevent other users from accessing that stuff:
* An `if` statement that checks if the `current_user.id` matches the post's user_id. If it's true, it'll allow access to the edit page(stops someone from manually accessing the `/post.id/edit` page. If false, it'll reload the post page, effectively stopping access from the edit page.
* `if` statement checks `current_user.id` with post.user_id. If true, it'll display the edit and delete links for the current user.

## Standup @ 2.30pm

Unfortunately Irbe couldn't come in today. Strangely we had good timing where Ed posted a new urgent requirement. Shih Han and Jihin merged our work to the master branch after verifying our changes work, and then went onto discussing the user wall requirement that was set.
We decided that we need to get the `:user_id` routes sorted out first, and then editing the references to wall for the posts table.

Jihin will try and look into Bootstrap while Shih Han looks into a possible solution to the wall routing.

# Day 7 Wednesday 16th May

## Workshop

We went through the process of estimating the cards for Ed's new urgent requirements. With that, we also reviewed the waffle-board usage. We've realised that we did not use the estimation feature of the website much, and that we should really try to estimate as much as possible. One group did estimation by catagorising "easy", "medium" and "hard" just to simplify the process. 
After the workshop, we got some help from Eddie the coach. We filled him in with the progress of our group, and then where we were stuck at.
There was some confusion with how some of the new urgent requirements would be fulfilled. Eddie thought that we should try to ensure that we understand the user's requirements before translating them into more technical specifications.

We also went through how some of the RSpec testing works, as we have not applied any testing so far. It was agreed with Ed that we should finish off any code that we were writing, and then from here on out, TDD everything.

## Standup

The standup was mainly filling in Irbe with what has happened over the last day and a half and then touch base with what needed to be done.