# Project and task management API
Rails backend for projects, tasks, categories, comments and users. Pair it with the [React client](https://github.com/Ali8183/Ruby-on-Rails-with-First-Frontend-Project).

Start with [routes](config/routes.rb), then compare the [controllers](app/controllers) and [models](app/models) to trace each resource.

## Development
Install Ruby and Bundler, configure a local development database in `config/database.yml`, then run the following from the project root.

```sh
bundle install
bundle exec rails db:prepare
bundle exec rails routes
bundle exec rails server
```

Check the users route from the route listing before connecting the client.
