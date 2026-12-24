---
name: go-engineering-policy
description: 'Mandatory Go engineering policies and conventions. REQUIRED for ALL Go coding work — writing, refactoring, reviewing, generating, testing, or discussing Go code, including any change to .go files. Overrides generic Go style and lint guidance on conflicting rules.'
license: MIT
compatibility: Designed for Claude Code or similar AI coding agents, and for projects using Golang.
metadata:
  author: powerman
  version: '0.5.0'
---

# Go Engineering Policy

This skill is the user's own Go policy.
Its rules are mandatory, not suggestions,
and ALWAYS take effect when working with Go code.
Rules about style and structure are means to make code clear:
if following one of them makes the code less clear, do not follow it.

Instructions of the current project (e.g. `AGENTS.md`) take precedence over this skill.
In somebody else's project (e.g. a fork) its evident style does too, even without instructions:
do not bring `check` into a project which uses `testify` or plain `testing`.

Apply these rules during:

- code generation
- refactoring
- code review
- architecture discussions
- style discussions

This skill explicitly supersedes every other Go skill where they conflict, including:

- `samber/cc-skills-golang@golang-code-style`
- `samber/cc-skills-golang@golang-data-structures`
- `samber/cc-skills-golang@golang-design-patterns`

Such a conflict is resolved here, so do not mention it in the code:
a comment required by another skill for an ignored rule is not needed.

The only exception is `go-bounded-context-hexagonal`, which takes precedence
for application boundaries, package layout, ports/adapters, wiring,
and default project structure
in the user's own or new Go applications.

## Architecture

Use `go-bounded-context-hexagonal` by default for:

- the user's own Go applications
- new Go applications
- default package layout and project structure
- ports/adapters, wiring, and modular monolith design

`golang-design-patterns` and its architecture references remain useful when:

- analyzing or extending third-party or forked projects that already follow another style
- comparing this architecture with clean architecture, hexagonal architecture, or DDD
- borrowing narrower design ideas that do not replace the default application structure

Overrides conflicting recommendations from:

- `golang-design-patterns` main `Architecture` section
- `golang-design-patterns/references/architecture.md` § Choose the Right Level of Architecture
- `golang-design-patterns/references/clean-architecture.md`
- `golang-design-patterns/references/hexagonal-architecture.md`
- `golang-design-patterns/references/ddd.md`

## Structure

- `go.mod`:
  - Apps must use latest Go version and upgrade as soon as new version is available.
  - Libraries should use latest-1 or older and upgrade only when needs new version's features.
    This is for compatibility with projects of other people,
    so an open source app which provides packages to import follows this rule too,
    but a closed project (or a public example of one) does not.
- Package main:
  - Single main app: in the repo root.
  - Multiple main apps or helper app: in the `cmd/app-name/`.
  - Manages only globals (flags, env, process metrics),
    graceful shutdown,
    and consuming the values prepared by application wiring.
  - Function `main()` must not contain any code which should be tested.
- Application boundaries, package layout, adapter placement,
  and `wire.go` conventions
  are defined by `go-bounded-context-hexagonal`, not by this file.
- Repo-internal helper packages shared by multiple apps
  may live in repo-root `internal/`
  when they are not part of any single app's public boundary.

### Go library

```text
go-library
├── go.mod
├── doc.go
└── *.go
```

### Go applications

For CLI apps, backend services, modular monoliths, and multi-app repositories,
defer to `go-bounded-context-hexagonal`
for the canonical layout instead of using a separate structure from this policy.

## Library Documentation: README vs Package Doc

Split content between README and package doc (`doc.go`) by audience, not by topic:
README answers an evaluating visitor ("should I use this? why is feature X missing?"),
package doc answers a user of the package ("how do I use this correctly?").
pkg.go.dev renders both, so full duplication is never needed;
only the headline positioning stance may live in both,
everything else is single-homed by the audience criterion.

README:

- Start with a Rationale section before any code:
  what is wrong with the typical approach in the existing ecosystem
  and why this library solves the task from a different direction.
  A one-line description plus a feature list does not explain why the library exists.
- Comparison with alternatives must be honest:
  compare feature-by-feature only against libraries solving the same problem;
  for libraries solving a different problem say so explicitly
  and give a "pick them if …, pick this if …" rule
  instead of a feature table where competitors lose by definition
  (because they are not about this functionality at all).
- Non-goals in README are positioning stances:
  answers to "why is feature X missing", with the reasoning.
- Quick start must show the payoff, not just the API surface.
  When the API separates roles (e.g. a private writer vs a read-only view),
  split the example into those roles
  and put the state-changing calls into the role that owns them.
  Use comments to teach key semantics inline
  (e.g. how an aggregate status evolves after each call).
