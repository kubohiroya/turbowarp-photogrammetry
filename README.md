# TurboWarp-Photogrammetry

<img src="assets/block-icon.svg" alt="" width="48" height="48">

English | [日本語](README.ja.md)

Initial TurboWarp extension scaffold for photogrammetry. This repository is based on `turbowarp-extension-template` v0.4.0. The proposed runtime algorithms are not implemented yet.

## What it does

Currently provides only the template's `hello [NAME]` smoke-test block, a Vite bundle, an API manifest, tests and CI. It does not perform synchronization, tracking, or reconstruction.

## Planned implementation

Responsibilities, dependencies, acceptance criteria and rollback are described below, and the same proposal is in [README.ja.md](README.ja.md).

### Purpose

Develop a TurboWarp extension that provides incremental 3D reconstruction with WebGPU.

### Planned work

- Rectify calibrated stereo images and estimate depth with confidence.
- Fuse depth incrementally using the estimated pose, and update a dense point cloud and local mesh.
- Manage keyframes, the memory cap and the update interval, and provide saving and export.

### Relationships between packages

- camera-source: calibrated images and capture settings.
- time-space-sync: time correspondence and rig placement.
- visual-tracking: the pose of a moving rig and the sparse map.
- photogrammetry-app: moving capture, quality guidance and save operations. aframe: rendering and applying the projection settings.

### Design constraints

Start with a stationary subject and a fixed stereo rig. This is not a port of all of COLMAP/OpenMVS; it combines WebGPU depth estimation and fusion with WASM geometry computation. Monocular input, refusion after loop closure, global optimization and high-quality texturing are later stages.

### Staged rollout and acceptance criteria

1. Confirm where the existing implementation lives, its API and the calibration format, and settle the scope in the related GitHub Issue.
2. Implement a minimal path that stays compatible. The feature flag for the new path defaults to OFF, and the place where it is set is defined when it is introduced.
3. Using offline reconstruction of saved images as the baseline, measure depth error, shape error, processing latency and memory use over a long run. Tracking at 30 Hz and shape updates at 5-10 Hz are provisional targets before measurement on real devices, not guaranteed values.
4. Record integration verification with a real camera in addition to unit verification.

### Rollback

Keep the old path that the code was extracted from during the migration, and switch back by turning the flag OFF. Keep compatible reading of the saved calibration format. The initial scaffold has neither an algorithm nor a flag yet.

### Task management

This document is a local draft proposal. Before implementation starts, record dependencies, the definition of done, a checklist and start/done/blocked logs in this repository's GitHub Issues. Creating or posting Issues is not part of this initial placement.

## Planned architecture

```mermaid
flowchart TD
    Camera["camera-source: images, intrinsic calibration"] --> Sync["time-space-sync: time, placement"]
    Camera --> Tracking["visual-tracking: pose, sparse map"]
    Sync --> Tracking
    Tracking --> AR["AR: session, anchors"]
    Tracking --> Reconstruction["photogrammetry: depth, shape"]
    Camera --> Reconstruction
    Sync --> Reconstruction
    Camera --> Motion["realtime-motion-capture: body pose"]
    Sync --> Motion
    AR --> Rendering["aframe: rendering"]
    Reconstruction --> Rendering
    Motion --> Rendering
```

Arrows indicate provider → consumer. This is a proposal; these integrations are not implemented in the scaffold.

## Requirements and safety

Node.js >=24 and pnpm 11.28.8. The current sample runs sandboxed. Future camera/WebGPU integration requires an explicitly implemented unsandboxed runtime and capability checks. Published packages and hosted documentation are not available as part of this scaffold.

## Development

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm run build
pnpm run typecheck
pnpm run lint
pnpm run test
pnpm run repo:check
```

Package identity: `@kubohiroya/turbowarp-photogrammetry@0.6.0` (initial scaffold; reconstruction algorithms are not implemented).
Bundle: `dist/photogrammetry.js`. Contract: `dist/extension-manifest.json`.

`pnpm run check` additionally checks generated files against Git. Run it after the initial files have been committed. No initial commit or remote publication is performed by scaffolding.

## Block reference

<!-- BEGIN GENERATED BLOCKS -->

### `hello [NAME]`

Returns a localized greeting for the supplied name.

| Property | Value |
|---|---|
| Type | Reporter |
| Opcode | `hello` |
| `NAME` | String, default: `world` |

<!-- END GENERATED BLOCKS -->

## License

MPL-2.0. See [LICENSE](LICENSE).
