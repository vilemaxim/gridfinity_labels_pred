# Build on a fork of gflabel

Label generation lives in a fork of [gflabel](https://github.com/ndevenish/gflabel) (`vilemaxim/gflabel`), not in a new generator in this repo. gflabel already has correct Pred label geometry, a fastener symbol library and STEP/STL export under BSD-3-Clause; what it lacks is captions, an icon pair and the shared-centre layout, which we add as opt-in features so they can be offered upstream as small pull requests. This repo holds the web tool and project notes and depends on the fork.

## Considered Options

- **New generator from scratch**: full control over layout, but re-implements the Pred base geometry and symbols for no gain.
- **Wrap unmodified gflabel**: tested and rejected. Its layout gives every line in a column equal height and sizes columns independently, so captions and matched text sizes cannot be expressed from outside.

## Consequences

- Generation needs build123d (a CAD kernel), so the web tool must run a server-side backend; it cannot be a static in-browser page.
- The project does not depend on upstream accepting anything. Work happens in the fork until labels print well, then pull requests are offered.
