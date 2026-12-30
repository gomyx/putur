# dusas

This repository holds dusas, a dependency-free Python helper that makes redirect map on HTTP exchanges predictable.

dusas: compact http utility for redirect map (python)


## Links

- [Releases](https://github.com/gomyx/putur/releases) and [wiki](https://github.com/gomyx/putur/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/gomyx/putur
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dusas input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code.

## Example report

```
dusas: request 1: ok - a 304 response carries no body, so validators matter
dusas: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
dusas: request 3: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
dusas: request 4: ok - header names are case-insensitive but some proxies still man
dusas: request 5: warn - a CORS preflight is only sent for non-simple methods or head
dusas: request 6: warn - redirects drop or keep the method depending on the status co
dusas: request 7: ok - a 304 response carries no body, so validators matter
dusas: request 8: ok - Vary: Origin is needed when the allowed origin depends on th
dusas: request 9: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
