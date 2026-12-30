# Homebrew tap for Burin

This tap installs [Harn](https://harnlang.com/), the runtime and CLI for building
AI agents, including `harn serve acp` for third-party ACP hosts:

```sh
brew tap burin-labs/burin
brew install harn
```

Harn is a free, open-source project with one maintainer. It is pre-1.0, so
expect breaking changes between releases, including to the command line and
on-disk formats. Support is best effort. Releases move quickly, so run
`brew upgrade harn` often.

## Burin is not installable from this tap

The `burin` formula and `burin-code` cask are disabled because Burin has no
published release. Build Burin from source instead: the
[Burin README](https://github.com/burin-labs/burin#install-from-source) has the
steps for the terminal UI and the macOS IDE.

## How the files are generated

If Burin publishes a release, the `burin` formula and `burin-code` cask are
generated from its `release.json` asset on `burin-labs/burin-releases`:

```sh
node script/update-from-release.mjs --release-manifest /path/to/release.json
```

The `harn` formula is generated from a Harn GitHub release JSON object:

```sh
gh release view --repo burin-labs/harn --json tagName,assets \
  > /tmp/harn-release.json
node script/update-harn-from-release.mjs --release-json /tmp/harn-release.json
```

You should not normally need to run that by hand. Harn Fleet dispatches
`.github/workflows/bump-harn-formula.yml` with an exact release tag; the daily
schedule is a recovery alarm if that release dispatch is missed. The producer
downloads and SHA-256 verifies exactly the four supported macOS/Linux archives,
publishes a GitHub-signed commit to
`automation/harn-formula-vX.Y.Z` under an exact-head lease, and opens an
unarmed pull request for tap CI. Each successful run uploads a typed lifecycle
receipt that records the release, assets, formula hash, exact branch and head,
pull request, observed checks, and eventual merge fields.

CI always runs `brew style`, `brew audit`, and the generator fixture tests.
Install smoke runs when the referenced release assets are publicly reachable.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
