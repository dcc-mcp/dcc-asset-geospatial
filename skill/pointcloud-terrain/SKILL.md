---
name: pointcloud-terrain
description: Download bounded USGS 3DEP lidar point cloud tiles as attributed LAZ for terrain workflows.
license: MIT
compatibility: "dcc-mcp-core 0.19+, Python 3.10+"
metadata:
  dcc-mcp:
    version: v0.1.1
    dcc: python
    layer: domain
    tags: [asset, geospatial, point-cloud, lidar, usgs, 3dep, terrain]
    search-hint: "USGS 3DEP lidar point cloud, LAZ terrain tiles, Houdini terrain, Unreal landscape point cloud"
    produces: [asset_descriptor]
    tools: tools.yaml
    groups: groups.yaml
---

# Point Cloud Terrain

Use this skill to fetch real-world lidar point clouds as `LAZ` tiles for terrain, landscape, and
procedural scattering work. Supply WGS84 bounds and the skill returns the bounded candidate tiles
published by the USGS 3D Elevation Program (3DEP), then downloads the one you pick.

Two tools are provided. `search_pointcloud_terrain` lists candidates so you can choose a tile and
see its size before committing to a download. `download_pointcloud_terrain` performs the download
and returns a validated `AssetDescriptor` carrying the source URL, license, and attribution.

## Coverage and limits

USGS 3DEP coverage is the contiguous United States, Alaska, Hawaii, and US territories. Candidate
availability depends on the upstream TNM response; an empty list does not establish the reason.

Queries are capped at 0.04 square degrees, scan at most 500 upstream items, and return at most 25
LAZ candidates. Scanned candidates are sorted by title and source ID; upstream changes or the scan
limit can change results for the same bounds. For larger areas, call the skill once per tile.

No API key is required. Both tools work keyless against the public TNM API.

Only LAZ products are listed. A tile that publishes LAS or another format instead is skipped, so
every candidate can be downloaded and reported honestly as `format: laz`. Requests — including each
redirect hop — are restricted to the public USGS hosts (`tnmaccess.nationalmap.gov`,
`rockyweb.usgs.gov`), so a custom `endpoint` pointing anywhere else is rejected rather than fetched.

Individual 3DEP tiles are large, commonly 40-200 MB. `download_pointcloud_terrain` is not
idempotent: each call writes the tile again. A download only replaces the target file after the
payload starts with the `LASF` signature and, when available, its byte count matches the response
`Content-Length` or the TNM size. If neither size is available, truncation cannot be ruled out by
the size check.

## Licensing and attribution

USGS data and publications are, unless otherwise noted, in the public domain and may be used
without permission. USGS asks for credit. Every returned `AssetDescriptor` carries
`license_spdx: USGS-PD`, the public-domain statement, and an attribution string naming the U.S.
Geological Survey 3D Elevation Program. Keep the attribution with the data.

## Scope

This skill downloads point cloud data only. Decimation, reprojection, DEM raster generation, mesh
conversion, and import into a DCC scene belong to the target DCC skill.
