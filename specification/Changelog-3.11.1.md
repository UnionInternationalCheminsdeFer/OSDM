# Changelog v3.11.1

Patch release on top of v3.11.0. No change to the API surface or to the wire
format.

## Fixes

- **Invalid schema examples corrected** — 11 `example` values that did not conform to their
  schema (quoted stop point names and house numbers, `PT0S` duration, absolute URI for
  `Warning.instance`, array example for `PlacePreferenceGroup.preferences`) now pass
  `redocly lint` ([#1394](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1394),
  [#1396](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1396),
  [#1718](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1718))

## Documentation

- **Place preferences** — `placeProperties` of place selections are linked to
  `availablePlacePreferences`
  ([#1676](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1676))

## Release tooling

- The v3.11 tag was pushed while the hub still read `info.version: 3.9.0`, so the release
  workflow failed and the v3.11 release has no bundled artifacts. `info.version` is now
  corrected and the release workflow checks the tag against it before building
  ([#1648](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1648),
  [#1717](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1717)). This release
  ships the bundled artifacts, together with `Changelog-3.11.0.md`.

## Notes

- The webhook specification (`OSDM-online-webhook.yml`) is unchanged since v3.8 and keeps
  `info.version: 3.8.0`; the release therefore ships `OSDM-online-webhook-v3.8.0.yml`
  alongside the 3.11.1 API bundle.
