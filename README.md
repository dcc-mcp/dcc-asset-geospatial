# DCC-MCP Geospatial Assets

<p align="center">
  <img src="docs/assets/dcc-asset-geospatial.svg" alt="DCC-MCP · GEOSPATIAL-ASSETS" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

`dccmcp` is the preferred control path for shell-capable agents. The
`dcc-mcp-cli` executable remains a compatibility alias. If `dccmcp` is missing,
ask the user before installing the latest official release:

Download the installer as a local file, inspect it, and then run it under the
machine's current script execution policy:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
```

After inspecting the file and obtaining the user's permission to install, run:

```bash
sh ./install-cli.sh
```

```powershell
# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
```

After inspecting the file and obtaining the user's permission to install,
run under the current Windows execution policy:

```powershell
& .\install-cli.ps1
```

Keep an official build current through the release manifest:

```bash
dccmcp update check
dccmcp update
```

`update` checks, downloads, and stages the latest CLI for the next eligible
launch. Help, version, and read-only inspection commands do not apply a staged
update. This does not update a running `dcc-mcp-server`; update that server in
its own environment.

Choose one stable `<task-id>` for the task and pass `--require-gateway` and
`--agent-session-id` to every tool call that needs task statistics. The gateway
retains the calls for audit and stats; `--agent-session-id` sets
`_meta.agent_context.session_id`. Reuse the same ID in `stats --session-id`
after the task.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
# Follow the search result next_step before calling a tool.
dccmcp call <tool-slug> --require-gateway --agent-session-id "<task-id>" --json '{"key":"value"}'
```

Follow the search result `next_step` to load a skill, describe a tool, or call
it as directed. After the task,
query `dccmcp stats --range "<task-window>" --session-id "<task-id>"` and pass only
bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.
Choose a supported `--range` covering the full task start-to-review window;
see `dccmcp stats --help`.


DCC-neutral providers for downloading city-scale geospatial data for Houdini, Blender, Unreal,
and other procedural content workflows.

- `openstreetmap-city-data` queries a bounded OpenStreetMap area through Overpass and writes
  buildings, roads, railways, water, and land use to GeoJSON.
- `overture-city-data` wraps the official Overture Maps client for bounded GeoJSON extracts of
  buildings, transportation, infrastructure, land, land cover, and water.
- `pointcloud-terrain` lists and downloads bounded USGS 3DEP lidar point cloud tiles as attributed
  `LAZ` for terrain, landscape, and scattering work.

Every download returns a validated `AssetDescriptor` with the source URL, data license, required
attribution, requested bounds, and local file. These skills download data only; projection,
extrusion, terrain conformation, and scene import belong to the target DCC skill.

## Showcases

### OpenStreetMap city data

![Bounded map layers converted to attributed GeoJSON and a procedural city](docs/images/openstreetmap-city-data-showcase.webp)

### Overture city data

![Global city themes extracted by bounding box for a procedural city](docs/images/overture-city-data-showcase.webp)

These are original workflow illustrations; no map tiles, provider logos, or product interfaces are
reproduced.

See [geospatial data source coverage](docs/data-source-candidates.md) for terrain, land-cover, bulk
OpenStreetMap, and regional follow-up providers.

### Point cloud coverage

`pointcloud-terrain` uses the USGS 3D Elevation Program, which is keyless and covers the contiguous
United States, Alaska, Hawaii, and US territories. Candidate availability depends on the upstream
TNM response. Each query is capped at 0.04 square degrees, scans at most 500 upstream items, and
returns at most 25 LAZ candidates. Candidates from the scanned items are ordered by tile title and
source id; upstream changes or a scan limit can change the returned list for the same bounds.

USGS data is public domain unless otherwise noted, and USGS asks for credit. Every returned
`AssetDescriptor` carries `USGS-PD` and a USGS 3DEP attribution string.

## Validate

```bash
python tests/smoke_test.py
```
