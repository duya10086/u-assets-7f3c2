# Resource Library

This repository is a low-profile public resource library for the Unbound creative toolbox.

## Structure

- `catalog.json`: machine-readable index for importable character cards and presets.
- `official/`: curated releases. The toolbox treats these entries as read-only.
- `user-modifications/`: personal variants and working copies. Uploads must never overwrite files under `official/`.
- `drafts/`: separate research and development draft library. Drafts are not importable resources and are intentionally excluded from `catalog.json`.

## Sharing and visibility

The repository is public so anyone with its URL can access and share resources. It is intentionally kept low-profile: no descriptive repository topics or promotional links are required. Public repositories cannot be made truly unsearchable; do not store secrets, private data, or credentials here.

## Resource format

Catalog entries use stable IDs and include type, version, path, format, and optional base-version metadata. Resource files are downloaded as data and must never be executed as code by the toolbox.

## Adding resources

Add the resource file first, then add or update its entry in `catalog.json`. Use a unique ID. Official and personal-modification paths are separate by design.

## Draft library

Use `drafts/README.md` for the draft-library policy and `drafts/research/` for research archives and topic papers. Draft documents are not surfaced by the resource-center catalog and cannot be mistaken for published presets or character cards.
