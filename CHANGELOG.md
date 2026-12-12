# Changelog — Beckn Protocol Core Schema

All notable changes to the Beckn Protocol Core Schema are documented in this file.

This changelog follows the format: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**, **Security**. Change classifications (Patch / Minor / Major / Informative) are noted per entry, as defined in [GOVERNANCE.md § 5.1](./GOVERNANCE.md).

---

## 2026-12-12 — `Credential/v2.0/schema.json`: require `type` in the W3C VC branch (#78)

**Classification:** Fix, made in place to `Credential/v2.0` (not Minor; no new `v2.1/` directory). No schema term, property or version number changes.

The `attributes.yaml` counterpart was fixed on 2026-12-08; this entry applies the same fix to `schema.json`, which consumers such as `Person/v2.0/schema.json` and `Organization/v2.0/schema.json` reference.

### Fixed

- `Credential/v2.0` (`schema.json`): the W3C Verifiable Credential branch of the `oneOf` now requires `type`, matching `attributes.yaml` after #77. The branch previously accepted any object, so a `Document` matched both branches and a JSON Schema validator reported it as valid against more than one schema in `oneOf`.

### Newly rejected

- A bare object with no `type` no longer matches the W3C VC branch. The branch is opaque, but every W3C Verifiable Credential carries `type`, so this does not reject a real credential. Objects that matched only the `Document` branch are unaffected.

---

## 2026-12-08 — v2.0 schemas no longer require `@context` or `@type`

**Classification:** Fix, made in place to published v2.0 directories (no new directories, no version number changes). Nothing that validated before is rejected.

Found by loading all 441 published `attributes.yaml` files on schema.nfh.global the way the ONIX adapter's extended-schema validation does.

### Fixed

- `Catalog`, `Form`, `Fulfillment`, `Invoice`, `Item`, `Offer`, `RatingInput`, `SupportInfo` and `Tracking` v2.0 no longer require `@context` or `@type`; `CategoryCode`, `Descriptor`, `DisplayedRating`, `Rating` and `TimePeriod` v2.0 no longer require `@type`. Changed in `attributes.yaml` and `schema.json`; the properties themselves are unchanged. The adapter removes both keys from an object before validating it, so objects of these types could never pass there. Their v2.1 versions, where one exists, require neither (`DisplayedRating` has no v2.1). Where the `required` list became empty the key is removed; `Form` and `SupportInfo` v2.1 keep `required: []`, which means the same.

### Newly accepted

- Objects of these fourteen types without `@context` or `@type`, where a validator does not remove the keys first.

### Not changed here

