# CLI reference

```text
koss <command> <manifest> [options]
```

`koss <command> --help` is authoritative for the version you run. The manifest can be a file, a directory (every `*.y*ml` file in it, in sorted name order, not recursive), or `-` for standard input:

```bash
helm template ./chart | koss explain -
```

## Commands

| Command | What it runs | Use it to |
|---|---|---|
| `explain` | Validator, Security (then Renderer) | Check a manifest; nothing is changed |
| `optimize` | Optimizer, then Validator, Security, Renderer, then the optional deploy step | See what the optimizer would fill in, then check the result |
| `remote` | The engines listed in a workflow file you pass with `--exec` | Run your own, remote or external engines. The name is historical: the workflow can be entirely local |
| `run`, `generate` | On hold | Not maintained; they skip the coverage engine |

Before every `explain`, `optimize` and `remote` run, KOSTRAL runs its system coverage engine, which reports Kubernetes kinds it does not analyze. A workflow cannot leave it out.

### `koss explain`

```bash
koss explain <manifest> [--output {json,yaml}] [--verbose]
```

### `koss optimize`

```bash
koss optimize <manifest> [--dry-run] [--output {json,yaml}] [--verbose]
                         [--target {local,aks}] [--context NAME] [--apply-aks-defaults]
```

Without `--target` nothing is deployed. `--dry-run` also skips deployment. Deployment is experimental and outside the engine contract; it runs only when there are no error-level findings.

### `koss remote`

```bash
koss remote <manifest> --exec <workflow.py> [--output {json,yaml}] [--verbose] [--dry-run]
                                            [--target {local,aks}] [--context NAME]
```

`--exec` is a Python file that defines `workflow` (see [contract v0, section 1](contract-v0.md#1-what-an-engine-is)). Examples:

| Workflow | Shows |
|---|---|
| `examples/engine-writer/team_label_workflow.py` | A local engine you write |
| `examples/engine-writer/rogue_workflow.py` | An engine rejected by the bus (exit `3`) |
| `examples/external/local_workflow.py` | An external scanner as a subprocess |
| `examples/remote/workflow.py` | Three remote engines over HTTP |
| `examples/external/trivy_workflow.py` | Trivy behind a KOSTRAL server |

Run these from the repository root.

## Output

| Option | What you get |
|---|---|
| (none) | Human-readable report on stdout |
| `--output=json` | The report as JSON. Each finding has `rule`, `severity`, `category`. Add `--verbose` for `engine`, `level`, `message`, `issue`, `impact`, `fix` |
| `--output=yaml` | The resulting manifests on stdout. With `--verbose` the detailed report goes to stderr, so the YAML stays machine-readable (`explain` and `optimize`) |

Source files are never rewritten. Comments and quoting style are not kept in YAML output.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Completed, no error-level findings |
| `1` | Completed with error-level findings, or a requested deploy failed |
| `2` | Usage error (bad flag, file not found) |
| `3` | An engine or KOSTRAL itself failed, including a contract violation |

The code does not depend on `--dry-run` or `--output`. Warnings and optimizations do not change it, so CI that should fail on warnings must read the JSON summary.

## Known issues

- `--skip-rules` and `--allow-rules` are accepted but take no rule names, and a run that uses them ends with exit `3`. Do not use them yet.
- `koss --version` prints `unknown` unless KOSTRAL was installed with `pip install -e .`.