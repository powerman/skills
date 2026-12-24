# Library Documentation: README vs Package Doc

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

- Rationale states what tasks the package solves and why this design:
  the design often defines behavior which is not visible from the API,
  and users who expect another behavior misuse the package.
  No ecosystem surveys or comparisons with alternatives (that is README material).
- Document contracts and semantics the user must follow:
  invariants, conventions, concurrency guarantees.
- Non-goals in package doc are usage guidance,
  phrased as instructions (what to do instead), not positioning.
- No project-specific jargon from the repo the library was extracted from.

Examples everywhere (README, doc comments, `example_test.go`) must promote
the library's recommended usage conventions (naming schemes, embedding style)
from the first release, consistently across all three places.
