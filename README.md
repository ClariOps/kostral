<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/kostral-logo-dark.svg">
    <img src="docs/assets/kostral-logo.svg" alt="Kostral: Engine Governance for Kubernetes" width="800">
  </picture>
</p>

# KOSTRAL — Engine Governance for Kubernetes

**Same manifest, same decision, every time, with every change explained. Engines plug in under one contract.**

KOSTRAL runs analysis and optimization engines over Kubernetes manifests before they reach a cluster. It checks what each engine is allowed to do, protects earlier findings, and produces one report and one exit code, whether an engine is built in, a remote service, or a third-party scanner such as Trivy.

> **Status: early preview (`0.1.1b1`).** The CLI, 14 built-in rules, the engine contract checks and the documented guarantees are implemented and tested. Remote engines and the external-scanner adapter are experimental. This is an evaluation release, not a claim of production readiness.

Built by [ClariOps](https://clariops.io).

## See it in action

[![Watch the KOSTRAL demo on Loom](https://cdn.loom.com/sessions/thumbnails/e6281c9220fc42179c161df46d0e8dca-with-play.gif)](https://www.loom.com/share/e6281c9220fc42179c161df46d0e8dca)

[**Watch the demo on Loom**](https://www.loom.com/share/e6281c9220fc42179c161df46d0e8dca) · About 5 minutes. A workflow of local and remote engines, one shared report, repeatable output, and an engine rejected for breaking its contract.

## Two ways to use KOSTRAL

| | Built-in workflows | Custom workflows |
|---|---|---|
| For | Checking manifests today | Plugging in your own or third-party engines |
| Commands | `koss explain`, `koss optimize` | `koss remote <manifest> --exec workflow.py` |
| Engines | The built-in ones (Validator, Security, Optimizer) | Any mix of local, remote and external engines you list in `workflow.py` |
| Read | This page | [Engine contract v0](docs/contract-v0.md), [Writing an engine](docs/writing-an-engine.md) |

The [engine contract](docs/contract-v0.md) is for the second column: it is the specification an engine author or workflow owner needs. The bus enforces the same checks on built-in engines, but you do not need the contract to run `explain` or `optimize`.

## Try it

```bash
git clone https://github.com/ClariOps/kostral.git
cd kostral
pip install -e .
```

**1. Analyze a deliberately broken manifest** (exits `1`: it has an error-level finding)

```bash
koss explain ./examples/demo/bad.yaml
```

**2. See an optimization and its report** (the optimizer fills in a missing CPU request and says so; the changed manifest goes to stdout, the report to stderr)

```bash
koss optimize ./examples/cases/optimization/cpu-default.yaml --dry-run --output=yaml --verbose
```

**3. Write an engine in 20 lines** (a read-only engine, no servers needed; exits `0` with one warning)

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/engine-writer/team_label_workflow.py
```

**4. Watch KOSTRAL reject an engine that breaks its contract** (exits `3`)

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/engine-writer/rogue_workflow.py
```

**5. Run an external scanner next to the built-in engines** (a bundled example scanner, no install; exits `1`)

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/external/local_workflow.py
```

**6. Remote engines over HTTP and Trivy** need a few terminals. See the [demo guide](docs/demo.md).

## What each part is

KOSTRAL has four kinds of engine. The first is not part of your workflow.

| Kind | Examples | Runs | Checked by the bus |
|---|---|---|---|
| **System** | Coverage (reports kinds KOSTRAL does not analyze) | Always, before any workflow; a workflow cannot leave it out | No, it is trusted KOSTRAL code |
| **Built-in local** | Optimizer, Validator, Security, Renderer | In the KOSTRAL process | Yes |
| **Remote** | Your service speaking KOSTRAL's protocol (`native` profile) | Over HTTP | Yes |
| **External** | Trivy or another SARIF scanner (`external` profile) | As a subprocess, or behind a small KOSTRAL server | Yes; read-only |

Details: [Architecture](docs/architecture.md).

## What is not analyzed, and what is dropped

KOSTRAL tells you when it skips something, with one exception. Know the difference:

| Input | What happens |
|---|---|
| A Kubernetes kind KOSTRAL does not model (StatefulSet, CronJob, a CRD, `List`) | **Reported.** One `unanalyzed-resource-kind` warning per document. The document is kept, unchanged and in order. No engine may edit, remove or reorder it. |
| A YAML document with no `kind` (a plain map, a list, an empty document) | **Silently dropped.** No warning, and it is missing from the YAML output. |
| Files in a directory that do not match `*.y*ml`, and sub-directories | **Silently ignored.** Directory input is not recursive. |
| YAML comments and quoting style | **Lost** in YAML output (`yaml.safe_load`). Content and key order are kept. |
| Relationships between resources (a Service whose selector matches no Deployment) | **Not checked.** Each resource is analyzed alone. |

## What is implemented

- **Two built-in workflows.** `koss explain` runs validation and security analysis. `koss optimize` runs optimization first, then validation and security, then the renderer (and an optional deploy step with `--target`).
- **14 built-in rules.** Five optimizer, six validator and three security rules. The optimizer only fills in missing defaults; it does not tune values you set.
- **Contract-governed engines.** The ServiceBus checks every engine against its declared permissions: read-only means read-only, mutations are reported, earlier findings cannot be removed, unanalyzed documents cannot be touched.
- **Third-party scanners.** A Trivy adapter maps SARIF output into KOSTRAL findings, run locally or behind a server. The mapping was checked against real Trivy 0.76.2 output.
- **Explicit outcomes.** Exit `0`: no error-level findings. `1`: error-level findings, or a requested deploy failed. `2`: usage error. `3`: an engine or KOSTRAL itself failed.

## Status

| Area | Status | Notes |
|---|---|---|
| `koss explain`, `koss optimize`, output formats, exit codes | Implemented | [CLI reference](docs/cli.md) |
| 14 built-in rules | Implemented | [Rule audit](docs/transparency/rule-audit.md) |
| Engine contract v0 and bus checks | Implemented | [Contract v0](docs/contract-v0.md) |
| Guarantees and their tests | Documented and tested | [Guarantees](docs/guarantees.md) · [Test report](docs/transparency/test-report.md) |
| Remote engines (`native` profile) | Experimental | Plain HTTP, token auth, one request at a time; not production infrastructure |
| External scanners (`external` profile), Trivy | Experimental | SARIF only; one exit-code policy (see limitations) |
| `parallel_checks` | Sequential | Runs in declared order; concurrent execution is not implemented |
| `koss run`, `koss generate` | On hold | Not part of the primary workflow; they bypass the coverage engine |
| Hosted service, discovery, other orchestrators | Not built | Ideas only |

## Known limitations

- KOSTRAL does not decide whether an engine's findings are correct.
- When a mutating engine changes documents, the bus requires at least one `optimization` finding. It does not prove that every change is described.
- The bus watches manifests and the report. It does not sandbox engines or observe files, network or processes.
- A scanner that exits non-zero when it finds problems (Checkov, Kubescape, likely) is treated as broken. Trivy works because it exits `0` by default.
- External scanners see one document per file, so cross-document checks are not seen.
- A mutating engine that inserts a typed document ahead of unanalyzed ones is rejected by mistake. This is a known, tested failure.
- The remote protocol for `native` engines still uses Python class names (`DeploymentIR`) on the wire.
- Deterministic execution does not make an outside service or AI model deterministic. See [Guarantees](docs/guarantees.md).

The full list is in [Contract v0, section 8](docs/contract-v0.md#8-not-in-v0-candidates-for-v01).

## Documentation

| Read | When |
|---|---|
| [Demo guide](docs/demo.md) | Run every example, including remote engines and Trivy |
| [CLI reference](docs/cli.md) | Commands, options, output formats, exit codes |
| [Architecture](docs/architecture.md) | How the pieces fit |
| [Engine contract v0](docs/contract-v0.md) | The specification, for engine authors |
| [Writing an engine](docs/writing-an-engine.md) | Step by step: local, remote, external |
| [Guarantees](docs/guarantees.md) | What is promised and what evidence backs each promise |
| [Decision records](docs/adr.md) | Why it is built this way |
| [Documentation index](docs/README.md) | Everything else |

## Feedback and contributions

KOSTRAL is an early preview. The most useful thing you can send is a real manifest where a finding is wrong, missing or unclear, or a question about the contract. If you maintain a tool you would want to run as an engine, tell us what the contract is missing. Open an issue or discussion in the [GitHub repository](https://github.com/ClariOps/kostral), and see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. Copyright 2026 ClariOps. See [LICENSE](LICENSE).