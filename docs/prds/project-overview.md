---
id: PRD-001
title: "shoreline-recon: water-aware reconstruction pipeline"
status: Active
created: 2026-12-22
modified: 2026-12-22
domain: reconstruction
relates-to: []
github-issues: [7, 9, 11, 47, 48]
---

# shoreline-recon: water-aware reconstruction pipeline

[`docs/kickoff.md`](../kickoff.md) is the design source of truth. This document
gives its requirements the codes that
[`feature-tracker.json`](../blueprint/feature-tracker.json) follows, and adds
nothing to the design.

## Problem

See [Background](../kickoff.md#background).

## Goals and non-goals

See [Goals](../kickoff.md#goals) and [Non-goals](../kickoff.md#non-goals-v1).

## Functional requirements

M5 also holds the alternative backends and tests that the kickoff names but v1
does not need.

| Code | Requirement | Milestone |
|---|---|---|
| FR-1.1 | Workspace, `Stage` trait and stage DAG | M1 |
| FR-1.2 | Content-addressed stage cache and run manifest | M1 |
| FR-1.3 | `ToolRunner` for local, container, SSH and detached tools | M1 |
| FR-1.4 | CLI, config layers, progress and time estimates | M1 |
| FR-1.5 | Frames from video or photos, with blur filter and near-duplicate removal | M1 |
| FR-1.6 | Water, sky and transient-object masks from the OneFormer container | M1 |
| FR-1.7 | ONNX (`ort`) masks backend | M5 |
| FR-1.8 | Temporally consistent masks (SAM 2) | M5 |
| FR-2.1 | COLMAP SfM with masks, model metrics and quality gates | M2 |
| FR-2.2 | Vocabulary-tree loop detection and DSP-SIFT | M5 |
| FR-2.3 | Alternative SfM backends: GLOMAP, hloc | M5 |
| FR-3.1 | Dense mesh with OpenMVS | M3 |
| FR-3.2 | Gaussian splats with Brush | M3 |
| FR-3.3 | Brush evaluation metrics in the report | M5 |
| FR-3.4 | Alternative dense and splat backends: COLMAP MVS, Nerfstudio | M5 |
| FR-4.1 | Water plane, below-water removal, cleanup and splat culling | M4 |
| FR-4.2 | Showcase video from the splats | M4 |
| FR-4.3 | GLB, PLY and SPZ export with `report.json` and a local viewer | M4 |
| FR-5.1 | Hosted web viewer | M5 |
| FR-5.2 | Batch execution on Argo Workflows | M5 |
| FR-5.3 | Golden mask, synthetic ground-truth and report regression tests | M5 |

## Acceptance

See [Definition of done](../kickoff.md#definition-of-done-v1). Current status is
in the tracker, not here.