- `CodedValue/v2.1` still requires both: its `@context` names a coding authority, not a schema pack, so it needs an adapter fix (beckn/beckn-onix#974).

---

## 2026-12-08 — Refs to removed classes fixed so eight v2.0 schemas load (#56)

**Classification:** Fix, made in place to eight published v2.0 directories and `CodedValue/v2.1` (not Minor; no new directories). These files referenced classes that were removed (`BecknAction`, `BecknEndpoint`, `ContactHandle`, `DistributionChannel` in 267461ea; `RetailCoreItem` in 390277e3), so they returned 404 when resolved and could not be loaded by any tool, including the ONIX adapter.

Why in place: consumers reference these URLs, so a new directory would leave them returning 404.

Newly accepted: `TransactionEndpoint` and `LineageEntry.action` now accept `beckn/catalog/publish` and `beckn/catalog/on_publish`, which the removed `BecknEndpoint` did not list. Both are actions in the `core-v2.0.0-lts` specification.

### Fixed

- `CallbackAction`, `RequestAction`: removed the `$ref` to the removed `BecknAction`; declared directly as deprecated objects.
- `TransactionEndpoint`: removed the `allOf` member pointing at the removed `BecknEndpoint`; defined directly as the endpoint enum.
- `LineageEntry`: `action` now references `TransactionEndpoint` instead of the removed `BecknEndpoint`.
- `GroceryItem`, `HomeAndKitchenItem`: removed the `allOf` member pointing at the removed `RetailCoreItem`; defined directly as objects. Retail now lives in [beckn/local-retail](https://github.com/beckn/local-retail) (`GroceryResource/v2.1`, `HomeAndKitchenResource/v2.1`).
- `SafetyPolicy.emergencyContact` and `SalesOfferPackage.distributions`: the removed `ContactHandle` and `DistributionChannel` were empty objects, so these fields are now `type: object`. They are not pointed at `Contact` (moved to beckn/logistics on 2026-11-12; no schema here references the logistics packs) or `CommunicationChannel` (a support/communication channel, not a sales distribution channel).
- `CodedValue/v2.1`: added the missing `schema.json`, which `CourseResourceAttributes` references.

Contributed by @AbhiPra24 (#73); maintainer changes to `SafetyPolicy`, `SalesOfferPackage` and this entry.

---

## 2026-12-08 — `Credential/v2.0`: `@context` no longer required in the W3C VC branch

**Classification:** Fix, made in place to `Credential/v2.0` (not Minor; no new `v2.1/` directory). No schema term, property or version number changes.

Why in place: `EnergyCredential/v2.0` and the credential packs built on it reference `Credential/v2.0` by URL, so a new directory would change nothing for them. The earlier `oneOf` fix (bac455ca) was also made in place.

### Fixed

- `Credential/v2.0` (`attributes.yaml`): the W3C Verifiable Credential branch of the `oneOf` now requires only `type`. The ONIX adapter's extended-schema path removes the top-level `@context` and `@type` from an object before validating it, so a credential built on `Credential/v2.0` that the adapter validated this way failed with `property "@context" is missing`. See issue #77.
- In `attributes.yaml`, `type` alone still separates the two branches: `Document` has no `type` property and does not allow additional properties. `schema.json` is not changed here; its VC branch already has no `required` list.

### Newly accepted

- A VC-shaped object with `type` and without `@context`.
- A Document-like object that carries a `type`: it now matches the VC branch.

Nothing that validated before is rejected.

---

## 2026-11-12 — Logistics schema packs moved to `beckn/logistics`

**Classification:** Major for this repository (schemas removed). No change for consumers of the published URLs.

### Removed

The 26 logistics schema packs now live in [beckn/logistics](https://github.com/beckn/logistics/tree/main/schema) and are published from there. Their URLs on `https://schema.nfh.global/<Name>/v2.0/` are unchanged.

- `Carrier`, `Consignment`, `Contact`, `Courier`, `DeliverySlot`, `Hub`, `Logistics`, `Package`, `Proof`, `ReturnPolicy`, `Shipment`, `TrackingUpdate`, `Waypoint`
- `LogisticsAlert`, `LogisticsCancellationPolicy`, `LogisticsDriver`, `LogisticsFare`, `LogisticsFareBreakup`, `LogisticsFeedback`, `LogisticsOperator`, `LogisticsPlace`, `LogisticsRating`, `LogisticsReceipt`, `LogisticsRoute`, `LogisticsSupportCase`, `LogisticsVehicle`

No schema that remains in this repository references any of them. See issue #29.

---

## [v2.0.0] — 2026-02-23

**Initial release of the Beckn Protocol Core Schema v2.0.**

This is the first versioned release of the core schema library, extracted and formalised from the Beckn Protocol v2.0 specification. The namespace for all schemas in this release is `https://schema.nfh.global/core/v2.0/`.

### Added

**New schemas (90 total):**

- `AcceptedPaymentMethod` — Enumeration of accepted payment methods for a transaction
- `Address` — Physical or postal address
- `Alert` — Notification or alert associated with an entity
- `Attributes` — Generic extensible attribute container
- `CancelAction` — Action object for cancellation requests
- `CancellationOutcome` — Result of a cancellation process
- `CancellationPolicy` — Policy governing cancellation terms
- `CancellationReason` — Reason for cancellation
- `Catalog` — Collection of items and offers provided by a provider
- `CatalogProcessingResult` — Result of catalog submission to a publishing service
- `CategoryCode` — Standardised category code
- `CheckoutTerminal` — Enumeration of checkout terminal types (BAP, BPP, POS, etc.)
- `ConfirmAction` — Action object for order confirmation
- `Constraint` — A constraint expression applied to an entity
- `Consumer` — The consumer participant in a transaction
- `Context` — The transaction context object carried in every API request
- `Contract` — A formalised agreement between buyer and provider (replaces `Order`)
- `ContractItem` — A line item within a Contract (replaces `OrderItem`)
- `Credential` — A verifiable credential or certificate
- `Descriptor` — Reusable descriptor for display text, images, and tags
- `DiscoverAction` — Action object for discovery requests
- `DisplayedRating` — Aggregated rating display object
- `Document` — A document or attachment associated with a transaction
- `Eligibility` — Eligibility criteria for an item or offer
- `Entitlement` — An entitlement granted by a provider
- `Error` — An error payload
- `ErrorResponse` — A full error response envelope
- `Feedback` — Feedback submitted by a participant
- `Form` — A form to be rendered at a checkout terminal
- `Fulfillment` — A fulfillment record associated with a contract
- `FulfillmentAgent` — The agent responsible for a fulfillment stage
- `FulfillmentMode` — The mode of fulfillment (delivery, pickup, etc.)
- `FulfillmentStage` — A stage within a multi-stage fulfillment
- `FulfillmentStageAuthorization` — Authorization required at a fulfillment stage
- `FulfillmentStageEndpoint` — Endpoint configuration for a fulfillment stage
- `GeoJSONGeometry` — A GeoJSON geometry object (Point, Polygon, etc.)
- `InitAction` — Action object for order initialisation
- `Instruction` — An instruction associated with a fulfillment or item
- `Intent` — The search intent expressed by a consumer
- `Invoice` — An invoice issued for a transaction
- `Item` — A product or service offered by a provider
- `Location` — A physical or virtual location
- `MediaFile` — A media file attachment
- `MediaInput` — Media input for visual/audio search
- `MediaSearch` — A media-based search request
- `MediaSearchOptions` — Options for a media search
- `Offer` — A promotional offer
- `OnCancelAction` — Callback action for cancellation
- `OnConfirmAction` — Callback action for confirmation
- `OnDiscoverAction` — Callback action for discovery
- `OnInitAction` — Callback action for initialisation
- `OnRateAction` — Callback action for rating
- `OnSelectAction` — Callback action for selection
- `OnStatusAction` — Callback action for status
- `OnSupportAction` — Callback action for support
- `OnTrackAction` — Callback action for tracking
- `OnUpdateAction` — Callback action for update
- `Organization` — An organisation entity
- `Participant` — A participant in the Beckn network
- `PaymentAction` — A payment action record
- `PaymentTerms` — Terms governing payment
- `PaymentTrigger` — The trigger condition for payment
- `Person` — A person entity
- `Policy` — A policy applied to a transaction or item
- `PriceSpecification` — A price breakdown specification
- `ProcessingNotice` — A notice issued during catalog or contract processing
- `Provider` — A provider of items and services
- `Quantity` — A quantity specification
- `RateAction` — Action object for rating requests
- `Rating` — A rating value
- `RatingForm` — A form for collecting ratings
- `RatingInput` — Input for a rating submission
- `RefundTerms` — Terms governing refunds
- `SelectAction` — Action object for item selection
- `SettlementSchedule` — A schedule for payment settlement
- `SettlementTerm` — A term within a settlement schedule
- `Skill` — A skill associated with a fulfillment agent
- `SpatialConstraint` — A spatial constraint using GeoJSON geometry
- `State` — A state descriptor for an entity
- `StatusAction` — Action object for status requests
- `SupportAction` — Action object for support requests
- `SupportInfo` — Support contact information
- `SupportRequest` — A support request
- `SupportTicket` — A support ticket
- `Time` — A time value
- `TimePeriod` — A time period with start and end
- `TrackAction` — Action object for tracking requests
- `Tracking` — A tracking record
- `TrackingRequest` — A tracking request
- `TransactionEndpoint` — An endpoint for a transaction participant
- `UpdateAction` — Action object for update requests

**Root JSON-LD artefacts:**
- `schema/context.jsonld` — Unified JSON-LD context for all core schemas; namespace `https://schema.nfh.global/core/v2.0/`; `@protected: true`
- `schema/vocab.jsonld` — RDF vocabulary for all core schemas

### Deprecated

The following terms are deprecated in v2.0 and replaced with new terms. Their IRIs are preserved in `schema/context.jsonld` as backward-compatible aliases.

| Deprecated term | Replacement | Notes |
|---|---|---|
| `Order` | `Contract` | IRI `beckn:Contract`; alias maintained |
| `OrderItem` | `ContractItem` | IRI `beckn:ContractItem`; alias maintained |
| `SupportInfo` | `Support` | IRI `beckn:Support`; alias maintained |
| `orderStatus` values | `contractStatus` values | Both enum sets map to the same IRIs |

---

*Older history (pre-v2.0) is documented in the [protocol-specifications-v2](https://github.com/beckn/protocol-specifications-v2) repository.*
