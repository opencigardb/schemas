# Open Cigar DB — Schemas

JSON Schema (draft 2020-12) definitions for every canonical catalog and
common entity, per RFC-0003 and `docs/data-model/`. This is the machine-
readable counterpart to the data-model docs — per
`docs/data-model/README.md`: *"The Data Model defines the meaning of
fields. JSON Schemas define machine-readable validation. Every entity
document should correspond to a JSON Schema."*

## Populated

Every entity below has a complete, authoritative doc in
`docs/data-model/catalog/*.md` or `docs/data-model/common/country.md`, and
a real schema here to match:

- `catalog/manufacturer.schema.json`
- `catalog/brand.schema.json`
- `catalog/product-line.schema.json` — schema only, no data yet (see below)
- `catalog/cigar.schema.json` — schema only, no data yet (see below)
- `catalog/factory.schema.json`
- `catalog/release.schema.json` — depends on Cigar data existing
- `catalog/packaging.schema.json` — depends on Cigar data existing
- `common/country.schema.json`
- `shared/ulid.schema.json`, `url.schema.json`, `markdown.schema.json`,
  `enums.schema.json`, `common.schema.json`

## Deferred — do not add schema content here without a doc first

`common/alias.schema.json`, `redirect.schema.json`, `source.schema.json`,
`shape.schema.json`, `vitola.schema.json`, `tobacco.schema.json`, and
`leaf.schema.json` are intentionally left empty. Every catalog doc that
references them (`cigar.md`, `product-line.md`, `release.md`,
`packaging.md`) links to a corresponding
`docs/data-model/common/{alias,redirect,source,shape,vitola,tobacco,
leaf}.md` — **none of which exist yet**. Only `docs/data-model/common/
country.md` is real. Writing a schema ahead of its data-model doc would
invert the relationship this project has explicitly chosen (doc defines
meaning, schema defines validation) — the honest move is writing the doc
first, not fabricating a schema from the rough sketch in
`docs/architecture/erd.mmd`, which disagrees with the detailed docs on
several field names and enum casings anyway.

## Why Cigar has a schema but no data

`catalog/cigar.schema.json` requires `product_line_id`, `vitola_id`, and
`blend_id` — all non-nullable — matching `cigar.md` exactly. The catalog's
actual source data (`cigargeeks_results.json`, ingested by `api/`) has no
real product-line, vitola, or blend structure to reference honestly, and
`product-line.md` explicitly prohibits inventing a placeholder Product Line
without a formal project rule:

> A placeholder such as `Unknown`, `General`, or `Main Line` should not be
> created without a formal project rule.

So the schema is written (for documentation completeness — it doesn't need
data to exist), but no `catalog/manufacturers/**/cigars/*.json` files exist
yet. Only Manufacturer and Brand are actually migrated
(`api/scripts/migrate-catalog.ts`) — both are `status: stable` in their
docs and fully derivable from what the catalog already has.

## Conventions

- `$id` uses a `https://schemas.opencigardb.com/...` namespace for future
  hosting; cross-file references use relative `$ref` paths
  (`"../shared/ulid.schema.json"`) so they resolve locally without network
  access — there's no validator wired up yet to consume these.
- Every enum is copied verbatim from its entity doc's "Enumerations"
  section into `shared/enums.schema.json`, referenced via
  `$ref": "../shared/enums.schema.json#/$defs/EnumName"`.
- `shared/ulid.schema.json`'s pattern must stay in lockstep with
  `api/src/lib/id.ts`'s `isUlid()`.
