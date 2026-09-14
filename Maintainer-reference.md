# Maintainer reference

These documents hold implementation detail, measured results, and release procedures. They are
maintainer reference, not required reading for someone installing the userscript.

## Operating a server

- [Self-hosting reference](https://github.com/mia-riezebos/Caelestis/blob/main/docs/self-hosting.md)
  covers Docker, Compose, Helm, databases, storage, migrations, and release artifacts.
- [Stack tests](https://github.com/mia-riezebos/Caelestis/blob/main/docs/stack-testing.md) records the
  deployment test matrix and account setup for CI.
- [Backend API versioning](https://github.com/mia-riezebos/Caelestis/blob/main/docs/backend-api-versioning.md)
  defines the supported versioned routes and compatibility aliases.
- [App releases](https://github.com/mia-riezebos/Caelestis/blob/main/docs/app-releases.md) defines
  Changeset ownership and publication flow.

## Data and performance

- [Historical progress accounting](https://github.com/mia-riezebos/Caelestis/blob/main/docs/progress-recount.md)
  explains retained measurements and the repair workflow.
- [Capacity metrics](https://github.com/mia-riezebos/Caelestis/blob/main/docs/capacity-metrics.md)
  records the data contract and repeatable capacity queries.
- [Collaboration performance](https://github.com/mia-riezebos/Caelestis/blob/main/docs/collaboration-performance.md)
  records a measured userscript profiling run.
- [Live-sync acceptance](https://github.com/mia-riezebos/Caelestis/blob/main/docs/sync-acceptance.md)
  records recovery and rollout gates.

Measured reports are snapshots. Re-run their commands before making a current capacity or performance
claim.

## Documentation media

[README visual brief](README-visuals) names the three current visuals that belong in the README.
Keep the images current when a major workflow changes. Do not put tokens, private server details, or
unrelated browser content in a capture.
