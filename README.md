# Orca Community Plugins — catalog mirror

A slim mirror of the catalog file only. The full catalog repository
(`stablyai/orca-community-plugins`, ~490 MB) cannot be shallow-cloned inside
Orca's 120-second fetch budget on a slow link, so this repository carries just
the files Orca reads when adding a catalog source: `orca-catalog.json`
(plus the small metadata files for reference).

- Content: unmodified copy of `orca-catalog.json` from `stablyai/orca-community-plugins` @ `main`
- Owner: `stablyai` (the Orca organisation); plugin listings belong to their authors
- Plugin code is **not** in this repository: installs fetch each plugin's own
  release from `https://github.com/stablyai/orca-community-mirror.git` by tag.

Add it in Orca with:

- URL: `https://github.com/zxcsbd2010/orca-community-catalog.git`
- Ref: `main`

Known difference from the upstream source: plugin icon/screenshot previews are
not mirrored here, so the marketplace lists plugins without images.
