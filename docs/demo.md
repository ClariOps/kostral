# Demo guide

Every example in the repository, in the order that explains KOSTRAL fastest. Run commands from the repository root after `pip install -e .`. Steps 1 to 5 need no servers and no extra tools.

```bash
git clone https://github.com/ClariOps/kostral.git
cd kostral
pip install -e .
koss --version
```

## 1. Analyze a manifest

`examples/demo/bad.yaml` is misconfigured on purpose.

```bash
koss explain ./examples/demo/bad.yaml
koss explain ./examples/demo/bad.yaml --output=json
```

It reports one error and six warnings and exits `1`. That is the expected result, not a crash. Compare with a clean manifest, which exits `0`:

```bash
koss explain ./examples/demo/good.yaml
```

| File | Focus |
|---|---|
| `examples/demo/bad.yaml` | Privileged container, missing probes, `latest` tag, NodePort |
| `examples/demo/good.yaml` | A well-configured Deployment |
| `examples/demo/security.yaml` | Security findings |
| `examples/demo/perf.yaml` | Small resource requests and no probes (warnings only, exit `0`) |

More small cases, one behavior each, are in `examples/cases/`.

## 2. See an optimization

The optimizer fills in resource and replica defaults that are missing. `bad.yaml` already sets resources, so it shows no optimization. Use a manifest that omits one:

```bash
koss optimize ./examples/cases/optimization/cpu-default.yaml --dry-run --output=yaml --verbose
```

The changed manifest (now with `cpu: 100m`) is on stdout. The report is on stderr and names the change. `--dry-run` skips deployment; your file is never rewritten.

## 3. Write an engine

`examples/engine-writer/team_label_workflow.py` is a complete read-only engine and the workflow that runs it:

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/engine-writer/team_label_workflow.py
```

Expected: one extra warning, `missing-team-label`, exit `0`. `koss remote` runs whatever engines the workflow file lists, here a local one.

## 4. Watch the contract work

`rogue_workflow.py` holds an engine that claims to be read-only and edits a manifest anyway:

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/engine-writer/rogue_workflow.py
```

Expected: `koss: engine contract violation: engine 'rogue-engine' changed the manifests but its metadata says mutates=False`, exit `3`. Exit `3` means KOSTRAL or an engine failed. Exit `1` means your manifest has errors. CI can tell them apart.

## 5. Run an external scanner

An external engine is a third-party tool that writes a SARIF log; KOSTRAL maps it into findings. This example uses a small bundled scanner, run as a subprocess, with no token:

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/external/local_workflow.py
```

Expected: the built-in security findings plus findings from `example-scanner`, one report, exit `1`.

## 6. Remote engines over HTTP (experimental)

Three engines run as local HTTP servers and a workflow composes them. This demonstrates the `native` remote profile; it is not a deployment recipe.

Set tokens of at least 16 characters (never commit real tokens):

```bash
export KOSTRAL_TOKEN_OPTIMIZER="replace-with-a-local-token-optimizer"
export KOSTRAL_TOKEN_VALIDATOR="replace-with-a-local-token-validator"
export KOSTRAL_TOKEN_SECURITY="replace-with-a-local-token-security"
```

Start one server per terminal (ports 9001 to 9003), each with the same variables set:

```bash
python examples/remote/optimizer_server.py
python examples/remote/validator_server.py
python examples/remote/security_server.py
```

Then, in a fourth terminal:

```bash
koss remote ./examples/demo/bad.yaml --exec ./examples/remote/workflow.py
```

The result matches the local `koss optimize` run. `examples/remote/registry.json` pins each engine's name, endpoint, version and input kinds. The optimizer may mutate because both the workflow and the registry allow it; the other two are read-only. Stop a server and rerun: KOSTRAL exits `3`, not with an empty report.

## 7. Run Trivy as an engine (experimental, optional)

Needs Trivy installed (`trivy --version`) and network access on its first run to fetch rules. The example registry pins Trivy `0.76.2`; the mapping was checked against that version's output. The pinned version is what the server declares. KOSTRAL records the version the tool reports in its SARIF log, but does not compare it with the pin.

```bash
export KOSTRAL_TOKEN_TRIVY="replace-with-a-local-token-trivy"
python examples/external/trivy_server.py        # terminal 1, port 9012
koss remote ./examples/demo/bad.yaml --exec ./examples/external/trivy_workflow.py   # terminal 2
```

Trivy findings appear in the same report as the built-in security findings. The command must not pass `--exit-code`: a scanner that exits non-zero is treated as broken.

## What the demos do not show

- Servers bind to `127.0.0.1`, with a bearer token and plain HTTP. There is no TLS setup, discovery, upload or marketplace, and the example server handles one request at a time.
- A passing test or demo shows the tested behavior. The bus observes manifests and findings, not files, network or process activity.

## Report what you find

Include the command, `koss --version`, a minimal manifest that reproduces it and the output. For contract feedback, name the section of [contract v0](contract-v0.md) and say what is unclear or missing. Open an issue or discussion in the [repository](https://github.com/ClariOps/kostral).