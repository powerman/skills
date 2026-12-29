# Integration Tests

These rules are for tests which need a running service (e.g. a database).
Some of them depend on who works on the project:

- An open source library or application has occasional contributors.
  They must be able to work without the service, Docker and mise,
  so its integration tests are opt-in.
- A private service (or a public example of one) has permanent developers,
  who are ready to set up a full development environment.
  So its integration tests may always run, without a switch,
  and use the same variables as the service itself.

The service may be local (usually from `docker-compose.yml`)
or a third-party one (e.g. a test account of Stripe).
In the latter case there is nothing to start and to wait for, but all other rules are the same.

Examples use an open source project `foo` and MySQL.

## Switch

This section is for opt-in tests.

- A test runs if the variables which it needs to use the service are set.
  Usually it is a single `FOO_TEST_<SVC>_URL`.
- Do not add a separate flag:
  a test must depend on what it really can't work without, not on something unrelated.
- Tests of each service are enabled separately, so services do not share variables.
- If a test needs several variables, any of them enables it and makes the others required:
  then a forgotten variable fails the test instead of skipping it.
  Do not count a variable which may be set for another reason:
  it would enable tests which the user did not ask for.
  E.g. `PG*` are fine for an application, because its start is a request to use them,
  but `go test` is not such a request.
- Do not use a build tag: tests which are not compiled by default break unnoticed.
- If a test is enabled but the service is not available, the test must fail,
  otherwise nobody notices that it does not run.
- Skip in the test (by a helper), not in `TestMain`:
  the latter also skips unit tests of the package, and `go test` reports the package as `ok`.
- CI always enables all tests, but only in a job which has the service.
  The exception is a third-party service:
  its secrets are not available in pull requests from forks.
- Use a URL, not a DSN of the driver, because `dockerize` needs the URL too.
  Add params to the URL if their defaults differ between `dockerize` and the driver.
  E.g. without `?sslmode=disable` a PostgreSQL server without TLS is ready for `dockerize`,
  but not for `lib/pq`.

## Tests

- When possible, each test should create its own temporary database
  (e.g. by `EnsureTempDB` of `powerman/mysqlx` or `powerman/pqx`):
  then tests run in parallel and do not touch existing data.
  The name of the database must contain the import path of the package and `t.Name()`,
  because `go test ./...` also runs tests of different packages in parallel.
  `EnsureTempDB` adds the path of its caller by itself and shortens a long name safely.
- Use `TestMain` for setup only if several tests share an expensive resource.
  When you move setup out of it, keep `TestMain` itself:
  `testinit.Main` and `check.TestMain` also print statistics of `check`.
- Limit the time to connect:
  with a wrong address the test must fail with a clear error, not hang.
  `EnsureTempDB` does it by itself.
- The error must be clear without documentation: tell which variable to check,
  because the address alone does not tell where it comes from.
  Do not show the password from the URL:
  e.g. an error of `url.Parse` contains it,
  but errors of `mysqlx.ParseURL` and `pqx.ParseURL` do not.
- Caching of results by `go test` is fine, do not disable it.

E.g. a package which works with a database usually needs only one short helper:

```go
package dal_test

const envURL = "FOO_TEST_MYSQL_URL"

// testConfig returns config of the MySQL server for integration tests.
// It skips the test if integration tests with MySQL are not enabled.
func testConfig(t *check.TB) *mysql.Config {
    t.Helper()

    url := os.Getenv(envURL)
    if url == "" {
        t.Skip("set " + envURL + " to run this test, e.g. mysql://test:test@127.0.0.1:13306/gotest")
    }
    cfg, err := mysqlx.ParseURL(url)
    t.Nil(err, "bad "+envURL)
    return cfg
}

func TestRepo(tt *testing.T) {
    tt.Parallel()
    t := check.Must(tt)

    cfg, cleanup, err := mysqlx.EnsureTempDB(t.Context(), t.Name(), testConfig(t))
    t.Nil(err, "check "+envURL)
    t.Cleanup(func() { t.Nil(cleanup()) })
    // …
}
```

With `pqx` everything is the same, except the type of config.

## Variables

- Do not repeat values: docker compose, `services:` and `FOO_TEST_MYSQL_URL` get
  the port, login, password and database name from `_foo_mysql_…`
  (see the `env-var-naming-policy` skill about names).
- `mise.toml` sets them by `default`, so CI may use other values.
- In an open source project the port has no default anywhere,
  and docker compose fails without it:
  the standard port of a contributor is often used by another server.
  In examples use a port below 32768, because higher ones are used by outgoing connections.
  A private service has default ports in `mise.toml`:
  it often has too many of them to ask each developer to choose.
- `mise.local.toml` replaces whole variables of `mise.toml`:
  templates in `[env]` of `mise.toml` do not see variables from `mise.local.toml`,
  so a variable built from a replaced one must be set in `mise.local.toml` too.
  Do not work around this by `tools = true`: it was tried and abandoned because of problems.

## mise tasks

