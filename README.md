# dcc-mcp-maya-procedural-architecture

<p align="center">
  <img src="docs/assets/dcc-mcp-maya-procedural-architecture.svg" alt="DCC-MCP · MAYA-PROCEDURAL-ARCHITECTURE" width="600">
</p>

## Agent workflow

AI agents should use the shared gateway through `dccmcp`; IDE users may
continue to use the MCP endpoint. Prefer typed skills and tools over raw scripts.
The `dcc-mcp-cli` executable remains a compatibility entry point.

### Install or update the CLI

If `dccmcp` is missing, ask the user before installing the official CLI.
Download and inspect the installer from the standalone CLI repository first:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

```powershell
# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After inspection and permission, run `sh ./install-cli.sh` on Linux/macOS or
`& .\install-cli.ps1` in PowerShell. The installer provides `dccmcp` and
the `dcc-mcp-cli` compatibility entry point.

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for a subsequent
operational launch. The existing `update apply` form remains available for
compatibility. This does not update a running `dcc-mcp-server`.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type maya
# Follow the search result next_step before calling a tool.
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

`dcc-types` reports release-catalog support; `list` reports live sessions.
Follow the returned `next_step` to load a skill, describe a tool, or call it.
Use one stable task ID for calls and query `dccmcp stats --range "<task-window>"
--session-id "<task-id>"` for bounded post-task evidence.

High-detail residential architecture for Maya. The skill builds seeded
craftsman, farmhouse, cottage, Tudor, coastal, and modern-farmhouse exteriors
with material-separated Bifrost structural graphs and instanced finish details.
It supports both physically based realistic and brighter stylized looks, with
CC0 PBR textures, optional HDR environments, Arnold lights, and a staged camera
orbit.

![Seeded Maya and Bifrost procedural house styles](docs/showcase/maya-bifrost-random-houses.gif)

The 1280×720 Arnold showcase cycles six deterministic houses. Every house is
held for 1.5 seconds so its architecture and realistic/stylized look remain
readable. The [six-style contact sheet](docs/showcase/turntable-contact-sheet.jpg)
shows the full comparison under a shared ambientCG HDR environment.

House-specific code lives here. The Maya adapter keeps only generic typed
Bifrost/VNN graph operations, while `dcc-asset-ambientcg` owns asset discovery
and downloads.

## Tools

- `generate_realistic_house` — works through an interactive Maya sidecar and
  in `mayapy` standalone; `look` accepts `realistic` or `stylized`.
- `show_house_generator` — opens a Maya Qt dialog with style/look selection,
  seeded randomization, cancellable progress, and QTimer main-thread dispatch.

## Scene replacement and cleanup

`generate_realistic_house` defaults to `replace=true`. The generator
normalizes `name` to a base name and deletes an existing `<base>_ROOT`,
as well as nodes matching `<base>_M_*`, `<base>_M_*SG`,
`<base>_PhysicalSky`, and `<base>_EnvironmentHDR`. Matching is by name,
not by ownership: unrelated nodes with those names can be deleted. Deleting
the root also deletes its descendants, including unrelated objects whose names
do not match those patterns. Inspect the root hierarchy as well as matching
nodes. The `show_house_generator` dialog runs generation with `replace=true`.

With `replace=false`, an existing `<base>_ROOT` causes an error, but when
that root is absent the same name-based cleanup still runs. Choose a unique
name, inspect matching scene nodes, and save a backup before generating.
Asset extraction and attribution-manifest writes happen before the root check,
so a `replace=false` error does not prevent those workspace writes.
The current `generate_realistic_house` schema declares
`destructive_hint: false` despite this deletion behavior; do not rely on
that annotation as a safety guarantee.

An error or cancellation during the guarded build after root creation triggers
best-effort cleanup of matching nodes. Undo recording is disabled during the
guarded build; the guard restores the prior undo state before exception cleanup.
If undo was previously enabled, cleanup deletions may be recorded and undoing
them can restore partial generated nodes, not the earlier deleted scene.
Use a saved backup to recover the previous scene.

## PBR asset flow

Use the marketplace `ambientcg-assets` skill to search and download four CC0
materials and, optionally, one CC0 HDRI. Pass its returned `AssetDescriptor`
objects by role:

```json
{
  "material_assets": {
    "siding": {"asset_id": "ambientcg:WoodSiding008", "variants": [], "attribution": {}},
    "roof": {"asset_id": "ambientcg:RoofingTiles013A", "variants": [], "attribution": {}},
    "brick": {"asset_id": "ambientcg:Bricks060", "variants": [], "attribution": {}},
    "concrete": {"asset_id": "ambientcg:Concrete034", "variants": [], "attribution": {}}
  },
  "environment_asset": {
    "asset_id": "ambientcg:DaySkyHDRI001A",
    "variants": [],
    "attribution": {"license_spdx": "CC0-1.0"}
  },
  "workspace_dir": "C:/absolute/house-workspace",
  "seed": 20260718,
  "style": "coastal",
  "look": "realistic"
}
```

The abbreviated objects above show routing only; pass the complete descriptors
returned by the provider. The generator extracts color, roughness, OpenGL
normal, AO, and displacement maps, connects the HDR to an Arnold SkyDome, adds
an Arnold Area key light, and writes `asset_attribution.json` beside the assets.

## Standalone

Set `MAYA_LOCATION` to the Maya installation directory, then run:

```powershell
$mayapy = Join-Path $env:MAYA_LOCATION "bin\mayapy.exe"
$workspace = Join-Path $PWD "house-workspace"
& $mayapy `
  examples\build_house_standalone.py `
  --assets assets.json `
  --workspace $workspace `
  --output (Join-Path $workspace "realistic-house.ma") `
  --environment environment-hdr.json `
  --style tudor `
  --look stylized `
  --seed 20260718
```

`assets.json` contains the role-to-AssetDescriptor mapping;
`environment-hdr.json` contains the optional HDR AssetDescriptor. In Maya GUI,
load the skill and call `show_house_generator` with the same descriptors.

## Stability contract

- Generation is capped at 420 planned parts and reuses one prototype mesh per
  detail role through Maya instances.
- Viewport refresh, undo recording, and auto-key are guarded and restored even
  after errors or cancellation; partial-node cleanup is best effort after the
  new root has been created and does not restore previously deleted nodes.
- Interactive generation is queued with `QTimer.singleShot(0, ...)` and exposes
  stage/percentage progress plus Cancel.
- Standalone explicitly clears the scene and uninitializes Maya before process
  exit so Bifrost and Arnold release cleanly.

## Development

```powershell
vx ruff check skill tests examples
vx ruff format --check skill tests examples
vx uv run --with pytest --with pyyaml pytest
vx uv run --with "dcc-mcp-core>=0.19" python `
  -c "from dcc_mcp_core import validate_skill; report=validate_skill('skill/maya-procedural-architecture'); print(report); assert not report.has_errors"
```

## License

Code is MIT licensed. Downloaded material assets are not bundled; each
AssetDescriptor and generated manifest retains the provider's CC0 license and
source URL.

## PyPI status: not published

This repository is an **agent skill pack**, not a distributable Python package.
It contains no importable module under `src/` — the deliverable is the set of
markdown skill definitions under `skill/`, which agents load from the repository
or the skill marketplace rather than via `pip install`.

It is therefore intentionally **not published to PyPI**, and no release
workflow exists for that purpose. Tracked in [PIP-3630][pip3630].

[pip3630]: https://monica.woa.com/issues/01a0d880-e0c8-7ee2-8f7c-ccc783e279dc
