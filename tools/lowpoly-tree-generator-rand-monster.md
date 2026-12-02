# lowpoly-tree-generator (Rand Monster)

- **Type:** library
- **Category:** 3D and games, design
- **Official URL:** https://github.com/pajama-studio/lowpoly-tree-generator
- **GitHub repo:** https://github.com/pajama-studio/lowpoly-tree-generator @ 4377dd6 (MIT; same HEAD as rand-monster/lowpoly-tree-generator)
- **Price:** Free, MIT (LICENSE, checked 2026-12-01)
- **Decision:** Try
- **Safety verdict:** safe
- **Safety basis:** Code read
- **Last checked:** 2026-12-01

## Safety reason

the wiki code read @4377dd6 (2026-12-01): safe with fixes. Eight small files in src/ with no fetch, XMLHttpRequest, eval or new Function (grep of src/). package.json has no install scripts; it depends on three-bvh-csg ^0.0.18 (a caret range) and three-mesh-bvh 0.9.7. Not published on npm (registry 404 for @rand-monster/lowpoly-tree-generator, 2026-12-01).

## Safe install

Safe install (fixes applied):
Claude Code projects (Windows): npm install github:pajama-studio/lowpoly-tree-generator#4377dd602717e04705e73943cd8f0ed8d21bba91 --ignore-scripts (pinned), and pin three-bvh-csg to an exact version in your package.json (the library allows ^0.0.18; the Nov 24 upstream digest flagged breaking three-bvh-csg changes). Android, claude.ai, Hermes: no.

## YOLO install

YOLO (your own risk): skips the commit pin and the exact three-bvh-csg pin.
npm install github:pajama-studio/lowpoly-tree-generator.

## Install notes

Safe, but ask the user before installing.
Node and Three.js projects: install from git pinned to 4377dd6 (not on npm).
