# Changelog v3.10.1

Patch release on top of v3.10.0. It adds optional properties (`Fulfillment.billingReferences`,
`status` in the trip specification request, `refundPaymentBreakdown`, `usedPaymentMethods` and the
rendering preferences on the fulfillment endpoints), deprecates the booking-level rendering fields,
documents the 409 responses servers could already return, and contains **one correction that
changes the wire format of v3.10.0**: `BookedOffer.exchangedBookedOfferRefs` is now an array
(see *Changes*).

## Additions

- **`Fulfillment.billingReferences`** — optional array of `BillingReferences` (`accountingRef`,
  `price`) carrying the fare billing information for the Fare Approach. Backport of
  [#1541](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1541) /
  [#1545](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1545), already present in
  v3.7.2, v3.8.1, v3.9 and v3.11. The schema is named `BillingReferences` as in v3.11; v3.7.2 to
  v3.9 call it `BillingReference`. Only the schema name differs, not the JSON.

- **`status` in the trip specification request** — optional `status` (`StopCallStatus`) on the
  `AlightSpecification`, `BoardSpecification` and `IntermediateSpecification` types of the trip
  specification request. Backport of the change already present in v3.6.4, v3.8.1, v3.9, v3.11
  and master
  ([#1557](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1557),
  [#1590](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1590),
  [#1558](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1558),
  [#1614](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1614))

- **`refundPaymentBreakdown`** — split reimbursements can now be expressed: an array of the new
  `RefundPaymentBreakdownItem` (`type`, `refundableAmount`, `voucherInformation`) on
  `RefundOffer`, `ExchangeOffer` and `ExchangeOperation`, plus `usedPaymentMethods` on
  `ExchangeOperationPatchRequest` to settle an exchange surcharge. For example, part of a
  refund is re-credited to a voucher and the rest returned to the original payment mean.
  Backport of the change already present in v3.8.1, v3.9, v3.11 and master
  ([#1369](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1369),
  [#1515](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1515),
  [#1595](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1595),
  [#1597](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1597))

- **Rendering preferences on the fulfillment endpoints** — `issuingLanguage`,
  `preferredFulfillmentMedia` and `requestedFulfillmentType` are optional on
  `POST /bookings/{bookingId}/fulfillments` and `PATCH /bookings/{bookingId}/fulfillments`, and
  query parameters on `GET /fulfillments/{fulfillmentId}` for providers that generate the document
  lazily. They apply to that call only and are never stored on the booking; a value given on the
  fulfillment call takes precedence over the booking-level field. The booking-level
  `requestedFulfillmentType` and `preferredFulfillmentMedia` on the booking request, the booking
  patch request and the exchange operation patch request are **deprecated** and will be removed in
  4.0.0. Backport of the change already present in v3.8.1, v3.9, v3.11 and master
  ([#1555](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1555),
  [#1556](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1556),
  [#1561](https://github.com/UnionInternationalCheminsdeFer/OSDM/pull/1561))

## Changes

- **`BookedOffer.exchangedBookedOfferRefs` is now an array** — **breaking compared with v3.10.0.**
  v3.10.0 published the property as a single `ExchangedBookedOfferRefs` object. Every other line
  (v3.8.1, v3.9, v3.11 and later) defines it as an array of `ExchangedBookedOfferRefs`, so the
  single-object form was an error in v3.10.0 and is corrected here. A client that reads the
  property as an object must read a list instead. `ExchangedBookedOfferRefs` also gets the
  missing `type: object`; its fields are unchanged
  ([#1437](https://github.com/UnionInternationalCheminsdeFer/OSDM/issues/1437))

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
