# pep440: ranges with a `!=` clause

Minimal reproduction for Renovate's `pep440` range updates.
`pyproject.toml` lists three dependencies with PEP 440 ranges that use `!=`.
`renovate.json` uses `config:recommended`, plus `rangeStrategy: "bump"` for `charset-normalizer`.

## Current behavior

| Dependency           | Range                  | New version | Renovate                                               |
| -------------------- | ---------------------- | ----------- | ------------------------------------------------------ |
| `urllib3`            | `>=1.26.0,!=1.26.5,<2` | `2.8.1`     | no update, WARN `pep440: failed to calculate newValue` |
| `idna`               | `<3,>=2.10`            | `3.22`      | no update, WARN `pep440: failed to calculate newValue` |
| `charset-normalizer` | `>=3.0,!=4.*` (`bump`) | `3.5.3`     | `>=3.5.3,!=4`, which no longer excludes `4.0.1`        |

## Expected behavior

- `urllib3` and `idna` get a range that includes the new version, the way the same range without `!=` already does: `>=1.26.0,<2` becomes `>=2.8.1,<3`.
- `charset-normalizer` keeps `!=4.*`: `>=3.5.3,!=4.*`.

## Link to the Renovate Discussion

https://github.com/renovatebot/renovate/discussions/49017