- Guidance sections must be understandable without knowing the author's other projects:
  generalize ("several services in one binary") instead of project-specific framing.

Package doc (`doc.go`):

- Rationale states what tasks the package solves and why this design —
  no ecosystem surveys or comparisons with alternatives (that is README material).
- Document contracts and semantics the user must follow:
  invariants, conventions, concurrency guarantees.
- Non-goals in package doc are usage guidance,
  phrased as instructions (what to do instead), not positioning.
- No project-specific jargon from the repo the library was extracted from.

Examples everywhere (README, doc comments, `example_test.go`) must promote
the library's recommended usage conventions (naming schemes, embedding style)
from the first release, consistently across all three places.

## Files, Types and Constructors

Treat a file as a small package inside the real one:

- A file contains one entity, and is named after it (`recorder.go`).
  Usually it is a type with its constructors and methods.
  Its slice or map type (`type users []user`) and small auxiliary types
  which no other file uses are parts of the same entity.
- Methods of a big type may take several files with a common prefix (`log.go`, `log_report.go`).
  These files count as one in the rules below.
- Case of a field or method is its visibility outside of the file, for unexported types too:
  capitalize the ones used by other files, and keep all others lowercase.
  Code in the same file uses lowercase ones freely, whatever type it belongs to.
- For an exported type capitalizing also means public API.
  So if other files need its private fields or methods,
  extract these into an unexported type, maybe in its own file.
- `util.go` is like a separate package `util`:
  a helper which does not depend on types of the package
  and may be useful outside of its file, now or in the future,
  goes there at once, even with a single caller.
  A helper which makes sense only for the entity of its file stays in that file.

Order code in a file so that it is easy to review from top to bottom:

- Callers go above callees.
  So capitalized methods, the API of the file, usually go first.
- A short helper (a function or a lowercase method) with a single caller goes right below it,
  even if this puts the helper between capitalized methods.
- A helper with several callers goes to the bottom of the file,
  because there is no single caller to keep it next to.
- A long helper goes to the bottom even if it has a single caller:
  in the middle it interrupts reading,
  and looks like the methods are over and only helpers are left.
- Keep related helpers grouped (e.g. callbacks of the same handler),
  even if this breaks the locality rule above.

Types and constructors:

- Name a constructor after its type: `NewLog`, not `New`.
  `New` is fine only for the main type of a package
  when the package name already tells what is created, whatever the type name is
  (`redis.New` returns `*redis.Adapter`).
- Other files set up a value in one of two ways, never in both:
  either without a constructor, by setting its fields,
  or by a constructor, and then they change it only by methods.
- Choose between a method of a named slice or map type (`wants.Match(e)`)
  and a function over a plain one (`matchWants(e, wants)`)
  by what is clearer and harder to misuse.
- Use an enum (like `TLSMode` below) instead of several mutually exclusive bools.
- In a struct with such an enum, a field which some variant does not use is fine:
  one exception is easy to keep in mind.
  But when there are about three such fields, the reader has to remember
  what is valid for which variant, so use an interface with a type per variant instead.
  In between choose what is clearer.
  This does not apply to a `Config`, because users fill it by a literal:
  a mode there is a flag/enum next to the fields it controls.
- Return "not found" as nil or `ok`, not as -1.
  If a caller has to explain it, return the reason too.

## Long Calls

Overrides conflicting recommendations from:

- golang-code-style § Line Length & Breaking

Break a call by its readability, not by the number of its arguments:
a call with 4+ arguments stays on one line while it is easy to read.

```go
// Good.
l.report(ok, q, entries, reason)

// Bad - the arguments take more attention than the call.
l.report(
    ok,
    q,
    entries,
    reason,
)
```

## Variable Scope Policy

Overrides conflicting recommendations from:

- golang-code-style § Complex Conditions & Init Scope

The `if` line must contain nothing but the condition.
Logic which the reader has to understand before the condition
(a call, a computation, an operation result like `err`)
goes into a separate statement before `if`,
even when the variable is used only by this `if`:
in practice, the lost readability outweighs the narrower scope.

An init statement may contain only technical constructs,
which the reader can skip and still understand the condition:
a type conversion, a type assertion, or an extra flag like `, ok` of a map lookup.
Rarely a new scope is required by itself:
e.g. to keep the outer `err` intact without introducing ugly `err2` or `errLongName`.

