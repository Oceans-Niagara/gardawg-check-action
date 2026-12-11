# Gardawg Code & Link Check (GitHub Action)

Offline static safety checks and physical-layer RF/serial link budgets for C/C++, Rust, Python, TypeScript, and JavaScript, using [Gardawg](https://github.com/Oceans-Niagara/gardawg). Everything runs locally on the runner—zero cloud calls, zero LLM dependency, and zero code leaving your repository.

Results upload to GitHub Code Scanning as SARIF 2.1.0, and the job fails when findings exceed your threshold.

## Quickstart (C/C++, Zephyr & Constrained Links)

```yaml
name: gardawg-check
on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Oceans-Niagara/gardawg-check-action@v1
        with:
          profile: lora-sf12
          hz: "1.0"
```

## Multi-Language Static Safety Only (No Link Profile)

```yaml
      - uses: Oceans-Niagara/gardawg-check-action@v1
        with:
          ast-only: "true"
```

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `path` | `""` | Target workspace directory (`--workspace`, defaults to repository root) |
| `profile` | `""` | Physical link profile (`lora-sf12`, `ble-1m`, `wifi-24g-congested`, `leo-sat`, `uart-9600`) |
| `hz` | `"10.0"` | Assumed transmit rate in Hz when `profile` is set |
| `ast-only` | `"false"` | Run only built-in AST rules without external compiler/linter gates |
| `pedantic` | `"false"` | Enable pedantic rule checks |
| `upload-sarif` | `"true"` | Upload SARIF to GitHub Code Scanning (requires `security-events: write`) |
| `version` | `v0.6.4` | Release to run (`v0.5.1`, `v0.5.2`, `v0.6.0`, `v0.6.1`, `v0.6.2`, `v0.6.3`, `v0.6.4` pinned); verifies SHA-256 before executing |

## Licensing

Free and unlimited on all public/open-source repositories (Apache-2.0). Private-repository CI requires a Team or Enterprise license: <https://https://oceansniagara.com>

See also: [Gardawg CLI & MCP Server](https://github.com/Oceans-Niagara/gardawg) | [Gardawg Audit Action](https://github.com/Oceans-Niagara/gardawg-action) | [Interactive Link Sandbox](https://oceans-niagara.github.io/gardawg/sandbox.html)