```toml
[tools]
# Utility to simplify running applications in docker containers.
'github:powerman/dockerize' = 'latest'

[env]
_foo_mysql_auth_login = { default = 'test' }
_foo_mysql_auth_pass = { default = 'test' }
_foo_mysql_db_name = { default = 'gotest' }

[tasks.'test:go']
depends = ['wait:mysql']

[tasks.'cover:go:generate']
depends = ['cachedir', 'wait:mysql']
run = '''
: "${FOO_TEST_MYSQL_URL:?must be set, because coverage needs integration tests}"
…
'''

[tasks.'wait:mysql']
description = 'Wait for MySQL if integration tests are enabled'
hide = true
quiet = true
run = 'dockerize -wait-list "$FOO_TEST_MYSQL_URL" -timeout 60s'
run_windows = 'dockerize -wait-list "{{env.FOO_TEST_MYSQL_URL | default(value="")}}" -timeout 60s'
```

- Wait by `dockerize` with the URL used by tests: it logs in as the same user to the same database.
  An open port or a healthcheck of the container do not prove that the service is ready.
  Update `dockerize` in `mise.lock` if it does not support the scheme of the URL
  (`postgres://` needs 0.26.0).
- `-wait-list` accepts an empty value, so the task needs no condition when tests are disabled.

## docker-compose.yml

It is only a convenient way to get the service, so tasks must not start it:
the user may have another server, and CI may have no Docker.

```yaml
configs:
  mysql-grant:
    # MYSQL_USER has access only to MYSQL_DATABASE, but tests create own databases.
    content: |
      GRANT ALL ON `${_foo_mysql_db_name:?}%`.* TO '${_foo_mysql_auth_login:?}'@'%';

services:
  mysql:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: '${_foo_mysql_auth_pass:?}'
      MYSQL_USER: '${_foo_mysql_auth_login:?}'
      MYSQL_PASSWORD: '${_foo_mysql_auth_pass:?}'
      MYSQL_DATABASE: '${_foo_mysql_db_name:?}'
    ports:
      - '127.0.0.1:${_foo_mysql_addr_port:?}:3306'
    configs:
      - source: mysql-grant
        target: /docker-entrypoint-initdb.d/grant.sql
    healthcheck:
      # Temporary server used to initialize a new database is available only by the socket,
      # which is used for localhost.
      test: ['CMD', 'mysqladmin', 'ping', '-h', '127.0.0.1']
      start_period: 60s
      start_interval: 1s
      interval: 60s
```

- The port is published only on 127.0.0.1, because everyone knows the password.
- PostgreSQL needs no init script: `POSTGRES_USER` is a superuser.
  Its temporary server is also available only by the socket,
  so use `pg_isready -h 127.0.0.1` with the user and the database.
- The healthcheck only shows problems in `docker ps`, so it is frequent only during the start.

## GitHub workflow

```yaml
env:
  _foo_mysql_auth_login: root
  _foo_mysql_auth_pass: test
  _foo_mysql_db_name: gotest

jobs:
  main:
    services:
      mysql:
        image: mysql:8
        env:
          MYSQL_ROOT_PASSWORD: ${{ env._foo_mysql_auth_pass }}
          MYSQL_DATABASE: ${{ env._foo_mysql_db_name }}
        ports:
          - 3306:3306
    steps:
      # …
      - run: echo "FOO_TEST_MYSQL_URL=mysql://$_foo_mysql_auth_login:$_foo_mysql_auth_pass@127.0.0.1:3306/$_foo_mysql_db_name" >> "$GITHUB_ENV"
      - run: mise run ci
```

- Keep it possible to run tests on CI without docker compose, unless some service requires it:
  it needs Docker inside a job, and some CI make it hard (e.g. Docker-in-Docker in GitLab).
- What to use on GitHub, `services:` or docker compose, depends on the project.
  E.g. if some services exist only as Docker images and there is no other way to run them,
  it is easier to start all services by docker compose.
- `services:` start before checkout, so they can't use an init script from the repo.
  So tests of MySQL may use `root` here even if they use a regular user locally:
  this also tests both kinds of privileges.
- `services:` need no healthcheck, because `wait:mysql` waits for them.
- A step builds the URL, because `env` of a job can't refer to `env` of the workflow.
  `ports` can't too, so the standard port is hardcoded: nobody changes it on CI.

## Documentation

README is read to decide whether the project fits,
so where to describe how to run integration tests depends on whether they matter for this:

- Usually they do not (e.g. for users of a library), so describe them in `TESTING.md`.
- A public example of a project is also read to learn what it is like to work on such a project,
  including its tests, so describe them in README.

Describe there only privileges which tests really need: they depend on the service.
Do not describe there what a clear error tells anyway.

````markdown
# Testing

Integration tests are skipped unless `FOO_TEST_MYSQL_URL` is set to the URL of a MySQL server
whose user is allowed to create and drop databases
with names starting with the database name from this URL.

To run them with MySQL from `docker-compose.yml`:

1. Install [mise](https://mise.jdx.dev/getting-started.html).
2. Add `mise.local.toml` to your global git ignore (by default it is `~/.config/git/ignore`),
   because this file contains only your own settings.
3. Create `mise.local.toml` with any free port:

   ```toml
   [env]
   _foo_mysql_addr_port = '13306'
   FOO_TEST_MYSQL_URL = 'mysql://{{env._foo_mysql_auth_login}}:{{env._foo_mysql_auth_pass}}@127.0.0.1:{{env._foo_mysql_addr_port}}/{{env._foo_mysql_db_name}}'
   ```

4. Start MySQL:

   ```bash
   mise x -- docker compose up -d
   ```
````