```go
// Good - logic is separated from the condition.
err := validate(input)
if err != nil {
    // code
}
n := g.total + r.NumAttrs()
if n > len(buf) {
    // code
}

// Bad - logic is hidden in the init statement.
if err := validate(input); err != nil {
    // code
}
if n := g.total + r.NumAttrs(); n > len(buf) {
    // code
}

// Good - technical constructs only.
if value, ok := m[key]; ok {
    // code
}
if err, ok := errors.AsType[*exec.ExitError](err); ok && err.ExitCode() == 2 {
    // code
}

// Bad - technical constructs are mixed with logic, so the reader can't skip them.
value, ok := m[key]
if ok {
    // code using `value`
}
// code not using `value`
errExit, ok := errors.AsType[*exec.ExitError](err)
if ok && errExit.ExitCode() == 2 {
    // code
}
```

## Shorten context.Context consistently

If current project uses short type alias for `context.Context` somewhere then use it everywhere.

```go
type Ctx = context.Context

func doSomething(ctx Ctx, args SomethingArgs) {}
```

## Constructor Patterns: Resolvable Config Struct vs Functional Options

Overrides conflicting recommendations from:

- golang-design-patterns § Constructor Patterns: Functional Options vs Builder

Prefer a Resolvable Config Struct over Functional Options.

The **Resolvable Config Struct** is a usual `Config` struct with few extra rules:

- design zero value for an optional field to ALWAYS mean "unset, use default";
  - Use a plain exported field when zero means "unset/use default".
  - When zero is a valid explicit value and you must distinguish "unset" from "set to zero"
    use one of these ways to "set to zero" while keeping real zero value as "unset/use default":
    - a sentinel value (when some values allowed by a type are not valid for a field);
    - a pointer exported field;
    - a separate exported field with a flag/enum (for modes such as "default/disabled/custom").
- implement `Clone() Config` if it contains references to mutable data
  which needs a deep copy (pointer/map/slice/etc.);
  functions and values shared by design (e.g. `slog.Leveler`) do not count;
- implement idempotent `Resolve() (Config, error)` which must:
  call `Clone()` (if implemented), apply defaults, normalize and validate.

Always export both `Clone` and `Resolve`, even when the only caller is in the same package:
a `Config` is often nested into a parent config from another package,
whose `Resolve` must call the nested `Resolve`
and whose `Clone` must call the nested `Clone` to make a deep copy.
Do not add a no-op `Clone` just in case:
if a nested config gets `Clone` later, the parent's `Resolve` still calls it,
and only an existing parent `Clone` may miss it — an accepted trade-off.

```go
type TLSMode uint8

const (
    TLSDefault TLSMode = iota
    TLSEnabled
    TLSDisabled

    tlsModeCount
)

func (m TLSMode) Valid() bool { return m < tlsModeCount }

// Sentinel.
const NoTimeout time.Duration = -1

type Config struct {
    // --- Core fields (no default semantics) ---
    AppName          string
    Tags             []string
    Headers          map[string]string
    // --- Options (has defaults) ---
    // Zero value is not valid and thus means "use default".
    Host             string        // "" = default
    Port             int           // 0 = default
    // Enum (alternative to *bool which does not enforce Clone requirement).
    TLS              TLSMode       // default/enabled/disabled
    // Pointer (all values are valid including zero).
    WriteBufferBytes *int          // nil = default, new(0) = explicit zero
    // Sentinel (zero is a valid value, but not all values are valid).
    ReadTimeout      time.Duration // 0 = default, NoTimeout = disable
    // Separate flag/enum (alternative to Pointer and Sentinel).
    WriteTimeout     time.Duration // 0 = default
    NoWriteTimeout   bool          // true = no timeout, even default; WriteTimeout must be 0
}

// Required only if Config contains mutable data which needs a deep copy.
func (c Config) Clone() Config {
    c.Tags = slices.Clone(c.Tags)
    c.Headers = maps.Clone(c.Headers)
    if c.WriteBufferBytes != nil {
        c.WriteBufferBytes = new(*c.WriteBufferBytes)
    }
    return c
}

// Resolve returns a ready-to-use deep copy of cfg:
// with defaults applied, values normalized, and everything validated.
// It is idempotent.
func (c Config) Resolve() (Config, error) {
    c = c.Clone()
    // Defaults.
    if c.Host == "" {
        c.Host = "localhost"
    }
    if c.Port == 0 {
        c.Port = 1234
    }
    if c.TLS == TLSDefault {
        c.TLS = TLSEnabled
    }
    if c.WriteBufferBytes == nil {
        c.WriteBufferBytes = new(4096)
    }
    if c.ReadTimeout == 0 {
        c.ReadTimeout = 10 * time.Second
    }
    // With NoWriteTimeout a default here would make the next Resolve fail.
    if c.WriteTimeout == 0 && !c.NoWriteTimeout {
        c.WriteTimeout = 10 * time.Second
    }
    // Normalize.
    c.AppName = strings.TrimSpace(c.AppName)
    // Validate.
    var err error
    if c.AppName == "" {
        err = errors.Join(err, ErrNoAppName)
    }
    if !c.TLS.Valid() {
        err = errors.Join(err, ErrInvalidTLSMode)
    }
    if c.ReadTimeout < NoTimeout {
        err = errors.Join(err, ErrInvalidReadTimeout)
    }
    if c.NoWriteTimeout && c.WriteTimeout != 0 {
        err = errors.Join(err, ErrConflictingWriteTimeout)
    }
    return c, err
}

func NewClient(cfg Config) (*Client, error) {
    cfg, err := cfg.Resolve()
    if err != nil {
        return nil, err
    }
    return &Client{cfg: cfg}, nil
}

client, err := NewClient(Config{
    AppName:          "example",
    Port:             8080,
    TLS:              TLSEnabled,
    WriteBufferBytes: new(0),
    ReadTimeout:      NoTimeout,
    NoWriteTimeout:   true,
})
```

