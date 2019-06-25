The gem can be used with Ruby on Rails application.

# Integrate gem

### 1. Add specterr to your Gemfile:

Since, this gem is still not published and in development phase, it needs to be added via `github` URL.

  ```ruby
  gem "specterr", git: "https://github.com/dtreelabs/specterr.git"
  ```

For local development just add URL of the repository as given below.

  ```ruby
  gem 'specterr', path: '/path/to/specterr'
  ```

Perform bundle install to install the gem.
  ```ruby
  bundle install
  ```

### 2. Run install generator to create specterr database configuration file

  ```ruby
  bundle exec rails generate specterr
  ```

This will create file `config/specterr.yml` as given below.

  ```bash
  # config/specterr.yml
  adapter: mysql2
  database: <database_name>
  username: <user_name>
  password: <password>
  host: <hostname>
  port: <port>
  ```

Make necessary credential changes as per your database settings.
Restart your server for the configuration to work.
This will create database and use it to track errors.

# Mount Specterr Web UI

### 1. Add mount command in routes.rb to mount Specterr Web UI

  ```ruby
  require 'specterr/web'
  mount Specterr::Web => '/specterr'
  ```

### 2. Restart the server and visit http://localhost:3000/specterr to see errors tracked.