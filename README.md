# zalek

zalek validates JSON Web Tokens for secret length and reports problems in a stable, sortable format.

Secret length checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about secret length
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zalek/releases) and [wiki](https://github.com/tahuq/zalek/wiki)

## Quick start

```sh
python -m zalek sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: base64url drops padding, so standard base64 decoders may fail; and separately, exp, nbf and iat are seconds since the epoch, not milliseconds.

## Setup

```sh
pip install git+https://github.com/tahuq/zalek
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.
- The payload is only encoded, not encrypted, unless it is a JWE.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N tokens |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads tokens incrementally, so memory use stays low.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Base64url drops padding, so standard base64 decoders may fail. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. HS256 and RS256 confusion lets a public key be used as an HMAC secret. The payload is only encoded, not encrypted, unless it is a JWE. Alg none must be rejected, or anyone can forge a token.

## Example run

```
[WARN] zalek token=1 base64url drops padding, so standard base64 decoders may fai
[FIXABLE] zalek token=2 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] zalek token=3 clock skew between issuer and verifier needs a small leeway
[OK] zalek token=4 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
