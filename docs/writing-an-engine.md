# Writing an engine

Three ways to add an engine, from least to most setup. Rules for all of them are in the [engine contract](contract-v0.md); this page is the practical path. Every snippet here follows code that runs in the repository.

| You have | Use | Setup |
|---|---|---|
| Python logic you control | A **local** engine | One file |
| A service you run and own | A **remote** engine (`native`) | A server, a registry entry, a token |
| A third-party scanner (Trivy, kube-linter, Checkov) | An **external** engine | A command that prints SARIF, plus a `mapping` |

An engine is allowed to do one thing the bus checks: change the manifests. Everything else is appending findings.

## 1. A local engine

Extend `Module`, give it a `name`, implement `process(ctx)`. Read documents from `ctx.irs`, add findings to `ctx.report`.

```python
from kostral.core.base import Module
from kostral.modules.renderer.engine import RendererEngine

class TeamLabelEngine(Module):
    name = "team-label-engine"

    def process(self, ctx):
        for ir in ctx.irs:
            manifest = ir.to_manifest()
            if manifest.get("kind") != "Deployment":
                continue
            if "team" not in manifest.get("metadata", {}).get("labels", {}):
                ctx.report.warning(
                    rule="missing-team-label", engine=self.name,
                    resource=manifest["metadata"]["name"],
                    issue="Deployment has no 'team' label",
                    fix="add metadata.labels.team")

workflow = {
    "seq_before": [],
    "parallel_checks": [],
    "seq_after": [TeamLabelEngine(), RendererEngine()],
}
```

Run it: `koss remote ./examples/demo/bad.yaml --exec my_workflow.py`. This exact file is `examples/engine-writer/team_label_workflow.py`.

**Finding fields.** `warning` and `error` need `issue` and `fix` and must not have `message`. `optimization` needs `message` and must not have `issue`, `impact` or `fix`. A wrong shape raises an error.

**Where it goes.** Read-only engines can sit in `parallel_checks` (they still run one after another). Put the renderer last.

### If it changes manifests

Say so in the workflow, and report the change with an `optimization` finding. The workflow grants mutation, never the engine itself:

```python
from kostral.core.base import with_metadata

class AddTeamLabel(Module):
    name = "add-team-label"

    def process(self, ctx):
        for ir in ctx.irs:
            if ir.to_manifest().get("kind") != "Deployment":
                continue
            labels = ir.manifest.setdefault("metadata", {}).setdefault("labels", {})
            if "team" not in labels:
                labels["team"] = "unassigned"
                ctx.report.optimization(
                    rule="add-team-label", engine=self.name,
                    resource=ir.to_manifest()["metadata"]["name"],
                    message="no 'team' label -> added team=unassigned")

workflow = {
    "seq_before": [with_metadata(AddTeamLabel(), mutates=True)],   # not in parallel_checks
    "parallel_checks": [],
    "seq_after": [RendererEngine()],
}
```

What fails, with exit `3`: changing a manifest without `mutates=True`; changing one without adding an `optimization` finding; editing, removing or reordering a document of a kind KOSTRAL does not model; removing or editing an earlier finding; putting a mutating engine in `parallel_checks` (an error when the bus is built). Try the first with `examples/engine-writer/rogue_workflow.py`.

## 2. A remote engine (`native`)

The same engine class, served over HTTP.

```python
from kostral.adapters.remote.server import serve

serve(MyEngine(), version="1.0.0", input_kinds=["Deployment"],
      token_env="KOSTRAL_TOKEN_MYENGINE", host="127.0.0.1", port=9001)
```

1. Set `KOSTRAL_TOKEN_MYENGINE` to a token of at least 16 characters on both the server and the `koss` side. The server refuses to start without it.
2. Add an entry to the registry JSON next to the workflow (`examples/remote/registry.json` is the model: an object of entries, each under a key of your choosing). Name, version and kinds must match what the server declares:

```json
{ "name": "my-engine", "endpoint": "http://127.0.0.1:9001/process",
  "descriptor": { "version": "1.0.0", "input_kinds": ["Deployment"] },
  "token_env": "KOSTRAL_TOKEN_MYENGINE" }
```

