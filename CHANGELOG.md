# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v0.4.5] - 2026-12-08

### Fixed

- The download cache keeps the files of each source folder in their own subfolder, named by a
  hash of the URL without the file name. Files with the same name from different folders, such
  as one archive per year, no longer share a cache entry. Existing caches are not reused.

## [v0.4.4] - 2026-11-09

### Added

- `crs` on a converter: the CRS all sources are reprojected to. Converters with sources in
  different CRS need it and fail with a clear error without it.

### Fixed

- Writing GeoParquet no longer fails for date-times with more than millisecond precision: they
  are stored in milliseconds, as the specification defines.

## [v0.4.3] - 2026-11-07

### Added

- `side_files` on a converter: sources that are tables to join (e.g. a CSV), not geodata.
  They are downloaded with the other sources, left out of the geodata and read with
  `read_side_file()`, e.g. in `migrate()`. Per-file conversion passes them to every part.

### Changed

- Converters read a shapefile through its `.shp` only, so its parts (`.shx`, `.dbf`, `.prj`, ...)
  can be listed in `sources` one by one.

### Fixed

- Converters no longer fail on GeoJSON features without a top-level `id`.
- Converters and `vec merge` write the columns and the collection metadata in a fixed order (e.g. the order of the column mapping or of the included properties) instead of a random order that changed between runs, so files are reproducible.
- Schemas with different `enum`, `geometryTypes`, minimum/maximum or `items` constraints no longer
  conflict when merged: a collection's schemas restrict each other (e.g. enums are intersected),
  while `vec merge` keeps the data of every dataset valid (e.g. enums are joined).
- `vec merge` only keeps a property required if every merged dataset requires it.

## [v0.4.2] - 2026-10-30

### Added

- `PerFileConverterMixin`: converts each source of a converter on its own and merges the parts,
  for sources that do not fit into memory together.

### Fixed

- Longer HTTP download limit, 5 minute can be too short
- `--compression none` no longer fails in the DuckDB converter and in `vec merge` with DuckDB.

## [v0.4.1] - 2026-10-25

### Added

- `request_headers` on a converter: headers sent with every download, e.g. a browser
  User-Agent for a server that refuses other clients.

### Changed

- The DuckDB converter downloads sources DuckDB cannot read in place, such as archives, also
  without a cache: to a temporary folder, as the GeoDataFrame-based converter does.

### Fixed

- The DuckDB converter no longer adds a column for each `key=value` folder in the path of a
  source or output file, such as `year` for an output in `year=2024/`.

## [v0.4.0] - 2026-10-06

### Added

- `vec merge` merges local GeoParquet files that are all in the target CRS with DuckDB,
  without loading them into memory; `--engine` chooses the engine explicitly.
- `vec merge --crs first` keeps the CRS of the first dataset, the default is still EPSG:4326.
- `merge_parquet` accepts `properties` to restrict the merged properties.
- `vec merge --no-strict` warns instead of failing if the merged dataset would be invalid
  and writes it anyway; `merge_parquet` has a `strict` parameter (default: `True`).
  See the README for the differences between the modes.

### Changed

- GeoParquet files get at least ten row groups: a file under 250,000 rows is written in smaller
  groups instead of 25,000 rows each, so every group covers a small area and a reader can
  skip it. A group has at least 2,048 rows, so a file under 20,480 rows gets fewer groups.
  Larger files are unchanged.
- **Breaking:** `vec merge` keeps all properties by default, `--include` restricts them to
  the core properties plus the given ones and `--exclude` removes any property except for
  the geometry. It reports required properties that are not included, also collection-only
  ones.
- `vec merge` stores the collection in a column only if the datasets have multiple
  collections or a dataset has a collection column, otherwise only in the collection
  metadata.
- `vec merge` keeps properties without any value instead of removing them, so the
  merged dataset has the same properties with both engines.
- **Breaking:** `vec merge` is strict by default: it fails if the merged dataset would be
  invalid, e.g. because an id repeats within a collection.
- **Breaking:** Merging fails before reading any data if the datasets use different
  versions of the Vecorel specification or of an extension.
- **Breaking:** Merging doesn't drop features with an empty or missing geometry anymore
  (`merge_parquet` did): they are an error in strict mode, otherwise they are kept with
  a warning.
- The message for missing required values names the missing properties with counts,
  instead of showing the SQL condition.

### Fixed

- `merge_parquet` no longer drops a property that each part kept as a constant in
  its collection but on which the parts disagree; it becomes a column again, with the
  data type of its schema, as in `vec merge`.
- Merging no longer overwrites the schemas of a collection that occurs in multiple
  datasets, it unites them.
- Merging warns about collection-only properties that differ between the datasets
  and have to be removed.