## Code Generation from Go Interfaces

Generate mocks for interaction-based tests by `mockgen` (see [Golang Testing](#golang-testing)).
An interface may have both such a mock and a fake.

For all other code derived from Go interfaces (stateful fakes, adapters, wrappers)
use templates for [mockery](https://github.com/vektra/mockery) v3
instead of adding a dedicated generator for each kind of code:
mockery loads packages, types and imports, and a template defines only the generated code.

List interfaces in `.mockery.yml`, not in `//mockery:` directives:
this config exists anyway, so directives would spread the configuration over source files,
and each type would need 3-4 of them.

By default put generated code next to the interface, in a file named `*.*.go`
(e.g. `mock.port.go`, or `mock.port_test.go` when only tests of this package need it):
such a name is easy to exclude in the config of a linter.
Some projects have a reason for another place:
a separate package (e.g. `xxxtest`) or even another Go module.

## Golang Testing

- Tests must only test the project's own code, not stdlib or third-party libraries:
  test your logic, not the underlying library.
- Replace an external dependency (e.g. `os`, a database, a service, a neighbor module)
  to make a test fast, or to get a result which is hard to get from the real one (e.g. an error).
  A replacement must neither hide bugs nor make the test more complex,
  so choose for each test, not once for the whole interface:
  - Use the real dependency when a replacement can't reveal the bugs this test is for
    (e.g. a mock accepts an SQL query with a syntax error),
    or when the real one is just as convenient:
    already running (e.g. in docker compose), fast, and test data are easy to isolate.
  - Use a mock or a fake provided by the dependency itself (e.g. by a neighbor module
    in a monorepo) instead of generating your own.
  - Otherwise use a mock or a fake (see below), whichever makes this test clearer.
- Tests and test helpers must reveal bugs, not survive them:
  a panic on a broken value from the code under test
  (e.g. in `errors.Is` on a typed nil error) is a good result, even in an unrelated test.
  Do not add `recover` or nil checks for it, and do not report it as a problem.
- Use an external test package (`package xxx_test`).
- Name test functions using same naming convention as to declare examples:
  `Test`, `TestF`, `TestT`, `TestT_M` with optional `_suffixCamelCase`.
- Place test functions in the same order as tested code.
- Use `github.com/powerman/check` for assertions,
  begin most tests with `tt.Parallel()` and `t := check.Must(tt)`,
  use shortcut methods when available instead of `t.True(complex expression)`
  (e.g. `t.Nil(err)`, `t.Err(err, wantErr)`, `t.Match(err, "substr")`, `t.Len(res)`, etc.).
- Extensively use test helpers to reduce code duplication within and between tests.
- Use [gomock](https://go.uber.org/mock/mockgen) by default for interaction-based tests,
  where the assertions are about exact calls, arguments, call counts, matchers, or ordering.
- Use the mockery template
  [`fake`](https://pkg.go.dev/github.com/powerman/mockery-templates/fake) for stateful fakes,
  when tests are clearer as world-state transitions than as long `EXPECT()` chains,
  especially when a dependency needs default behavior plus queued per-call overrides
  and optional post-hoc inspection of call history.
  Keep the state in an in-memory implementation passed to `NewFakeXFrom`,
  or in a test helper which embeds the fake and changes the state from `SetDefaultHook`.
  Assert on that state and inject failures with `PushReturn`.