3. Use it in the workflow:

```python
from kostral.adapters.remote.registry import from_registry
workflow = {"seq_before": [], "parallel_checks": [from_registry(registry["my-engine"])], "seq_after": [RendererEngine()]}
```

A mutating remote engine needs `"metadata": {"mutates": true}` in the registry **and** `from_registry(entry, metadata={"mutates": True})` in the workflow. One alone is an error.

What the client does for you: it reads `GET /describe` and refuses a mismatch before sending anything; sends only the kinds you pinned (a Secret only if you name `"Secret"`; `"*"` never includes it); requires the reply to have the same number of documents with the same kind at each position; appends your findings and never replaces the report. Today's server is a demonstration: plain HTTP, bearer token, one request at a time, no size limit. The wire still uses IR class names such as `DeploymentIR`; see [contract section 4](contract-v0.md#4-remote-engine-native-profile) for the exact exchange.

## 3. An external engine (a scanner)

The scanner does not learn KOSTRAL. It must read a folder of manifests and print a SARIF 2.1.0 log to stdout.

```python
import sys
from kostral.adapters.external.engine import ExternalToolEngine
from kostral.adapters.external.sarif import SarifProfile

ExternalToolEngine(
    "my-scanner", ["my-scanner", "--format", "sarif", "{dir}"],
    mapping=SarifProfile.from_dict({"fix_sources": ["fixes", "help_uri"]}))
```

The command contract:

- A list of strings, no shell, with `{dir}` where the manifests' folder goes. Document N is written as `000N.yaml`.
- It must **exit 0 when it worked, even if it found problems.** Any non-zero exit is "the tool broke" (exit `3`). For Trivy, do not pass `--exit-code`.
- Defaults: 60 s timeout, 10 MB output limit.

The `mapping` is where you decide what the tool's output means, so it is reviewed rather than hidden in code:

| Key | Decides |
|---|---|
| `levels` | SARIF level to `[kostral level, severity]`. An unlisted level is an error |
| `fix_sources` | Where the fix text comes from: `fixes`, `help`, `help_uri`. No source and no `default_fix` is an error: KOSTRAL does not invent a fix |
| `category`, `default_fix` | Optional |

To run the scanner behind a server instead, use `kostral.adapters.external.server.serve` and a registry entry with `"profile": "external"` and the `mapping` (see `examples/external/trivy_server.py` and `registry.json`). Trivy specifics and what is not yet handled (tools that exit non-zero on findings, tools that only write a file, non-SARIF tools) are in [contract section 5 and 8](contract-v0.md#5-external-engine-external-profile). An external engine is always read-only.

## Test it like the project does

- Add a test that runs `koss` end to end (`tests/integration/helpers.py` has `koss(...)`), checking exit code and output.
- If a guarantee depends on it, add `Guarantee: ...` to the test's docstring and list it in [guarantees](guarantees.md).
- Keep the engine deterministic: same input, same findings, in the same order.

## Troubleshooting

| Symptom | Check |
|---|---|
| `ConnectionError` or exit `3` with a remote engine | Is the server running, and does its port match the registry? A down engine is an error, never an empty result |
| `environment variable ... is not set` | Set the `token_env` variable in every shell that runs a server or `koss` |
| `authentication failed` | The token differs between server and client, or is under 16 characters |
| Descriptor mismatch | Name, version, `contract_version` or kinds differ between the server and the registry pin |
| `engine contract violation` | The message names the rule broken; section 2.3 of the contract explains each |
| The workflow cannot find `registry.json` | Run `koss` from the repository root |
| Scanner exits `3` | Run its command by hand on a folder of YAML. It must print SARIF and exit `0` |
| Server answers `500` | Look at the terminal running that server; it prints the traceback |

## Adding a built-in rule

Built-in rules live in `kostral/modules/{optimizer,validator,security}/rules/`. Before sending one, check: is it in the right engine (only the optimizer changes state; validator and security rules only report); does it avoid hidden state and independence from other rules; is it deterministic; does it have a test; does it give a clear result with `issue`, `fix` and a correct severity; if it changes a manifest, is the change reported. The [rule audit](transparency/rule-audit.md) tracks the existing rules.
