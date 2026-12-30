# Security policy

## Reporting a vulnerability

Email **security@harn.cloud** with the details. Encrypt with our public key if
the report contains exploit material (key available on request).

Please include:

- a clear description of the issue and the impact (e.g. install-time RCE,
  formula/cask redirection, supply-chain tampering)
- a minimal reproduction (release manifest excerpt, malicious tap snippet,
  etc.)
- any affected versions of the Formula, Cask, or generator script
- whether the issue has been disclosed publicly or to other parties

## What to expect

This is a free, open-source project with one maintainer, so responses are best
effort. Actively exploited and supply-chain bugs come first. If you hear
nothing after two weeks, send a follow-up to the same address.

## Scope

In scope:

- the Homebrew tap (`Formula/`, `Casks/`)
- the generator script (`script/update-from-release.mjs`)
- CI workflows (`.github/workflows/`)
- any release artifact URL or sha256 mismatch that would let an attacker ship
  unintended code to `brew install burin` or `brew install --cask burin-code`

Out of scope (report to the appropriate upstream):

- vulnerabilities in Homebrew itself -> https://github.com/Homebrew/brew/security/policy
- vulnerabilities in the Burin Code application or `burin` CLI ->
  https://github.com/burin-labs/burin/security/policy

## Coordinated disclosure

We support coordinated disclosure. Please allow 30 days for a fix
before publishing details. We will credit reporters in the release notes for
the fix unless asked otherwise.
