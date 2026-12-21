# Opentrons Knowledge 10.2.0-k1

Target Opentrons release: **v10.2.0**

## Source pins

| Source | Pin |
|--------|-----|
| Protocol API + shared-data | `v10.2.0` @ `2b1f7fdafc22ab8de8c1b4ce679afb63347692bc` |
| Official docs | `mkdocs-2026-12-14` @ `d8e2541e5b8cb65be0c873f085ac2b69cea1ca7b` |
| Opentrons AI v1 guides | edge `1b74e9d0b7fd47b15ad8725cfa7ac8d248e07766` (`pd/` excluded) |
| Protocol Designer | `protocol-designer@9.0.1` @ `677274a40c5d22044c4efe7365d4904a56eeefd4` |

Resolved on 2026-12-16 from the Opentrons remote.

`v10.2.0` is the robot-stack tag (2026-12-08). Protocol API and shared-data are
that commit. `MAX_SUPPORTED_VERSION` in `api_support` is `APIVersion(2, 31)`,
the same constant as on `v10.0.0`.

`mkdocs-2026-12-14` is the latest production `mkdocs-YYYY-MM-DD` tag. It sits
on `docs-release-10.2.0`, after `v10.2.0`, and after `mkdocs-2026-10-21`. The
monorepo site (`docs/mkdocs.yml`) publishes `apiLevel` 2.31 and
`robot_stack_version` 10.2.0. The docs tree inside tag `v10.2.0` still reports
2.30 / 10.0.0, so this pin is the production docs surface, not the software tag.
The standalone `docs/python-api/mkdocs.yml` on the same tag still says 2.30 /
10.0.0. The corpus renders the monorepo site.

On 2026-12-16 the latest production `protocol-designer@X.Y.Z` tag is still
`protocol-designer@9.0.1`. Tags matching `staging-protocol-designer@*`,
`pd-test*`, or `protocol-designer@*` with `-alpha`, `-beta`, or `-rc` are
ignored. The pin is independent of the robot-stack `v10.2.0` pin. Predicates
run the v9.0.1 functions against shared-data `v10.2.0`.

The AI guides are pinned to edge commit
`1b74e9d0b7fd47b15ad8725cfa7ac8d248e07766`, the merge of
[Opentrons/opentrons#22898](https://github.com/Opentrons/opentrons/pull/22898)
on 2026-12-17. That commit syncs the guides to `mkdocs-2026-12-14` and adds
`vacuum_module_usage.md`. No `ai-server@*` tag contains the sync yet; the
latest deployed tag is still `ai-server@0.0.24`. The pin is the commit, with
no tag. On 2026-12-21, `origin/edge` at
`3f5833b7e13e97bf2b923addf746a713b5e15cff` has the same
`opentrons-ai-server/api/storage/docs` tree. `pd/` stays excluded.

## What changed from 10.0.0-k5

Same artifact shape as **10.0.0-k5**: `raw/`, `corpus/`, `canonical/`,
`retrieval/`, and evaluated Protocol Designer JSON. Schema version stays `1`.
The retrieval configuration is unchanged; the build re-runs the experiment
grid into this corpus's `reports/retrieval-eval.json`.

### Shared-data (`v10.0.0` to `v10.2.0`)

Schema 2 Opentrons labware definitions go from 154 load names to 162.
`schema3test_*` definitions stay excluded from the Protocol Designer predicate.
Against that labware, the v9.0.1 predicate accepts 25 absorbance-reader plates
(was 23), 77 Flex Stacker labware (was 71), and 60 adapters (was 55). The
allowlists themselves are unchanged, because they come from the Protocol
Designer source.

Added:

- `cytiva_96_wellplate_1000ul_longtip_filter`
- `cytiva_96_wellplate_1000ul_shorttip_filter`
- `cytiva_96_wellplate_350ul_filter`
- `empore_96_wellplate_1200ul_c18_filter`
- `lunanano_96_wellplate_1000ul_filter`
- `millipore_96_wellplate_300ul_hts_ip_filter`
- `opentrons_vacuum_manifold_spacer_12.8mm`
- `opentrons_vacuum_manifold_spacer_3.2mm`
- `opentrons_vacuum_manifold_spacer_5.2mm`
- `opentrons_vacuum_manifold_spacer_7.25mm`

Removed:

- `opentrons_vacuum_manifold_spacer_short`
- `opentrons_vacuum_manifold_spacer_tall`

Also updated: `vacuumModuleV1` offsets and height, 96-channel pipette
`defaultReturnTipHeight` values, and the OT-3 standard deck definition.

### Official docs

Production docs add the Vacuum Module manual, Python API vacuum pages (version
2.31), the 2.31 / 10.2.0 row on the versioning page, and the 10.1.0 / 10.2.0
doc edits that landed after `mkdocs-2026-09-30`. The Python API examples page
is now a section: the serial dilution example is
`python-api/examples/liquid-handling/#dilution`. `python-api/modules/vacuum/`
is in search. `python-api/reference/vacuum/` stays excluded.

### Unchanged pins

- Protocol Designer tag and commit, and the raw TypeScript paths
- AI v1 guides now come from the edge commit that merged
  Opentrons/opentrons#22898. `pd/` stays excluded.
- `corpus_schema_version: 1`
- Retrieval settings (kinds, chunking, enrichment, tokenizer)

## Record counts

| Records | 10.0.0-k5 | 10.2.0-k1 |
|---------|-----------|-----------|
| Entities | 445 | 453 |
| Relationships | 29046 | 29893 |
| Retrieval documents | 1916 | 2039 |
| Retrieval chunks | 2063 | 2189 |
| Canonical documents | 276 | 295 |
| Raw files | 1235 | 1251 |
| Source files | 1268 | 1284 |

## Build

The build needs Node.js >= 24.22.1 (Opentrons `edge`) and npm, because it runs
`npm ci` in `tools/protocol-designer-export` when `node_modules/` is missing.
The local Opentrons clone must contain the tags above (`git fetch origin --tags`).

```bash
uv run opentrons-knowledge build \
  --manifest corpora/10.2.0-k1/source-manifest.yaml \
  --opentrons-repo ../opentrons \
  --output dist
uv run opentrons-knowledge validate --corpus dist/opentrons-knowledge-10.2.0-k1
uv run opentrons-knowledge pack --corpus dist/opentrons-knowledge-10.2.0-k1
```

Git tag for release: `knowledge-v10.2.0-k1`

Local pack (not published):

```text
dist/opentrons-knowledge-10.2.0-k1.tar.zst
sha256:ca8f7a998625357a1bf2bb4d4250ece20762f3dbc88d1c5317f8e16f34ab9551
105396199 bytes
```

Directory digest from `verify`: `sha256:ad145818b4a35dfa1b0a87d18dc44173d56cf09d34860f1c8962afadf71e2d6a`
