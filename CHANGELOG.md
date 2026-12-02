# Changelog

## [Unreleased]

## [0.6.1] - 2026-12-02

### Changed
- Re-vendored `EnchiladaCurl` and `EnchiladaHTTP` from Extras master (Extras#63): `curl_close()` calls dropped. The function is deprecated in PHP 8.5 and has had no effect since PHP 8.0; handles are freed when the last reference goes. Removes the per-request deprecation notices on stderr under PHP 8.5.

## [0.6.0] - 2026-10-22

### Changed

- Re-vendored the Enchilada libraries in `libraries/` onto the
  EnchiladaCurl split: `EnchiladaCurl`, `EnchiladaMultiHTTP`, and
  `EnchiladaWorkerHTTP` now live in eponymous dirs as legacy globals on
  the abstract `EnchiladaCurl` base, vendored together with
  Tortilla and Comal from canonical upstream master. `EnchiladaHTTP`
  remains a standalone blocking client. The MCP library gains the
  prompt, completion, and elicitation classes plus `mcp.inc.php`.

### Added

- `tests/enchilada-curl/`: vendored curl behaviour suite plus the
  one-door-to-curl lint, run in CI on FreeBSD and Windows against
  `libraries/`.
