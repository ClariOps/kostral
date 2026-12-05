# Contributing

KOSTRAL is an early preview and its engine contract is v0, so feedback and engines are the most useful contributions right now.

## Most useful now

1. **Run it on your own manifests** and open an issue with the manifest (or a trimmed copy), the command, the exit code and the output, especially if a finding is wrong, missing or unclear.
2. **Read the [engine contract v0](docs/contract-v0.md)** and say what is missing, unclear or too strict. This matters most if you maintain a tool you would want to run as an engine. Section 8 lists what is already known to be missing.
3. **Write an engine.** [Writing an engine](docs/writing-an-engine.md) walks through local, remote and external engines with working examples. Tell us where it was hard.
4. **Report bugs**, with the command you ran, the exit code and what you expected.

## Development setup

```bash
pip install -e .
python -m unittest discover -s tests -t . -v
python tests/report.py        # regenerates docs/transparency/test-report.md
```

[tests/README.md](tests/README.md) explains what the tests cover and how snapshots work. The tests run the real `koss` CLI, so they do not depend on internals.



## Where things live

| You want to change | Look at |
|---|---|
| A built-in rule | `kostral/modules/{optimizer,validator,security}/rules/` |
| The bus checks or the contract | `kostral/core/bus.py`, `kostral/core/contract.py` |
| Remote engines | `kostral/adapters/remote/` |
| External scanners and the SARIF mapper | `kostral/adapters/external/` |
| The CLI | `kostral/cli/` |

Read [architecture](docs/architecture.md) first, and the [decision records](docs/adr.md) before changing behavior they describe.

## Branches

`main` and `staging` are protected and only change through pull requests.

- Maintainers commit to `stagingV2`, then open pull requests from `stagingV2` into `staging` and into `main`.
- Contributors: fork the repository, work on a branch, and open a pull request against `stagingV2`. A maintainer then promotes it to `staging` and `main`.

## Rules for changes

- A doc may only describe something that has a test or an example behind it.
- A change to a guarantee needs a test, and [docs/guarantees.md](docs/guarantees.md) must name it.
- Keep the workflow explicit and readable: the order of engines belongs in the workflow, not inside engines. Nothing is added to a workflow behind the user's back.
- Only the optimizer changes manifests. Validators and security rules report.
- A change to the engine contract needs an ADR in [docs/adr.md](docs/adr.md).
- Prefer small changes. For anything that touches the contract or an engine's permissions, open an issue first.

## Archived documents

Older documents are in [docs/archives](docs/archives/README.md). They are not maintained and may describe superseded designs.