- Merging fills in missing collection values of datasets that only list a single
  collection in `schemas`.
- `vec merge` handles constants correctly: arrays and objects are no longer spread over
  the rows or dropped, constants that all datasets share stay in the collection, and
  constants get the data type of their schema, e.g. binary values are decoded instead
  of written as base64 text.
- Merging reports a constant that doesn't fit the data type of its schema, with the
  property and the file, instead of failing with an Arrow error.
- `merge_parquet` checks and numbers repeating ids per collection instead of across
  all collections, and checks the required properties per collection.
- `merge_parquet` recomputes the bbox, which was empty for the rows of GeoParquet 1.0 parts.
- Columns without any value are no longer moved to the collection, which wrote NaN
  (invalid JSON) or failed for nullable integers.
- `get_pyarrow_type` no longer modifies the schema of objects with `patternProperties`.
- Validation checks that all features in GeoParquet files have a collection that is
  listed in `schemas`, and the required properties per collection instead of requiring
  the properties of all collections for all features.
- Validation checks the schemas of all collections, not only the first one.
- Validation no longer fails with a `KeyError` for GeoParquet files with multiple
  collections, but without a collection column.
- Reading GeoJSON with a limit or a selection of properties no longer fails for features
  without a geometry.
- Writing no longer fails for a date property with the same value for all features, the
  value is stored as an ISO 8601 date in the collection.
- `create-stac-collection` takes the bbox from the geometries in EPSG:4326. It
  transformed the corners of the source bbox, which in a projected CRS reach beyond
  the data.

## [v0.3.1] - 2026-09-24

### Fixed

- ZIP archives compressed with Deflate64 are extracted through `inflate64` (a
  dependency of py7zr, now declared). They required `zipfile-deflate64`, which was
  not declared and has no wheels for Python 3.11+.

## [v0.3.0] - 2026-09-24

### Added

