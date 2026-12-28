---
name: env-var-naming-policy
description: 'Policy for names of environment variables, the same for all projects of one owner (the user or their company) in any language — `FOO_…` for the application vs `_foo_…` for the tooling around it, project prefix, scope of an application in a monolith or microservices, common ends like ADDR_PORT and AUTH_PASS, and when to use standard variables like PGHOST instead of own ones. Use it whenever you add, rename or review an environment variable in code, tests, scripts, mise.toml, docker-compose.yml, .env, a Dockerfile, CI or docs, add a config option which is set by a variable, or add a service (e.g. a database) which needs an address and credentials — even if the user only says "make the port configurable" or "add postgres to docker compose". Do not use it in somebody else''s projects, including forks of them, or to just use existing variables.'
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents.
metadata:
  author: powerman
  version: '0.1.0'
---

# Names of Environment Variables

This policy is a scheme of names for variables which a project introduces.
Another scheme may be just as good, but this choice is already made
for all projects of one owner (the user or their company),
so there is no need to think about it again in each of them.

It does not apply to somebody else's project, including a fork of it:
keep existing names there and give new ones in the evident style of that project.

A name tells whose variable it is and what its value is,
so segments go from the general to the particular:

```text
<PROJECT>_[<SCOPE>_]<VAR>[_<SUFFIX>][_<VARIANT>]    FOO_X_MYSQL_ADDR_PORT
_<project>_[<name>_]<var>[_<suffix>][_<variant>]    _foo_mysql_addr_port
```

`<PROJECT>` is the name of the project or its short form.
It is required, because a developer has variables of several projects in one environment.
Only a variable which would go away together with mise may omit it, e.g. `_scripts_bin`:
it is set only in `mise.toml` and read only by what mise starts,
and mise gives each project its own value.

Code must not depend on how variables are set:
it may be `mise.local.toml`, a command line or means of CI.

## Variables of tools and libraries

Names defined by a tool or a library stay as they are
(`CAROOT`, `GOFLAGS`, `PGHOST`).

An application may support such variables in addition to its own ones,
e.g. `PG*`, which a database driver reads anyway.
If all it needs is to connect to PostgreSQL, use only `PG*` and do not introduce own variables:
users already know them, and the same values work for `psql` and other tools.

## Application or tooling

The underscore at the beginning and the case of the whole name
separate the application from its environment (dev from ops):

- `FOO_…`: the variable belongs to the application, including code of its tests.
- `_foo_…`: it belongs to the tooling around the application:
  CI, docker compose, mise, build scripts, the template engine of configs.
  This includes pieces from which other variables are built, even ones of the application.

To find the side, imagine that the tooling is replaced by another one:
variables of the application stay, and the rest go away with the tooling.
Tooling may use variables of the application too (e.g. to pass them to it),
this does not change their names.

Work on the application and work on the tooling are different tasks,
and these names let you ignore all variables of the tooling during the former.
Both differences of `_foo_…` from `FOO_…` are needed:

- The underscore makes the names really different.
  Case alone is not enough, because it is ignored in names of variables on Windows:
  `foo_mysql_addr_port` and `FOO_MYSQL_ADDR_PORT` are the same variable there.
  It also means the same as in `_<APP>` below:
  the variable is private, so the application must not use it.
- Lower case makes the difference obvious, a single underscore in `_FOO_…` is easy to miss.

In a name of the tooling `<name>` replaces `<SCOPE>`: it tells which part of the tooling
the value is for, usually it is the name of a service in `docker-compose.yml`.
It is omitted if the value is not for a single part (`_foo_user`, `_foo_seed`).
The rest of the name follows the same rules as for the application.

E.g. `_foo_mysql_addr_port` is the port published by docker compose,
and `FOO_X_MYSQL_ADDR_PORT` is the port to which the application connects.
They are often equal on the host of a developer, but not in a container or in production.

## Scope

Only a project with isolated parts (embedded applications, modules, microservices)
needs `<SCOPE>`:
without it nobody can tell which of them use the variable and which are allowed to.
Other projects omit it: `FOO_MYSQL_ADDR_PORT`.

Values common to all applications:

- No scope: a value of the project itself (`FOO_TLS_CA_CERT`).
- `X` (short for "external"): a value of an external service (`FOO_X_MYSQL_ADDR_HOST`).

Own values of one application:

- `<APP>`: others may use it too (`FOO_AUTH_ADDR_PORT`).
- `_<APP>`: others must not use it, e.g. a secret or an internal setting.
  It results in two underscores: `FOO__AUTH_SECRET`.

So settings of one external service may have different scopes:
several applications may use the same database server at `FOO_X_MYSQL_ADDR_HOST`,
but each of them has its own `FOO__<APP>_MYSQL_AUTH_LOGIN`.

`MAIN` is `<APP>` for own values of the binary which embeds the applications:

- `FOO_MAIN_ADDR_PORT` is the port where it serves its metrics and health check.
- `FOO__MAIN_TEST_E2E` tells its integration tests
  to use other services of the same owner too, not only the embedded applications.

### Reusable applications

Code of an embedded application should know only the part of the name after `<PROJECT>_`,
and the project which embeds it adds the prefix
(e.g. by `envprefix` of Kong in `main` of a Go project).
Otherwise the application can't be reused in another project.
If there is no technical way to do this in some place (e.g. in tests),
use the full name there, but do not let it spread to other code.

## Value

`<VAR>` is the name of the value, it may have several segments:

- If only tests use the value, the first segment is `TEST`.
- Next goes the name of the external service, if the value is about it:
  `FOO_TEST_MYSQL_URL`, `FOO__AUTH_POSTGRES_AUTH_LOGIN`.
  It is the name of the service itself, not of its driver or client:
  `POSTGRES`, not `PG` or `PQ`.
- If the application has several values of the same kind,
  `<VAR>` also tells which one it is.
  E.g. the only address of the application is `FOO_ADDR`,
  but if it serves different APIs or protocols on different ports,
  they are `FOO_AUTH_ADDR` and `FOO_GRPC_ADDR`
  (`AUTH` is not `<APP>` here, because the project is a single application).

`<SUFFIX>` tells which part of the value it is or in which format.
E.g. `ADDR` is the name of the value (an address), and `_HOST` and `_PORT` are its parts.

`<VARIANT>` tells that the whole variable is the same as the one without it,
but for another consumer. Now there is only one: `INT`, for the internal API.
It goes last, so the main variable and its variant are next to each other in a sorted list
and differ only at the end: `FOO_AUTH_ADDR_PORT` and `FOO_AUTH_ADDR_PORT_INT`.
Use it if the second set of variables repeats the first one (host, port, certificate, …).
A different API or protocol is not a variant, but a part of `<VAR>`:
`FOO_AUTH_GRPCGW_ADDR_PORT`.

Always name the same thing in the same way, whatever the driver or the service calls it.
Common ends of names:

| End of the name                      | Value                                                           |
| ------------------------------------ | --------------------------------------------------------------- |
| `ADDR`                               | `host:port` in one value, either to listen on or to connect to. |
| `ADDR_HOST`, `ADDR_PORT`             | Parts of `ADDR`.                                                |
| `AUTH_LOGIN`, `AUTH_PASS`            | Credentials.                                                    |
| `DB_NAME`                            | Name of the database.                                           |
| `…_URL`                              | Everything needed to connect, in one value.                     |
| `PATH`                               | Path part of a URL.                                             |
| `TLS_CA_CERT`, `TLS_CERT`, `TLS_KEY` | Paths to files.                                                 |
| `…_DIR`                              | Path to a directory.                                            |

If nothing here fits, make a new one in the same way.
