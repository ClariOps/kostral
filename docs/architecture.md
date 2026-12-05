# Architecture

How the pieces fit, in about five minutes. The rules an engine must follow are in the [engine contract](contract-v0.md); what is promised and tested is in [guarantees](guarantees.md); the reasons for each choice are in the [decision records](adr.md).

## The shape

```text
manifest(s) -> load -> documents (IR)
                          |
              KostralRunner: coverage engine (system, always first)
                          |
              ServiceBus: engine -> engine -> ... -> report + manifests
                          ^
              snapshot before, compare after, for every engine
```

1. **Load.** `koss` reads a file, a directory (`*.y*ml`, sorted by name, not recursive) or stdin. Each YAML document with a `kind` becomes an IR object: a typed IR for Deployment, Service, Ingress, ConfigMap, Secret and PersistentVolumeClaim, or an `OpaqueIR` that holds any other kind verbatim. Documents without a `kind` are skipped silently.
2. **System layer.** `KostralRunner` runs the coverage engine, then hands over to the workflow. This is not part of any workflow (ADR2).
3. **Run engines.** The `ServiceBus` runs the workflow's engines. Around each one it snapshots the documents and the report, runs the engine, and compares (contract section 2.3).
4. **Render.** The renderer turns the final documents and report into text, JSON or YAML. The exit code comes from the final context (ADR9).
5. **Deploy (optional).** `--target` applies the result to a cluster. Experimental, outside the contract.

## Four kinds of engine

| Kind | Examples | Where it runs | Bus checks | May mutate | Declared by |
|---|---|---|---|---|---|
| **System** | Coverage | In process, before the workflow | No (trusted code) | No | Not a workflow choice; always runs |
| **Built-in local** | Optimizer, Validator, Security, Renderer, Cloud (deploy) | In process | Yes | Optimizer only | The workflow lists it |
| **Remote** (`native` profile) | The example servers in `examples/remote/` | A separate HTTP service | Yes | If workflow and registry both allow it | Workflow plus registry entry |
| **External** (`external` profile) | Trivy, the bundled example scanner | Subprocess, or behind a KOSTRAL server | Yes | Never | Workflow plus mapping (and a registry entry when remote) |

Custom local engines (like `TeamLabelEngine`) are built-in-style engines you write yourself; the workflow grants them `mutates` if they need it.

Two words are easy to confuse. *Built-in* means the engine ships with KOSTRAL and runs in process. `native` is the name of the **remote profile** for engines that speak KOSTRAL's own protocol (IRs in, IRs and findings out); an external scanner uses the `external` profile instead.

Why a separate system layer: if coverage were an ordinary engine, a workflow could leave it out and unanalyzed resources would pass without a word. If the loader reported them instead, findings would come from code that is not an engine. So the runner does it, outside user control (ADR2).

## The pieces

| Piece | What it does | Code |
|---|---|---|
| `Module` | Base class for every engine: a `name`, `metadata` and `process(ctx)` | `kostral/core/base.py` |
| `RunContext` | Shared state: `irs`, `report`, `opts`, `artifacts`. Engines talk only through it | `kostral/core/context.py` |
| IR | One object per document; `to_manifest()` returns it. An untouched IR returns its source verbatim (ADR14) | `kostral/core/ir/` |
| `ServiceBus` | Runs the three phases and enforces the contract around every engine | `kostral/core/bus.py` |
| Contract | Permissions, snapshots, descriptor and handshake checks | `kostral/core/contract.py` |
| `KostralRunner` | System layer: coverage first, then the workflow | `kostral/cli/helper.py` |
| Built-in engines | Optimizer (5 rules), Validator (6), Security (3), Coverage, Renderer, Cloud | `kostral/modules/` |
| Remote adapter | HTTP client and server, registry, token handling | `kostral/adapters/remote/` |
| External adapter | Command runner, SARIF mapper, local engine, client and server | `kostral/adapters/external/` |
| CLI | `explain`, `optimize`, `remote`; `run` and `generate` on hold | `kostral/cli/` |

## Workflows

A workflow is a dictionary with three phases. The bus runs `seq_before`, then `parallel_checks`, then `seq_after`.

| Command | Workflow |
|---|---|
| `koss explain` | `parallel_checks`: Validator, Security. `seq_after`: Renderer |
| `koss optimize` | `seq_before`: Optimizer. `parallel_checks`: Validator, Security. `seq_after`: Renderer, Cloud (deploy only with `--target`, no errors, not `--dry-run`) |
| `koss remote --exec FILE` | Whatever `FILE` defines in `workflow`: local, remote and external engines in any mix |

The order is explicit in the workflow, not inside engines. The Validator does not depend on the Optimizer; `explain` simply leaves the Optimizer out.

## Remote and external engines

**Remote (`native`).** The same `Module` interface behind an HTTP client. Before the first document is sent, the client reads `GET /describe` and checks it against what the registry pinned. Only the kinds the registry names leave the process, and a Secret leaves only if named. The reply must contain the same number of documents, with the same kind at each position, and is validated before anything is applied. Details: [contract section 4](contract-v0.md#4-remote-engine-native-profile). Today the server is a demonstration: plain HTTP, bearer token, one request at a time. A secured transport (TLS) and possibly a protocol other than HTTP are planned, not built; the contract is meant to stay independent of that choice.

**External.** A scanner is not asked to speak KOSTRAL. KOSTRAL writes each document to its own file, runs the command, reads the SARIF log and maps it into findings with a pinned `mapping`. It can run as a subprocess (`ExternalToolEngine`) or behind KOSTRAL's own small server; both use the same runner and mapper. Details: [contract section 5](contract-v0.md#5-external-engine-external-profile).

## Kept deliberately simple

- One process, one pass, no hidden state between engines other than `ctx`.
- Engines in a fixed, visible order. No dependency graph.
- Each resource is analyzed on its own; relationships between resources are not inferred.
- `parallel_checks` runs read-only engines one after another (ADR8).

## Not built

Concurrent execution of `parallel_checks` (ADR8), TLS and token rotation, a request size limit and concurrency on the native server (ADR11), scanner support beyond SARIF and beyond tools that exit `0` when they find problems (contract section 8), service discovery, a registry service, `output_kinds` for engines that add documents (ADR5). The [README status table](../README.md#status) tracks these.