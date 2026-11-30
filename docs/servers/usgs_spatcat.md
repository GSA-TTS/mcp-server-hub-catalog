---
title: Spatial Data Catalog MCP Server
description: Public USGS geospatial discovery through a private cloud.gov component and authenticated vMCP
status: draft
tier: 2
last_updated: "2026-11-30"
related_files: [catalog/cloudgov/usgs_spatcat.yaml, catalog/cloudgov/usgs_spatcat_vmcp.yaml, icons/usgs_spatcat.png, README.md]
---

# Spatial Data Catalog

**Status: application running according to the operator; live gateway verification
pending. Pilot, not authorized for production use.** No raw deployment output
was supplied; this is not independent verification of routes, policies, or access.

## Purpose and boundary

Discover USGS Spatial Data Catalog layers, inspect metadata/capabilities, and
request supported intersections, vector distance, attribute filters, and point
modules. Ten read-only tools; no conversion, S3 uploads, or catalog writes.
Public API defaults are `https://fort.usgs.gov/spatcat-api` and
`https://fort.usgs.gov/spatcat-analysis`. Requests leave the hub boundary for
USGS services; approved public research inputs only. Public data does not imply
approval for sensitive geometry, site information, or production use.

- Source: https://github.com/GSA-TTS/mcp-server-usgs-spatcat
- Runbook: https://github.com/GSA-TTS/mcp-server-usgs-spatcat/blob/main/deploy/cloudgov/README.md
- Component: [Spatial Data Catalog Internal](../../catalog/cloudgov/usgs_spatcat.yaml)
- Product: [Spatial Data Catalog vMCP](../../catalog/cloudgov/usgs_spatcat_vmcp.yaml)

## Planned deployment and access

Org `gsa-10x-prototyping`, space `mcp.server.hub`, app `mcp-usgs-spatcat`.
Only route: `mcp-usgs-spatcat.apps.internal`; `/mcp` and `/health`, expected port
8080. Confirm CF's actual selected port before applying policies or using fixedURL.
Image supplied by operator:
`ghcr.io/gsa-tts/mcp-server-usgs-spatcat@sha256:ac8b16bd700cbc181e1807d0671cd928d35c3a693a79019e324f7df93804e272`.
Public image availability is operator-reported, not independently verified here.

C2C allows the test source `mcp-server-hub-test` first, and production source
`mcp-server-hub` only after explicit approval, each TCP 8080 to this destination.
No public backend route; no blanket network policies. Backend authentication is
provided by network isolation and gateway authentication, not server code.
The everyone profile grants the explicit ten-tool allowlist to authenticated
Obot users; future tools are not automatically exposed. No user configuration
or shared upstream token is required for public catalog discovery.

External clients use OAuth or a scoped API key at
`https://<gateway-host>/mcp-connect/<actual-vmcp-id>`, without a `/mcp` suffix.
The actual ID is assigned by Obot; do not assume it is the entryKey.

## Tools, skills, and limitations

The product allowlists search_layers, get_layer, list_spatial_layers, get_sublayers,
get_native_resolution, intersect_layers, distance_to_layers, query_attributes,
list_analysis_modules, and analyze_point, all prefixed `usgs_spatcat_`.
Use compact category discovery then selected-layer detail. Query geometries use
WGS84 longitude/latitude; no reprojection/topology repair. Intersection geometry
defaults to null after upstream retrieval, not upstream omission. Responses are
bounded at 5 MB. Raster distance is not implemented. External API sublayer/field
handling has known reported inconsistencies; inspect per-layer errors, not just
counts/warnings. Empty results are not site-safety or completeness determinations.

Backend publishes `spatcat-data-preparation` and `mined-lands-assessment` skills
over resources/Skills extension. The latter includes a manually maintained
37-layer website snapshot, not live collection membership or a validated
scientific methodology. **Skill/resource forwarding by Obot vMCP is unverified**;
do not promise availability to tool-only clients or add broader tool permissions
as a workaround. Confirm both SKILL.md files and collection reference can be read.

## Tracked acceptance gates

The operator reported application startup success on 2026-11-30. No CF command
output was supplied. The following checks remain **PENDING/BLOCKED**:

- Image architecture/digest, CF startup, process port, internal-only routes.
- Test C2C policy, health from test gateway, unrelated sources denied.
- Catalog reconciliation, ten tools through the test vMCP, a real bounded
  search_layers call with successful data, and external authenticated client.
- Unauthenticated gateway rejection; no public backend route.
- Skills discovery/resource reads through gateway; BLOCKED if unsupported.
- Production policy and equivalent production-gateway checks after approval.

Static YAML/reference/icon validation is recorded separately from live results.
The supplied source logo is retained in the operator checkout; this listing uses
a centered, transparent-padded 128×128 PNG generated with the hub icon script.
No deployment, policy, credentials, or visibility changes were made by preparing
these files. Human review of AI-assisted configuration is required before merge.

## Rollback

Revert paired component/product entries together through reviewed changes and
catalog reconciliation. Preserve stable keys/IDs. Application rollback uses the
previous verified digest, never latest; an initial deployment has no prior digest.
Stopping/removing apps or C2C policies requires explicit operator approval.
