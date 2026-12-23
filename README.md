# Unbound Official Resource Library

This repository contains reviewed, distributable resources for the Unbound creative toolbox. Only released resources belong here.

## Structure

- `catalog.json`: machine-readable index for importable resources.
- `official/`: curated, versioned releases. Treat these entries as read-only.
- `user-modifications/`: legacy compatibility area for older personal variants. New personal uploads belong in the separate uploads repository.

## Related repositories

- [Draft library](https://github.com/duya10086/unbound-drafts): research, architecture notes, experiments and unfinished specifications. Drafts are not importable resources.
- [Personal uploads](https://github.com/duya10086/unbound-uploads): user-provided presets, character cards, worldbooks and personal variants.
- [Plugin source](https://github.com/duya10086/unbound-memory): Unbound Creative Toolbox source code.

## Sharing and visibility

This repository is public so resources can be downloaded and shared. Do not store secrets, private data or credentials here. Public repositories are accessible to anyone.

## Resource format

Catalog entries use stable IDs and include type, version, path, format and optional base-version metadata. Resource files are data; the toolbox must never execute them as code.

## Publishing

1. Review and validate a resource before release.
2. Add the final resource file under `official/`.
3. Add or update its entry in `catalog.json` using a unique stable ID.
4. Keep development drafts in the draft library and personal originals in the uploads repository.
5. Never overwrite an official release with a personal modification.