- `download_files()` now handles multi-volume 7z archives: URIs ending in `.7z.001`,
  `.7z.002`, ... that share a name are downloaded together and extracted as one 7z
  stream, with the target paths read from whichever part carries them (fiboa/cli#312).
- `id_columns` (with `id_separator`, default `-`): composes `id` by joining the
  named columns, after the column migrations ran. Integer-typed float columns are cast
  losslessly, so an id part does not render as `4.0`.
- Conversions report how many geometry parts the geometry repair removed;
  previously they vanished silently (#33).

### Changed

- Conversions no longer drop rows with missing required values: any row without a value
  for a required property fails the conversion, so each dataset handles such rows
  explicitly (#33).
- Converters no longer split multi-part geometries into one row per polygon (#47).
  Features keep the geometry modeling of the source, so ids, row counts and attribute
  values (such as an area) stay 1:1 with it. Rows without a polygonal geometry
  are dropped with a warning. Use `vec improve --explode-geometries` when single polygons
  are needed.
- Converters now guarantee unique ids (#47): ids that repeat — a source without unique
  ids, or rows repeating across merged parts — are numbered with a `~<n>` suffix
  (`id~1`, `id~2`, ...).
- Converters number the rows (over all source files) as `id` when no column is mapped
  to `id`, or when the mapped column is missing from the data (#47). Previously the
  per-file numbering also repeated ids after a multi-file read.
- `vec improve --explode-geometries` numbers the ids of the parts it creates (`~<n>`),
  so the result keeps unique ids.

### Removed

- `max_dropped_share`, as rows with missing required values are no longer dropped (#33).
- The `index_as_id` flag and the `"id": "id"` mapping it required (#47).

### Fixed

- A download that ends before its `Content-Length` is reached now fails instead
  of caching the partial file, which a later run would otherwise reuse as if it were
  complete (#46).

## [v0.2.20] - 2026-09-17

### Changed

- `BaseConverter.convert()` chooses a default variant when none is given, before
  `get_urls()` runs: the latest year when the variants are years, otherwise the first
  declared one (`default_variant()`). A converter that overrides `get_urls()` no longer has
  to repeat the default, and it is also set when the input files are supplied by the user.

## [v0.2.19] - 2026-09-17

### Added

- `DuckDBBaseConverter.merge_parquet()`, which combines Vecorel GeoParquet files
  into one, checked and sorted over the whole set. `convert()` now ends in the same
  `write_query()`, so there is one route from a query to a packaged file (#36).
- `BaseConverter.dehydrate` (default `True`). Set it to `False` when a conversion
  writes one part of a dataset: constants would otherwise be judged over the part and
  a property that varies between parts is lost (#35).

### Changed

- Require `aiohttp>=3.13.5`, which allows downloads from servers that send duplicate
  headers, such as Zenodo (#41).

### Fixed

- A constant pinned to the feature level was passed to DuckDB as a bound parameter,
  which a `COPY` binds before its subquery's, so the output went to a file named after the
  constant.
- An integer column with a null value read back as float64, so validation
  rejected every value in it (#37). Integers are now read into pandas' nullable
  dtypes, which also keeps int64 values that float64 cannot represent exactly.
- A failed download left an empty file in the cache that later runs treated as
  cached, so they never retried and failed with an unrelated error (#43). Downloads now
  stream to a `.part` file that is renamed only after a clean close.

## [v0.2.18] - 2026-09-14

### Added

- An experimental `DuckDBBaseConverter` to convert large Parquet-based datasets
  without loading them into memory. Its output matches the default converter
  (geometry handling, Hilbert order, data types, metadata, file packaging).
  `duckdb` is a new dependency.
- Converters warn when no column is mapped to `id` and when the id column is not unique.

### Changed

- Converters record the collection id in the collection metadata and no longer add a
  constant `collection` column. Previously files without constant columns were written
  without any collection id.
- Converters drop rows that can never validate (missing required values, empty or
  missing geometries). Missing required values are dropped only up to the new
  `max_dropped_share` (default 1%), above it the conversion fails.
- Converters fail when both `sources` and `variants` are declared.
- Converters load all schemas upfront with retries, so a temporary network issue
  no longer kills a long conversion at the very end.
- Send `User-Agent: vecorel-cli` on HTTP downloads instead of fsspec's default. Servers that
  reject the default answer 403, which surfaced as `FileNotFoundError` naming only the URL and
  read as a dead source.

## [v0.2.17] - 2026-09-03

### Fixed

- Read GeoJSON as UTF-8, which the format mandates, instead of following the platform locale.
  The locale default is cp1252 on Windows, where `Grünland` silently became `GrÃ¼nland` — in
  converters, and in `describe`, `merge` and `validate`. Writing now states UTF-8 explicitly too,
  which leaves the output unchanged.
- Accept a byte order mark when reading GeoJSON, instead of failing with
  `JSONDecodeError: Unexpected UTF-8 BOM`. Output still never contains one.

## [v0.2.16] - 2026-08-29

### Changed

- Sort converter output by Hilbert distance against the CRS's total bounds instead of by raw WKB byte order.

### Fixed

- Exit with a non-zero exit code when a command reports a failure (e.g. `vec validate-schema` on an invalid schema) [#27](https://github.com/vecorel/cli/issues/27)
- Keep collection-only properties in the collection metadata when merging collections,
  e.g. in `create-geoparquet` and `merge`.
  Properties are kept if they have the same value in all source collections.
  [#26](https://github.com/vecorel/cli/issues/26)

## [v0.2.15] - 2026-02-16

### Added

- A `get_default_collection` to the Registry

## [v0.2.14] - 2026-02-13

### Added

- Enable verbose mode via env `VECOREL_VERBOSE` set to `1`

### Changed

- Converters: Load the most specific class for converters
- Converters: Made glob recursive, so it can be used for multiple directories

### Fixed

- Converters: Move block size check so that it applies for all downloads
- Converters: Avoid error with license set to None

## [v0.2.13] - 2026-02-13

### Added

- Option to set compression level, zstd defaults to 15
- Support for Python 3.14

### Changed

- Change default compression to zstd
- Replace flatdict from pypi with a local version to avoid pkg_resource install issues
- Updated dependencies (especially catering for future pandas versions)

### Removed

- Support for Python 3.10

## [v0.2.12] - 2025-12-08

### Added

- Enable Converter.columns list and tuple types
- BaseConverter get_columns hook to customize columns after reading the file

### Changed

- Change default temporal property to datetime
- Update STAC processing extension

## [v0.2.11] - 2025-10-09

### Fixed

- XML/HTML-like tags (with < and > characters) in logs are properly escaped for loguru

## [v0.2.10] - 2025-10-09

### Changed

- Set the default temporal_property for STAC collection creation to `determination:datetime` instead of `determination_datetime`

### Fixed

- XML tags in logs are properly escaped for loguru

## [v0.2.9] - 2025-10-09

### Added

- Converters: `column_filters` allows to inverse the mask

### Fixed

- Fix use of license and provider in converter list
- Various small bug fixes and type hint fixes

## [v0.2.8] - 2025-09-13

### Fixed

- Fix issue with schema requests due to changes in the "firewall" by ReadTheDocs that sits in front of the PROJJSON schema

## [v0.2.7] - 2025-08-29

### Changed

- `create-stac-collection`:
  - Don't set empty strings / only provide properties that have value
  - Detect the collection id more robustly

## [v0.2.6] - 2025-08-29

### Changed

- Move ValidateData.required_schemas to Registry.required_extensions and adapted ValidateData accordingly

## [v0.2.5] - 2025-08-29

### Added

- `unrar` dependency
- `create-stac-collection`: Support for GeoJSON input
- Allow to set a list of required schemas for validation

### Fixed

- Fix deprecation warning for `re.sub`
- `create-stac-collection`: Set temporal property parameter from none to the actual configured default

## [v0.2.4] - 2025-08-27

### Changed

- Code refactoring

### Fixed

- Encode numpy datatypes correctly when exporting to JSON

## [v0.2.3] - 2025-08-26

### Changed

- Better support for merging schemas

## [v0.2.2] - 2025-08-25

### Added

- Return value to `ConvertData.check_datasets`

### Changed

- Make the whole library easier to rebrand and reuse

### Fixed

- Separate CLI creation from `__init__.py` files to avoid import race conditions
- Fix geopandas `datetime64` data type conversion issue

## [v0.2.1] - 2025-08-25

### Changed

- Updated to use the Geometry Metrics Extension

### Fixed

- Fixed various hardcoded vecorel instances in rename-extension
- Fixed registry to be overridable by other CLI tools

## [v0.2.0] - 2025-08-15

### Added

- Internal `py-package` parameter to the `convert` command

### Changed

- Migrate from vecorel.github.io to vecorel.org

### Fixed

- Bugfixes

## [v0.1.0] - 2025-08-15

### Added

- First release based on vecorel CLI 0.1.0

[Unreleased]: <https://github.com/vecorel/cli/compare/v0.4.5...main>
[v0.4.5]: <https://github.com/vecorel/cli/compare/v0.4.4...v0.4.5>
[v0.4.4]: <https://github.com/vecorel/cli/compare/v0.4.3...v0.4.4>
[v0.4.3]: <https://github.com/vecorel/cli/compare/v0.4.2...v0.4.3>
[v0.4.2]: <https://github.com/vecorel/cli/compare/v0.4.1...v0.4.2>
[v0.4.1]: <https://github.com/vecorel/cli/compare/v0.4.0...v0.4.1>
[v0.4.0]: <https://github.com/vecorel/cli/compare/v0.3.1...v0.4.0>
[v0.3.1]: <https://github.com/vecorel/cli/compare/v0.3.0...v0.3.1>
[v0.3.0]: <https://github.com/vecorel/cli/compare/v0.2.20...v0.3.0>
[v0.2.20]: <https://github.com/vecorel/cli/compare/v0.2.19...v0.2.20>
[v0.2.19]: <https://github.com/vecorel/cli/compare/v0.2.18...v0.2.19>
[v0.2.18]: <https://github.com/vecorel/cli/compare/v0.2.17...v0.2.18>
[v0.2.17]: <https://github.com/vecorel/cli/compare/v0.2.16...v0.2.17>
[v0.2.16]: <https://github.com/vecorel/cli/compare/v0.2.15...v0.2.16>
[v0.2.15]: <https://github.com/vecorel/cli/compare/v0.2.14...v0.2.15>
[v0.2.14]: <https://github.com/vecorel/cli/compare/v0.2.13...v0.2.14>
[v0.2.13]: <https://github.com/vecorel/cli/compare/v0.2.12...v0.2.13>
[v0.2.12]: <https://github.com/vecorel/cli/compare/v0.2.11...v0.2.12>
[v0.2.11]: <https://github.com/vecorel/cli/compare/v0.2.10...v0.2.11>
[v0.2.10]: <https://github.com/vecorel/cli/compare/v0.2.9...v0.2.10>
[v0.2.9]: <https://github.com/vecorel/cli/compare/v0.2.8...v0.2.9>
[v0.2.8]: <https://github.com/vecorel/cli/compare/v0.2.7...v0.2.8>
[v0.2.7]: <https://github.com/vecorel/cli/compare/v0.2.6...v0.2.7>
[v0.2.6]: <https://github.com/vecorel/cli/compare/v0.2.5...v0.2.6>
[v0.2.5]: <https://github.com/vecorel/cli/compare/v0.2.4...v0.2.5>
[v0.2.4]: <https://github.com/vecorel/cli/compare/v0.2.3...v0.2.4>
[v0.2.3]: <https://github.com/vecorel/cli/compare/v0.2.2...v0.2.3>
[v0.2.2]: <https://github.com/vecorel/cli/compare/v0.2.1...v0.2.2>
[v0.2.1]: <https://github.com/vecorel/cli/compare/v0.2.0...v0.2.1>
[v0.2.0]: <https://github.com/vecorel/cli/compare/v0.1.0...v0.2.0>
[v0.1.0]: <https://github.com/vecorel/cli/compare/v0.1.0>
