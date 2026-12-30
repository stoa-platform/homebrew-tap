# STOA Platform Homebrew Tap

Official Homebrew tap for STOA Platform tools.

## Installation

```bash
brew tap stoa-platform/tap
brew install stoactl
```

Or install directly:

```bash
brew install stoa-platform/tap/stoactl
```

## Available Formulae

| Formula | Description |
|---------|-------------|
| `stoactl` | GitOps-native CLI for STOA Platform |

## Updating

```bash
brew update
brew upgrade stoactl
```

## Issues

If you have any issues with the formulae in this tap, please report them at:
https://github.com/stoa-platform/stoactl/issues

## AI Usage & Commit Provenance

AI-assisted contributions are welcome when AI involvement is transparent and a
named person stays accountable for the change. A maintainer reads the final diff
before merge, except for limited changes delegated to AI agents under the
conditions of [Review Before Merge](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#review-before-merge).
Contributors remain responsible for every submitted change, including keeping
credentials and private data out of prompts.

Commits declare provenance in a single contiguous trailer block (with no blank
lines between trailers) at the end of the commit message:

- `AI-Generated-By: <tool>` — when an AI tool produced any submitted content
  (code, tests, or documentation).
- `Signed-off-by: <name> <email>` — required Developer Certificate of Origin
  (DCO) sign-off.
- `Human-Verified-By: <name>` — added only after the named human has verified
  the final change (omit it otherwise).

See the [AI and Human Verification Trailers](https://github.com/stoa-platform/stoa/blob/main/CONTRIBUTING.md#ai-and-human-verification-trailers)
section of the main STOA repository's `CONTRIBUTING.md` for the full policy and rules.
