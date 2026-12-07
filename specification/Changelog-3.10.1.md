# Changelog v3.10.1

Patch release on top of v3.10.0. No change to the wire format; the 409 responses only
document what servers could already return.

## Fixes

- **HTTP 409 declared consistently** — `'409': ConflictResponse` is now declared on the 19 `POST`
  operations that could already return a conflict but did not document it (bookings, booked
  offers, booking parts, fulfillments, exchange, refund, reimbursements, release, on-hold,
  documents, complaints, split and offers). Backport of
  [#1580](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1580) /
  [#1578](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1578)
  ([#1722](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1722))
- **Invalid schema examples corrected** — 11 `example` values that did not conform to their
  schema (quoted stop point names and house numbers, `PT0S` duration, absolute URI for
  `Warning.instance`, array example for `PlacePreferenceGroup.preferences`) now pass
  `redocly lint` ([#1394](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1394),
  [#1396](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1396),
  [#1719](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1719))

## Documentation

- **Place preferences** — `placeProperties` of place selections are linked to
  `availablePlacePreferences`
  ([#1676](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1676),
  [#1684](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1684))

## Release tooling

- `info.version` is `3.10.1` in the online API hub, and the release workflow checks the tag
  against it before building. The `v3.10` tag points at a commit whose hub still read
  `3.9.0`, so the v3.10 release has no bundled artifacts; this release ships them.

## Notes

- The webhook specification (`OSDM-online-webhook.yml`) is unchanged since v3.8 and keeps
  `info.version: 3.8.0`; the release therefore ships `OSDM-online-webhook-v3.8.0.yml`
  alongside the 3.10.1 API bundle.
