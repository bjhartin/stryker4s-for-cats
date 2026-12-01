# stryker4s-for-cats

Cats / Cats Effect and general-purpose custom mutators for [Stryker4s](https://github.com/stryker-mutator/stryker4s).

The library is discovered automatically by Stryker4s through Java's `ServiceLoader`. Add the dependency to a project
that uses Stryker4s; no mutator class names or Stryker configuration are required.

This project currently targets the unreleased `stryker4s-plugin-api` from the custom plugin work. Change the
`stryker4s-plugin-api` version in `build.sbt` to the released version once that Stryker4s change is published.
The source is cross-built for Scala 2.12 and Scala 3.9, matching the Stryker4s runtime rather than the application
under test. Use the Scala 2.12 artifact with sbt 1.x; use the Scala 3 artifact with the corresponding Scala 3 runtime.

When an sbt 1.x build tests a Scala 2.13 application, select the `_2.12` provider explicitly rather than using `%%`
in the application build. Add it to the test classpath without transitive dependencies to avoid mixing the provider's
Scala 2.12 libraries with the application's Scala 2.13 libraries. Stryker4s supplies the provider's API, Cats, and
Scalameta runtime classes through its parent classloader. The provider and Stryker4s versions must be built and
tested together.

## Included mutators

### Cats / Cats Effect mutators

- Cats Effect conditional effects
- Error handling and fallback combinators
- Sequential/parallel sequencing
- Timeouts and sleeps
- `Option.getOrElse`
- `Resource` finalizers
- `Ref` updates

### General-purpose mutators

- Arithmetic operators (`+` / `-`)
- Integer literals (`n` -> `n + 1`)
- Non-empty `List`/`Seq`/`Vector` literals -> `.empty`
- Dropping `sorted`/`sortBy`/`sortWith`/`reverse`/`distinct`/`distinctBy`
- Dropping string normalization (`trim`, `toUpperCase`, `stripPrefix`, ...)
- Swapping collection endpoints (`head`/`last`, `headOption`/`lastOption`, `tail`/`init`)

## Development

```bash
# stryker4s-plugin-api is not released yet; publish it from a Stryker4s checkout first
(cd ../stryker4s && sbt 'set ThisBuild / version := "0.0.0-DEV"; pluginApi/publishLocal; pluginApi2_12/publishLocal')
sbt '+testFull'
```

The `PR tests` GitHub Actions workflow runs the same cross-version tests on every pull request.
Until the API is released, it first publishes both API artifacts locally from a pinned revision of
`bjhartin/stryker4s`. Update that revision when updating the API dependency.
To prevent merging failing tests, configure the target branch's protection rule or ruleset to require
the `SBT tests` status check before merging.

The project is intentionally independent from the Stryker4s repository so it can be published and versioned
separately.
