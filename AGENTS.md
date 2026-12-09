# Contributing to Decidim Som Energia

## Code and specs

- Follow Rails and Decidim conventions. Use Ruby from `.ruby-version`, Node.js from `.github/workflows/test.yml`, and the dependencies pinned in `Gemfile.lock` and `package-lock.json`.
- Make Rails changes in the application and JavaScript changes in `app/packs/` or the relevant local npm package under `packages/`. Preserve unrelated working-tree changes and avoid editing installed gems or `node_modules/`.
- Add RSpec coverage in `spec/` for each feature and a regression spec for each bug fix. Exercise the normal entry point with a request or system spec when behavior crosses routes, views, or permissions. Cover organization isolation when a feature reads or changes tenant data.
- Add user-facing strings to the relevant files in `config/locales/`, including Catalan, Spanish, and English. Update Basque or Galician when the affected feature already provides those translations.
- For schema changes, add a Rails migration in `db/migrate/` and regenerate `db/schema.rb` by running the migration.

## Upstream overrides

- Register each upstream override in `spec/lib/overrides_spec.rb`, including Deface overrides, replacement templates, and Ruby patches.
- Record the upstream gem, the file path within the gem, and the MD5 of the original file from the version pinned in `Gemfile.lock`. Use one entry per upstream file. If a dependency update changes a checksum, review the upstream changes and verify the override before refreshing it.
- Run the override spec and a behavior spec that exercises the affected render or execution path.

## Checks before handoff

- Start with focused RSpec examples, then run the affected suites. Run RSpec with `DEBUG` unset and check that local environment setup does not reintroduce it.
- Follow `.github/workflows/test.yml` for PostgreSQL 16, test database setup, and asset compilation. Use `RAILS_ENV=test` for database and asset setup and `CAS_HOST=cas.example.org` for the specs.

  ```sh
  env -u DEBUG CAS_HOST=cas.example.org bundle exec rspec spec/
  ```

- Follow `.github/workflows/lint.yml` for CI lint checks. Run `bundle exec rubocop -P` for Ruby, `bundle exec erblint` with changed template paths, including changed Deface ERB templates, and `npm run lint` for JavaScript in `app/packs/`. For SCSS, use the Stylelint and Prettier scripts in `package.json`.
- Fix offenses introduced by the change. Before handoff, run `git diff --check` and report which checks ran, any failures, and any checks blocked by the local environment.
