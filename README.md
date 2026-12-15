# Home Sharing API

A team capstone built with Ruby on Rails 7 and PostgreSQL. The API supports a property rental application where hosts manage listings and availability and guests make reservations.

## Architecture

- [Routes](config/routes.rb) define the versioned /api/v1 endpoints for users, properties, reservations and blocked periods.
- [Controllers](app/controllers/api/v1) handle requests. [Models](app/models) describe properties, addresses, images and bookings. Authentication uses JWTs.
- [OpenAPI specification](swagger/v1/swagger.yaml) documents the API. With the application running, browse http://localhost:3000/api-docs for the local Rswag UI.

![Home Sharing data model](images/Home-Sharing-Project.png)

## Development

Use Ruby 3.1.2 as pinned in .ruby-version, Bundler and a local PostgreSQL instance with a development role allowed to create databases. The project uses a legacy Ruby version. Review compatibility before using it outside local development.

```sh
bundle install
bin/rails db:prepare
bin/rails server
```

Review [database settings](config/database.yml) for local role and database names. Use an isolated local database. Rails can read local overrides such as `RAILS_MAX_THREADS=5`. Keep database passwords and Rails credentials outside version control. If your environment needs encrypted credentials, obtain local development settings privately from the maintainers.

## Testing

```sh
RAILS_ENV=test bin/rails db:prepare
bundle exec rspec
```

Start with [API examples](spec/capybara/controller/api/v1) and [model examples](spec/capybara/models) for reservations, properties and blocked dates. The repository's lint workflow does not substitute for running the database-backed suite.

## Collaboration

This was a collaborative project. See the repository history for individual contributions. The [React client](https://github.com/David-Verde/FInal-Capstone-Project-Front-end) is maintained in a separate repository.
