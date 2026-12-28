## 49.2.0 - 2026-12-28
### Added
* **`AttributionMedium.PreLogin`** and **`OfferMedium.PreLogin`** — new `"PRE_LOGIN"` enum value available when recording attribution events from pre-login surfaces.
* **`AttributionState.source`** — new optional free-text field naming where the attribution event came from (e.g. a specific email or pre-login page); included in attribution event files and returned when listing attributions.
* **`AttributionState.channel`** — new optional free-text field naming where the attribution event took place (e.g. your website or mobile app); included in attribution event files and returned when listing attributions.

## 49.1.0 - 2026-12-17
### Added
* **`OfferAttribution.deactivationDate`** — new optional field exposing the UTC date when the user's attribution on an offer expires (the latest still-valid activation event plus `invalidationInterval`); omitted when the offer is not activated, has no invalidation interval, or the user's events could not be loaded.

## 49.0.0 - 2026-12-17
### Breaking Changes
* **`TransactionIncludedResource`** — a new `Category` variant (discriminant `type: "category"`) has been added to the union; update any exhaustive `if`/`switch` type-narrowing over this union to handle the new case.
### Added
* **`TransactionCategoryAttributes`** and **`TransactionCategoryResource`** — new interfaces representing a category resource that can appear in the `included` array when `offer.category` is requested.
* **`TransactionOfferRelationships`** — new interface exposing the `category` relationship on an offer resource, present when `offer.category` is included and the offer has a category.
* **`TransactionOfferResource.relationships`** — new optional field linking an offer to its `TransactionOfferRelationships`.
* **`TransactionOfferAttributes`** — expanded with optional offer detail fields: `name`, `terms`, `startDate`, `expirationDate`, `isTargeted`, `maxRedemptions`, and min/max transaction and reward amounts.
### Changed
* **`GetEarnedRewardsRequest.include`** — now accepts `offer.category` as a supported value in addition to `merchant` and `offer`; including `offer.category` also implicitly includes the offers themselves and links each to its category under `relationships`.

## 48.1.0 - 2026-12-17
### Added
* **`GetOffersByUserRequest["filter[canRedeem]"]`** — new optional boolean filter on `RewardsClient.offers()` that returns offers the user can redeem (activated offers plus offers requiring no attribution), superseding `filter[hasInteracted]`.
* **`OfferActivationType`** — new enum with values `ACTIVATE`, `IMPRESSION`, and `CUSTOM` describing the attribution event that activates an offer.
* **`OfferAttribution`** — new interface exposing whether attribution is required, the `activationType`, and the `invalidationInterval` for an offer.
* **`OfferCommonFields.effectiveStartDate`**, **`.activatedDate`**, **`.boostedDate`**, **`.deactivationDate`**, and **`.attribution`** — new optional fields on every offer object surfacing per-user activation state and attribution configuration.
### Changed
* **`GetOffersByUserRequest["filter[hasInteracted]"]`** — deprecated in favour of `filter[canRedeem]`; the existing filter continues to work unchanged.

## 48.0.0 - 2026-12-17
### Breaking Changes
* **`NotificationType.UserTransferUpdate`** — the `"userTransferUpdate"` enum value has been removed; remove any references to this value in switch statements or comparisons.
* **`NotificationDataUnion.UserTransferUpdate`** — the `UserTransferUpdate` variant has been removed from the union; update any exhaustive type narrowing that handles this case.
* **`UserTransferUpdateData`**, **`UserTransferUpdateAttributes`**, **`UserTransferUpdateRelationships`**, and **`UserTransferUpdateStatus`** — these exported types have been deleted entirely; remove all imports and usages of these types.

## 47.1.0 - 2026-12-16
### Added
* **`FileType.PayableStatementFile`** — new `"payableStatementFile"` enum value representing the CSV sent with each payable, containing the transactions it pays plus open transactions through the end of the previous month.
* **`FileMetadataAttribute.fileName`** and **`FileMetadataAttribute.periodStart`** — documentation updated to reflect that `payableStatementFile` shares the same file-name and reporting-period behavior as `payoutReconciliationFile`.

## 47.0.0 - 2026-12-16
### Breaking Changes
* **`UserTransferUpdateAttributes.fromOrganizationId`** has been renamed to `originatingIssuerId`; update all references to use the new field name.
* **`UserTransferUpdateAttributes.toOrganizationId`** has been renamed to `destinationIssuerId`; update all references to use the new field name.

## 46.1.0 - 2026-12-15
### Added
* **`LocationAttributes.distance`** — new optional `number` field representing the distance in miles from the coordinates supplied via `filter[latitude]`/`filter[longitude]` to the location; only present in Get Locations By User responses when both filter parameters are provided.

## 46.0.2 - 2026-12-10
* SDK regeneration
* Unable to analyze changes with AI, incrementing PATCH version.

## 46.0.1 - 2026-10-16
* chore: clarify dayOfMonth behavior for months with fewer days
* Update the JSDoc comment on `Cadence.dayOfMonth` to document that when
* a day value of 29–31 is specified and the target month does not have
* that many days, delivery falls on the last day of that month instead.
* Key changes:
* Expanded inline documentation for `Cadence.dayOfMonth` to note the
* end-of-month fallback behavior for days 29–31
* 🌿 Generated with Fern

## 46.0.0 - 2026-10-16
### Breaking Changes
* **`EmailPlacementAttributes.createdAt`** — new required `string` field added; existing code that constructs this type without `createdAt` will fail to compile. Add `createdAt` (ISO 8601 timestamp) to all construction sites.
* **`PushNotificationPlacementAttributes.createdAt`** — same required `createdAt: string` field added; update all construction sites accordingly.
### Added
* **`WeekOfMonth`** — new enum (`"FIRST"` | `"LAST"`) representing which occurrence of a weekday in the month to deliver on.
* **`Cadence.weekOfMonth`** — new optional field accepting a `WeekOfMonth` value; enables monthly cadences scheduled on the first or last occurrence of a given `dayOfWeek`, and cannot be combined with `dayOfMonth`.

## 45.4.1 - 2026-10-15
* chore: update RewardsClient endpoint documentation for email/push placements
* Update the JSDoc comment on the RewardsClient placement endpoint to
* reflect that email and push-notification placements now return
* `standardOffer` resources as a preview of a send (up to `availableSlots`
* offers for email, up to one offer for push), replacing the previous note
* that stated these placement types respond with a `400`.
* Key changes:
* Revised inline documentation to describe `standardOffer` resource
* returns for email and push-notification placements
* Removed the outdated `400` error note for email/push placements
* 🌿 Generated with Fern

## 45.4.0 - 2026-10-15
### Added
* **`NotificationType.PayoutReconciliationFile`** — new enum value (`"payoutReconciliationFile"`) representing a payout reconciliation file notification.
* **`NotificationDataUnion.PayoutReconciliationFile`** — new variant added to the `NotificationDataUnion` discriminated union for handling payout reconciliation file notification payloads.
* **`PayoutReconciliationFileData`** — new interface describing the top-level payout reconciliation file notification data, including `id`, `attributes`, and `relationships`.
* **`PayoutReconciliationFileAttributes`** — new interface with `fileName`, `periodStart`, `periodEnd`, `downloadUrl`, and `expiresIn` fields for the reconciliation file payload.
* **`PayoutReconciliationFileRelationships`** — new interface linking the notification to its associated `file` relationship.

## 45.3.0 - 2026-10-14
### Added
* **`FileMetadataAttribute.periodStart`** and **`FileMetadataAttribute.periodEnd`** — new optional fields (RFC 3339, UTC) representing the inclusive start and end of the reporting period associated with an uploaded file; present only when a period was supplied at upload time.

## 45.2.0 - 2026-10-07
### Added
* **`PhoneNumber`** — new interface representing a user phone number in E.164 format with an optional `PhoneNumberType` classification (`MOBILE`, `HOME`, `WORK`, `OTHER`).
* **`PostalCode`** — new interface representing a user postal code with an optional `PostalCodeType` classification (`PHYSICAL`, `BILLING`, `OTHER`).
* **`UserRequestAttributes.phoneNumbers`** and **`UserRequestAttributes.postalCodes`** — new optional fields (up to 10 entries each) for supplying structured phone numbers and postal codes when creating a user.
* **`UpdateUserRequestAttributes.phoneNumbers`** and **`UpdateUserRequestAttributes.postalCodes`** — new optional fields for replacing a user's phone numbers and postal codes on update.

## 45.1.1 - 2026-10-06
* chore: update child organization name validation docs
* Update JSDoc comments and inline documentation to reflect the revised
* name validation rules for child organizations. The name field now
* requires at least two letters or numbers (previously one letter) and
* permits numbers in addition to letters and spaces.
* Key changes:
* Updated JSDoc on `ChildrenClient.create` to reflect new name rules
* Updated `name` field comment on `ChildOrganizationAttributes`
* Updated `name` field comment on `CreateChildAttributes`
* Updated `name` field comment on `UpdateChildAttributes`
* 🌿 Generated with Fern

## 45.1.0 - 2026-09-25
### Added
* **`RejectedReason.MaxRedemptionLimitReached`** — new enum value (`"MAX_REDEMPTION_LIMIT_REACHED"`) representing transactions rejected because the user has reached their maximum redemption limit.

## 45.0.0 - 2026-09-21
### Breaking Changes
* **`RewardNotificationAttributes`** — this interface has been removed from the SDK. Any code that references `RewardNotificationAttributes` directly will fail to compile; migrate by using `EarnedRewardNotificationAttributes` instead, which now declares all the same fields inline.
* **`EarnedRewardNotificationAttributes`** — no longer extends `RewardNotificationAttributes`; all previously inherited fields (`message`, `name`, `attributionUrl`, `transactionId`, `transactionAmountInCents`, etc.) are now declared directly on the interface with no behavioral change.
* **`EarnedRewardNotificationAttributes.userReward`** — changed from optional (`KardApi.UserReward | undefined`) to required (`KardApi.UserReward`); callers that construct this type without providing `userReward` will get a compile error.

## 44.1.0 - 2026-09-15
### Added
* **`displayName`** — new optional field on `CreateStandardAttributes`, `UpdateStandardAttributes`, and `PlacementAttributes` that sets a cardholder-facing title for a placement section; omit to let clients fall back to their own default label.

## 44.0.1 - 2026-09-10
* chore: improve JSDoc for `sort` field in GetLocationsByUserRequest
* Update the documentation comment for the `sort` parameter to clarify
* default sort behavior and how location ordering changes when
* latitude/longitude filters are provided.
* Key changes:
* Expanded `sort` field JSDoc to document the default sort order (newest first, descending `createdDate`)
* Clarified that when `filter[latitude]`/`filter[longitude]` are provided, results are ordered by ascending distance first, then newest first
* 🌿 Generated with Fern

## 44.0.0 - 2026-08-31
### Breaking Changes
* **`LocationAttributes.priceLevel`** — the type has changed from `number | null` to `string | null`; the value is now rendered as dollar signs (`"$"` through `"$$$$"`) instead of a numeric 1–4 scale. Update any code that performs numeric operations or comparisons on this field to handle the new string format.
### Changed
* **`LocationRating.value`** — the JSDoc description has been updated to clarify that the value is a restaurant star rating out of 5 (no type change).

## 43.0.0 - 2026-08-31
### Breaking Changes
* **`client.users.uploads`** — the `UploadsClient` sub-client and its accessor have been removed from `UsersClient`; migrate to the bulk historical transaction upload flow via the Create Bulk Transactions Upload URL endpoint.
* **`UploadsClient`** (`create`, `createPart`, `update`) — all three upload methods have been removed; replace calls with the equivalent bulk transactions API.
* **`UploadPartMultiStatus`** — the error class has been removed from the `KardApi.users` namespace; remove any `catch` blocks referencing this type.
* **Upload request/response types** — all `CreateUpload*`, `UpdateUpload*`, `HistoricalTransactionCompleteNoData`, and `StartHistoricalUploadNoData` types have been removed from the `KardApi.users` namespace; remove all imports and references to these symbols.

## 42.0.0 - 2026-08-27
### Breaking Changes
* **`FileType.ValidatedTransactionDailyReconciliationFile`** — this enum value (`"validatedTransactionDailyReconciliationFile"`) has been removed from `FileType`. Remove any references to `FileType.ValidatedTransactionDailyReconciliationFile` or the raw string `"validatedTransactionDailyReconciliationFile"` from your code.

## 41.0.0 - 2026-08-25
### Breaking Changes
* **`PlacementAttributes`** — the required `status` field has been removed. Any code that reads `attributes.status` on a standard placement response will now get `undefined`; remove references to this field.
* **`BatchActivationPlacementAttributes`** — the required `status` field has been removed. Update any code that reads or checks `status` on batch-activation placement responses.
* **`GroupPlacementAttributes`** — the required `status` field has been removed. Update any code that reads or checks `status` on group placement responses.
* **`CreateBatchActivationAttributes`**, **`CreateGroupAttributes`**, **`CreateStandardAttributes`**, **`UpdateBatchActivationAttributes`**, **`UpdateGroupAttributes`**, and **`UpdateStandardAttributes`** — the optional `status` field has been removed from all Create* and Update* request types. Remove any `status` property passed when constructing these objects.
### Changed
* **`PlacementStatus`**, **`EmailPlacementAttributes`**, and **`PushNotificationPlacementAttributes`** — documentation updated to clarify that `status` controls delivery scheduling only (pausing/resuming push or email deliveries) and has no effect on content serving.

## 40.0.0 - 2026-08-24
### Breaking Changes
* **`PlacementAttributes`**, **`EmailPlacementAttributes`**, **`PushNotificationPlacementAttributes`**, **`BatchActivationPlacementAttributes`**, and **`GroupPlacementAttributes`** — each now has a new required `status: KardApi.organizations.PlacementStatus` field. Any code that constructs or mocks these response types must now supply `status` (either `PlacementStatus.Active` or `PlacementStatus.Inactive`).
### Added
* **`PlacementStatus`** — new exported enum in the `KardApi.organizations` namespace with values `Active` (`"ACTIVE"`) and `Inactive` (`"INACTIVE"`), representing whether a placement serves content and fires scheduled deliveries.
* **`status`** optional field — added as `status?: KardApi.organizations.PlacementStatus` to all Create* and Update* placement attribute types (`CreateBatchActivationAttributes`, `CreateEmailAttributes`, `CreateGroupAttributes`, `CreatePushNotificationAttributes`, `CreateStandardAttributes`, and their Update* counterparts), defaulting to `ACTIVE` on create and preserving the current value when omitted on update.

## 39.0.0 - 2026-08-18
### Breaking Changes
* **`LocationAttributes`** — three new required fields (`cuisine`, `rating`, and `priceLevel`) have been added to the interface. Any code that constructs or mocks a `LocationAttributes` object directly must now supply `cuisine: KardApi.CuisineOption | null`, `rating: KardApi.users.LocationRating | null`, and `priceLevel: number | null`.
### Added
* **`CuisineOption`** — new exported enum in the `KardApi` namespace representing 130+ food and venue categories (e.g. `CuisineOption.Pizza`, `CuisineOption.Sushi`) returned on location responses.
* **`LocationRating`** — new exported interface in the `KardApi.users` namespace with a `value` (1–5 scale) and nullable `count` representing the number of ratings a location has received.

## 38.0.1 - 2026-08-07
* fix: improve JSDoc comments for GetLocationsByUserRequest filter fields
* Add inline documentation to the `filter[city]`, `filter[zipCode]`,
* `filter[state]`, `filter[longitude]`, `filter[latitude]`, and
* `filter[radius]` fields in `GetLocationsByUserRequest`, clarifying
* how each filter interacts with radius-based searches. Also trim
* outdated guidance from the `getLocationsByUser` method JSDoc that
* incorrectly stated longitude/latitude are prioritized over state,
* city, and zip code.
* Key changes:
* Added JSDoc comments to six filter fields in `GetLocationsByUserRequest` explaining their behavior and constraints
* Removed misleading prioritization note from `RewardsClient.getLocationsByUser` method documentation
* 🌿 Generated with Fern

## 38.0.0 - 2026-08-05
### Breaking Changes
* **`ExternalOrganizationAttributes.cardNetworks`** — type changed from `KardApi.CardNetwork[]` to `KardApi.OrganizationCardNetwork[]`; update any code that assigns or narrows on `CardNetwork` values for this field to use `OrganizationCardNetwork` instead.
### Added
* **`OrganizationCardNetwork`** — new exported enum and type in the `internalOrganizations` namespace representing card networks supported by an organization, using `AMERICAN_EXPRESS` (with underscore) rather than the `AMERICANEXPRESS` spelling used by `CardNetwork`.

## 37.0.0 - 2026-08-05
### Breaking Changes
* **`KardApi.users.ButtonStyle`**, **`KardApi.users.CtaAction`**, **`KardApi.users.CtaComponent`**, **`KardApi.users.LogoFlare`**, **`KardApi.users.LogoFlareBadge`**, **`KardApi.users.LogoFlareBadgePosition`**, and **`KardApi.users.LogoFlareBorderColor`** — removed from the `users` namespace; migrate to the top-level equivalents (e.g. `KardApi.ButtonStyle`, `KardApi.CtaAction`, etc.).
* **`KardApi.users.OfferComponents`**, **`KardApi.users.ProgressBar`**, **`KardApi.users.ProgressBarLabels`**, **`KardApi.users.ProgressBarSegment`**, **`KardApi.users.ProgressBarSegments`**, and all related `ProgressBar*` types — removed from the `users` namespace; migrate to the top-level equivalents (e.g. `KardApi.OfferComponents`, `KardApi.ProgressBar`, etc.).
### Added
* **`RewardedTransactionAttributes.components`** — new optional `OfferComponents` field carrying UI component data (e.g. a progress bar) built from the offer state persisted on the matched transaction.

## 36.0.0 - 2026-08-04
### Breaking Changes
* **`NotificationDataUnion.ValidTransaction`**, **`NotificationDataUnion.FailedTransaction`**, and **`NotificationDataUnion.Clawback`** — these three variants have been removed from the `NotificationDataUnion` discriminated union; callers narrowing on `type: "validTransaction"`, `type: "failedTransaction"`, or `type: "clawback"` must migrate to the remaining supported notification types.
* **`ValidTransactionData`**, **`ValidTransactionAttributes`**, and **`ValidTransactionCommissionEarned`** — these exported interfaces have been deleted; callers referencing them will no longer compile and must remove or replace usages.
* **`FailedTransactionData`**, **`FailedTransactionAttributes`**, and **`FailedTransactionRelationships`** — these exported interfaces have been deleted; callers referencing them will no longer compile and must remove or replace usages.
* **`ClawbackData`** and **`TransactionRelationships`** — these exported interfaces have been deleted; callers referencing them will no longer compile and must remove or replace usages.

## 35.0.0 - 2026-08-04
### Breaking Changes
* **`Transactions.MatchedTransaction`** — the `matchedTransaction` variant has been removed from the `Transactions` discriminated union; callers using `type: "matchedTransaction"` must migrate to either `"transaction"` or `"coreTransaction"`.
* **`MatchedTransactionsAttributes`** and **`MatchedTransactionsRequest`** — these exported interfaces have been deleted; callers referencing them will no longer compile and must remove or replace usages.
* **`PaymentType`** — this exported enum constant and type has been deleted; callers referencing `PaymentType` values must remove or replace usages.
* **`ReceiptMediumType`** — this exported enum constant and type has been deleted; callers referencing `ReceiptMediumType` values must remove or replace usages.

## 34.0.0 - 2026-08-03
### Breaking Changes
* **`NotificationType.ValidTransaction`**, **`NotificationType.FailedTransaction`**, and **`NotificationType.Clawback`** — these three enum variants have been removed from `NotificationType`; callers referencing them will no longer compile. Replace usages with the remaining supported notification types (e.g. `NotificationType.EarnedRewardApproved`, `NotificationType.AuditUpdate`).
* **`TransactionsRequestBody.data`** — the `matchedTransaction` transaction type variant has been removed from the discriminated union; callers submitting pre-matched transactions using `type: "matchedTransaction"` must migrate to either `"transaction"` or `"coreTransaction"` depending on their use case.

## 33.1.0 - 2026-08-03
### Added
* **`NotificationMedium.Email`** — new `"EMAIL"` variant added to the `NotificationMedium` enum, allowing notification attribution events to be associated with email delivery channels.

## 33.0.0 - 2026-07-29
### Breaking Changes
* **`EarnedRewardRejectedAttributes.reason`** — type narrowed from `string` to `RejectedReason`; callers that assign or compare this field against arbitrary string values will no longer compile. Update usages to reference the new `RejectedReason` constants (e.g. `RejectedReason.AggregatorCardOverlap`).
### Added
* **`RejectedReason`** — new exported enum-style constant and type representing the supported rejection codes for transactions that did not result in a reward: `AggregatorCardOverlap` (`"AGGREGATOR_CARD_OVERLAP"`), `SettlementRejected` (`"SETTLEMENT_REJECTED"`), `UserNotEnrolled` (`"USER_NOT_ENROLLED"`), and `UserNotInAudienceSegment` (`"USER_NOT_IN_AUDIENCE_SEGMENT"`).

## 32.1.0 - 2026-07-28
### Added
* **`EarnedRewardsRange`** — new exported enum-style constant and type representing the supported time windows for earned rewards queries: `Last12Months` (`"12M"`), `Last6Months` (`"6M"`), `Last3Months` (`"3M"`), and `YearToDate` (`"YTD"`).
* **`GetEarnedRewardsRequest["filter[range]"]`** — new optional field accepting an `EarnedRewardsRange` value to narrow the transaction window returned by the get-earned-rewards endpoint; defaults to the last 12 months when omitted.
### Changed
* **`GetEarnedRewardsMeta.lifetimeRewardsInCents`** — the lifetime rewards total is now scoped to the window selected by `filter[range]`, ensuring the meta aggregate always matches the rows returned in the response.

## 32.0.0 - 2026-07-15
### Breaking Changes
* **`ContentStrategyAttributes.filters`** — new required field of type `ContentStrategyFilters` added; existing object literals that omit `filters` will no longer compile. Add `filters: {}` (or a populated `ContentStrategyFilters` object) to all construction sites.
* **`CreateContentStrategyAttributes.filters`** — same required addition as above; update all `createContentStrategy` call sites to include a `filters` property.
* **`UpdateContentStrategyAttributes.filters`** — same required addition as above; update all `updateContentStrategy` call sites to include a `filters` property.
### Added
* **`ContentStrategyFilters`** — new interface representing offer-selection filters for a content strategy, with optional `categories`, `categoryExclusions`, `merchantExclusions`, and `offerFeatures` fields.
* **`OfferFeatures`** — new exported enum-style constant and type for offer features, currently exposing `Interactive` (`"INTERACTIVE"`).

## 31.3.0 - 2026-07-15
### Added
* **`EarnedRewardNotificationAttributes`** — new interface extending `RewardNotificationAttributes` with optional `categoryName`, `userReward`, `assets`, and `purchaseChannel` fields, providing richer context on earned reward notifications.
* **`UserReward`** — new interface representing the commission type (`CommissionType`) and numeric value of a user's reward, used by `EarnedRewardNotificationAttributes`.
### Changed
* **`EarnedRewardApprovedData.attributes`** — type updated from `RewardNotificationAttributes` to `EarnedRewardNotificationAttributes`, exposing the new optional enrichment fields on approved reward notifications.
* **`EarnedRewardSettledAttributes`** — now extends `EarnedRewardNotificationAttributes` instead of `RewardNotificationAttributes`, inheriting the additional optional fields.

## 31.2.0 - 2026-07-15
### Added
* **`NotificationType.EarnedRewardRejected`** — new `"earnedRewardRejected"` enum value added to `NotificationType`, enabling consumers to handle notifications when a transaction does not result in a reward.
* **`EarnedRewardRejectedAttributes`** — new interface describing the payload of a rejected reward notification, including `reason`, `message`, `transactionId`, `transactionAmountInCents`, and optional `transactionTimestamp`.
* **`EarnedRewardRejectedData`** — new interface representing the full data object for an `earnedRewardRejected` notification, referencing `EarnedRewardRejectedAttributes` and `RejectedTransactionRelationships`.
* **`RejectedTransactionRelationships`** — new interface capturing the `user` and `transaction` relationship links associated with a rejected reward notification.
* **`NotificationDataUnion.EarnedRewardRejected`** — new discriminated union variant (discriminant `type: "earnedRewardRejected"`) added to `NotificationDataUnion` for exhaustive notification handling.

## 31.1.0 - 2026-07-10
### Added
* **`ContentStrategySort.OffersNearYou`** — new `"OFFERS_NEAR_YOU"` enum value added to `ContentStrategySort`, enabling content strategies to sort and surface geographically nearby offers.

## 31.0.0 - 2026-07-02
### Breaking Changes
* **`ProgressBarSegments`** — a new required field `progress: ProgressBarSegmentProgress[]` has been added. Any code that constructs a `ProgressBarSegments` object directly must now supply this field; add `progress: []` (or the appropriate per-segment fill data) to restore compilation.
### Added
* **`ProgressBarSegmentProgress`** — new interface representing the fill state of a single progress-bar segment node, with `completed` and `total` number fields. Used by the new `progress` array on `ProgressBarSegments` to expose per-node progress (e.g., punch-card qualifying-purchase counts).

## 30.2.1 - 2026-07-02
* chore: clarify filter[search] field documentation in GetOffersByUserRequest
* Update the JSDoc comment for the `filter[search]` field in
* `GetOffersByUserRequest` to more precisely describe its behavior.
* The previous description only mentioned merchant name filtering; the
* updated comment clarifies it performs a case-insensitive substring
* search across both offer name and category name.
* Key changes:
* Updated `filter[search]` JSDoc from "Case-insensitive search string to filter offers by merchant name" to "Case-insensitive substring search. Returns offers whose offer name or category name contains the search string."
* 🌿 Generated with Fern

## 30.2.0 - 2026-06-29
### Added
* **`OfferMedium.Push`** — new `"PUSH"` enum value added to `OfferMedium`, representing push notification as an offer delivery channel.

## 30.1.0 - 2026-06-23
### Added
* **`BatchesMeta`** — new type providing metadata about placements in batch responses, including an optional `placementName` field.
* **`placementName`** field added to `BatchesMeta` and `OffersMeta` to expose the display name of a placement resolved server-side.

## 30.0.0 - 2026-06-23
### Breaking Changes
* **`RewardsClient.placementOffers()`** — method removed; migrate to `RewardsClient.placementContent()`, which resolves the placement type server-side and returns the same offer payload for standard placements.
* **`RewardsClient.placementBatches()`** — method removed; migrate to `RewardsClient.placementContent()`, which returns the same batch payload for batch-activation and group placements.
* **`GetOffersByPlacementRequest`** — interface removed; use `GetPlacementContentRequest` with the unified `placementContent()` method instead.
* **`GetBatchesByPlacementRequest`** — interface removed; use `GetPlacementContentRequest` with the unified `placementContent()` method instead.
* **`PlacementContentData`** — type alias removed; discriminate on the `type` field of each resource within the `PlacementContentResponse` union directly.
* **`PlacementContentResponse`** — changed from a structured interface (`{ data, links, included, meta }`) to a union type `OffersResponseObject | BatchesResponseObject`; narrow by the resource `type` field to determine which variant was returned.

## 29.2.0 - 2026-06-22
### Added
* **`RewardsClient.placementContent()`** — new method that retrieves content for any placement type via a single unified endpoint (`GET /v2/issuers/{organizationId}/users/{userId}/placements/{placementId}/content`); the server resolves the placement type so callers no longer need to choose between the offers or batches endpoints.
* **`GetPlacementContentRequest`** — new request interface with optional `include` and `supportedComponents` parameters for filtering the placement content response.
* **`PlacementContentResponse`** — new interface representing the unified JSON:API document returned by the placement content endpoint, containing `data`, optional `links`, `included`, and `meta` fields.
* **`PlacementContentData`** — new type alias (`OfferDataUnion | PlacementBatchData`) used to discriminate between `standardOffer` and `placementBatch` resources in the response.

## 29.1.0 - 2026-06-17
### Added
* **`TransactionsAttributes.accountId`** — new optional `string` field that exposes an account identifier associated with a transaction.

## 29.0.0 - 2026-06-11
### Added
* **`CreateGroupAttributes`** and **`CreateGroupPlacementData`** — new interfaces for creating a group placement, specifying a name and an array of `CreateBatchActivationSlot` entries.
* **`UpdateGroupAttributes`** and **`UpdateGroupPlacementData`** — new interfaces for replacing a group placement's name and slot list via PUT.
* **`GroupPlacementAttributes`**, **`GroupPlacementData`**, and **`SlottedPlacementRelationships`** — new interfaces representing a group placement resource and its `slots` to-many relationship.
* **`CreateEmailAttributes`**, **`CreateEmailPlacementData`**, **`UpdateEmailAttributes`**, **`UpdateEmailPlacementData`**, and **`EmailPlacementAttributes`** — new interfaces for creating, updating, and reading email placements with name, available slots, and delivery cadence.
* **`PlacementData`**, **`CreateStandardPlacementData`**, and **`UpdateStandardPlacementData`** — new wrapper data interfaces for standard placement resources, mirroring the pattern used by batch-activation and group placements.
### Changed
* **`PlacementBatchAttributes.isActive`** — JSDoc clarified to note that slots belonging to a group placement always report `true` (group placements have no activation cycle).
* **`PlacementBatchAttributes.components`** — JSDoc clarified to note this field is omitted for group placement slots.
* **`PlacementBatchData`** — description updated to cover both batch-activation and group placements.

## 28.2.0 - 2026-06-10
### Added
* **`NotificationType.PushNotificationPlacementFile`** and **`NotificationType.EmailNotificationPlacementFile`** — two new enum values representing placement file notification types.
* **`PushNotificationPlacementFileAttributes`**, **`PushNotificationPlacementFileData`**, **`PushNotificationPlacementFileRelationships`** — new interfaces describing push notification placement file payloads, including placement name, available slots, cadence, and a presigned download URL.
* **`EmailNotificationPlacementFileAttributes`**, **`EmailNotificationPlacementFileData`**, **`EmailNotificationPlacementFileRelationships`** — new interfaces describing email notification placement file payloads, including placement name, organization ID, available slots, cadence, and a presigned download URL.
* **`NotificationDataUnion`** — extended with `PushNotificationPlacementFile` and `EmailNotificationPlacementFile` discriminated union variants.

## 28.1.0 - 2026-06-10
### Added
* **`UpdateUserRequestAttributes.historicalTransactionsSent`** — new optional `boolean` field that confirms historical transactions have been sent for a user; note this is a one-way flag and cannot be unset once `true`.

## 28.0.0 - 2026-06-01
### Breaking Changes
* **`PlacementBatchAttributes.shortDescription`** — required field removed from the interface; existing object literals that set this field will now have an excess-property error, and any code reading it will lose the value. Retrieve activation copy from `components` instead.
* **`PlacementBatchAttributes.longDescription`** — required field removed from the interface; same migration applies — read this copy from `components` going forward.

## 27.0.0 - 2026-06-01
### Breaking Changes
* **`PlacementBatchAttributes.shortDescription`** — new required `string` field added to the interface; existing object literals that construct `PlacementBatchAttributes` without this field will fail to compile. Add `shortDescription` to all construction sites.
* **`PlacementBatchAttributes.longDescription`** — new required `string` field added to the interface; existing object literals that construct `PlacementBatchAttributes` without this field will fail to compile. Add `longDescription` to all construction sites.

## 26.0.0 - 2026-06-01
### Breaking Changes
* **`BatchSlotData`** interface has been removed; migrate by using `PlacementBatchData` (the new JSON:API-style resource envelope with `id` and `type` fields) and `PlacementBatchAttributes` (the slot payload, now nested under `attributes`).
* **`BatchesResponseObject.data`** type changed from `BatchSlotData[]` to `PlacementBatchData[]`; update any code that reads or types this array.
* **`BatchSlotData.slotId`** and **`BatchSlotData.alias`** are removed; use `PlacementBatchData.id` for the stable slot identifier and `PlacementBatchAttributes.name` for the display name.
### Added
* **`PlacementBatchData`** — new JSON:API-style resource type wrapping slot data with `id`, `type`, and `attributes` fields.
* **`PlacementBatchAttributes`** — new type carrying per-slot attributes including the new `name` field, `isActive`, and offer/freshness data.

## 25.0.0 - 2026-06-01
* feat!: restructure batch-activation placement slots as JSON:API relationships
* Refactor the batch-activation placement model to follow JSON:API conventions.
* Slots are no longer embedded directly in `BatchActivationPlacementAttributes`;
* they are now exposed via a `relationships.slots` to-many relationship on
* `BatchActivationPlacementData`, with full slot detail available in the
* `included` array when `?include=slots` (or a deeper path) is requested.
* The `BatchActivationSlot` type is removed and replaced by a richer set of
* JSON:API resource types (`BatchActivationSlotInclusion`, `BatchActivationSlotAttributes`,
* `BatchActivationSlotRelationships`). The `included` field on `PlacementResource`
* and `PlacementListResponse` now carries the new discriminated-union type
* `IncludedResource` instead of `ContentStrategyResponse[]`. Slot creation and
* update inputs replace `contentStrategyId` with `placementId`.
* Key changes:
* **BREAKING** `BatchActivationPlacementAttributes.slots` field removed; slot data now lives in `relationships.slots` on `BatchActivationPlacementData`
* **BREAKING** `BatchActivationSlot` interface deleted; replaced by `BatchActivationSlotInclusion`, `BatchActivationSlotAttributes`, and `BatchActivationSlotRelationships`
* **BREAKING** `PlacementResource.included` and `PlacementListResponse.included` type changed from `ContentStrategyResponse[]` to `IncludedResource[]`
* **BREAKING** `CreateBatchActivationSlot.contentStrategyId` and `UpdateBatchActivationSlot.contentStrategyId` renamed to `placementId`
* Added new JSON:API relationship types: `BatchActivationPlacementRelationships`, `PlacementRelationships`, `ToOneRelationship`, `ToManyRelationship`, `ResourceIdentifier`, `ContentStrategyInclusion`, `IncludedResource`
* 🌿 Generated with Fern

## 24.1.0 - 2026-05-28
### Added
* **`BatchSlotData.components`** — new optional field exposing slot-level UI components; carries a `cta` when the slot has no active activation, or a `logoFlare` decoration when it does (mutually exclusive).
* **`BatchSlotData.assets`** — new optional field exposing slot-level visual assets, currently a single `IMG_VIEW` SVG showing the slot's initials themed via the `--icon-fill` CSS custom property.

## 24.0.0 - 2026-05-28
### Breaking Changes
* **`GetEarnedRewardsRequest`** — the `"filter[includeUnpaid]"` parameter has been removed and replaced with `"filter[paidInFullOnly]"`. The default behavior is also inverted: all matched transactions are now returned regardless of payment status by default; pass `filter[paidInFullOnly]=true` to restrict results to transactions paid in full. Migrate by replacing any use of `"filter[includeUnpaid]": true` with `"filter[paidInFullOnly]": false` (or simply omit the parameter), and replace `"filter[includeUnpaid]": false` with `"filter[paidInFullOnly]": true`.
* **`GetEarnedRewardsMeta.lifetimeRewardsInCents`** — now includes all matched transactions by default regardless of payment status; previously only `PAID_IN_FULL` transactions were counted by default. Pass `filter[paidInFullOnly]=true` to restore the previous behavior.

## 23.1.0 - 2026-05-28
### Added
* **`GetEarnedRewardsRequest`** — new optional `"filter[includeUnpaid]"` boolean parameter; when `true`, the `getEarnedRewards` endpoint returns all matched transactions regardless of payment status to the issuer, and unpaid transactions are included in `lifetimeRewardsInCents`. Defaults to `false` (only `PAID_IN_FULL` transactions returned).

## 23.0.1 - 2026-05-28
* chore: update child organization name validation docs
* Update JSDoc comments and inline documentation to reflect the relaxed
* name validation rules for child organizations. The name field no longer
* requires uppercase-only with no spaces; it now accepts any string
* containing at least one letter, with letters and spaces allowed.
* Key changes:
* Update `ChildOrganizationAttributes.name` JSDoc from "uppercase, no spaces" to "at least one letter; letters and spaces only"
* Update `CreateChildAttributes.name` JSDoc and example from `"ACMECHILDBANK"` to `"Acme Child Bank"`
* Update `UpdateChildAttributes.name` JSDoc and example from `"NEWCHILDNAME"` to `"New Child Name"`
* Update `ChildrenClient.create()` method JSDoc to reflect new name validation rules
* 🌿 Generated with Fern

## 23.0.0 - 2026-05-27
### Breaking Changes
* **`EarnedRewardRelationships`** — a new required `offer` field (`RelationshipSingle`) has been added to the interface; any code that constructs or assigns `EarnedRewardRelationships` objects without providing `offer` will fail to compile. Add `offer: { data: { type: "offer", id: "<offerId>" } }` to all construction sites.

## 22.4.1 - 2026-05-27
* chore: update JSDoc links in UploadsClient to versioned API paths
* Update deprecated endpoint documentation in UploadsClient to use
* versioned API URL paths, ensuring links point to the correct 2024-10-01
* versioned documentation for the Create Upload and Add Upload Part
* endpoints.
* Key changes:
* Update "Add Upload Part" link from `/api/uploads/create-upload-part` to `/2024-10-01/api/transactions/uploads/create-part`
* Update "Create Upload" link from `/api/uploads/create-upload` to `/2024-10-01/api/transactions/uploads/create`
* 🌿 Generated with Fern

## 22.4.0 - 2026-05-26
### Added
* **`AttributionsClient.activatePlacementSlot()`** — new method that records a slot-level ACTIVATE event for a batch-activation placement and fans out per-offer `offerAttribution` ACTIVATE events for every offer resolved by the slot's content strategy; returns the slot-level event id and resolved `offerIds` to avoid an extra round-trip.
* **`ActivatePlacementSlotResponse`**, **`ActivatePlacementSlotResponseData`**, and **`ActivatePlacementSlotResponseAttributes`** — new response interfaces describing the ack payload returned by `activatePlacementSlot`.
* **`PlacementSlotAttributionRequest`**, **`PlacementSlotAttributionAttributes`**, and **`PlacementSlotMedium`** — new interfaces and enum for constructing slot-level attribution events.
* **`CreateAttributionRequestUnion.PlacementSlotAttribution`** — new `"placementSlotAttribution"` discriminated-union variant added to `CreateAttributionRequestUnion`.
* **`AttributionState.placementId`** and **`AttributionState.slotId`** — new optional fields for carrying placement and slot context on attribution state objects.

## 22.3.0 - 2026-05-26
### Added
* **`RewardsClient.placementBatches()`** — new method that retrieves ordered slot data for a batch-activation placement, including per-slot offer sets and freshness fields (`isActive`, `lastActivatedAt`, `expiresAt`).
* **`GetBatchesByPlacementRequest`** — new request interface with an optional `supportedComponents` field to filter UI component types included in the response.
* **`BatchesResponseObject`** — new response interface representing the ordered list of `BatchSlotData` entries returned by `placementBatches`.
* **`BatchSlotData`** — new interface describing a single slot in a batch-activation placement, including `slotId`, `alias`, `isActive`, `lastActivatedAt`, `expiresAt`, and `offers`.

## 22.2.0 - 2026-05-26
### Added
* **`BatchActivationPlacementAttributes`**, **`BatchActivationPlacementData`**, and **`BatchActivationSlot`** — new interfaces representing a batch-activation placement and its slots as returned by the API.
* **`CreateBatchActivationAttributes`**, **`CreateBatchActivationPlacementData`**, and **`CreateBatchActivationSlot`** — new interfaces for constructing a batch-activation placement creation request.
* **`UpdateBatchActivationAttributes`**, **`UpdateBatchActivationPlacementData`**, and **`UpdateBatchActivationSlot`** — new interfaces for constructing a batch-activation placement update request.
* **`CreatePlacementDataUnion.PlacementBatchActivation`**, **`UpdatePlacementDataUnion.PlacementBatchActivation`**, and **`PlacementFormatUnion.PlacementBatchActivation`** — new `placementBatchActivation` discriminated-union variants added to all placement union types.
* **`PlacementTypeFilter.PlacementBatchActivation`** — new `"placementBatchActivation"` value added to the `PlacementTypeFilter` enum for filtering placements by the new type.

## 22.1.0 - 2026-05-22
### Added
* **`ProgressBarSegment.separator`** — new optional field accepting a `ProgressBarSegmentSeparator` value to control the separator style rendered between segment nodes.
* **`ProgressBarSegment.labels`** — new optional field accepting a `ProgressBarSegmentLabel[]` array to supply per-node title and description text.
* **`ProgressBarSegment.selection`** — new optional field accepting a `ProgressBarSegmentSelection` value (`Current` or `CurrentAndBelow`) to control which nodes are highlighted based on `currentProgress`.
* **`ProgressBarSegmentLabel`** — new exported interface with `title` and `description` string fields for labeling individual segment nodes.
* **`ProgressBarSegmentSeparator`** and **`ProgressBarSegmentSelection`** — new exported enums for the separator style and node-selection strategy options.

## 22.0.0 - 2026-05-21
### Breaking Changes
* **`ContentStrategyFilter`** — the exported enum and type have been removed; replace all references with the new **`ContentStrategySort`** enum (same values: `NewlyLive`, `ExpiringSoon`, `HighestCashback`, `Personalized`).
* **`ContentStrategyAttributes.filter`** — the optional `filter` field has been renamed to `sort` (typed as `ContentStrategySort`); update all property reads and object literals accordingly.
* **`CreateContentStrategyAttributes.filter`** — renamed to `sort`; update all object literals that set this field when creating a content strategy.
* **`UpdateContentStrategyAttributes.filter`** — renamed to `sort`; update all object literals that set this field when updating a content strategy.

## 21.0.0 - 2026-05-20
### Breaking Changes
* **`ContentStrategyAttributes.createdAt` and `ContentStrategyAttributes.lastModified`** — both required fields have been removed; delete any references to these properties in code that reads or constructs `ContentStrategyAttributes` objects.
* **`MainPagePlacementAttributes.createdAt` and `MainPagePlacementAttributes.lastModified`** — both required fields have been removed; delete any references to these properties in code that reads or constructs `MainPagePlacementAttributes` objects.
* **`PushNotificationPlacementAttributes.createdAt` and `PushNotificationPlacementAttributes.lastModified`** — both required fields have been removed; delete any references to these properties in code that reads or constructs `PushNotificationPlacementAttributes` objects.

## 20.0.0 - 2026-05-20
### Breaking Changes
* **`PlacementsClient.get`** — return type changed from `PlacementFormatUnion` to `PlacementResource` (a document envelope with a `data` field); update all callers to access `.data` for the placement and optionally `.included` for related resources.
### Added
* **`GetPlacementRequest`** — new optional request parameter on `PlacementsClient.get` supporting an `include` query field (e.g. `include: "contentStrategy"`) to sideload related content strategies in the response.
* **`PlacementResource`** — new response type returned by `PlacementsClient.get`, wrapping `data: PlacementFormatUnion` with an optional `included: ContentStrategyResponse[]` array.
* **`ListPlacementsRequest.include`** — new optional field on the placements list request to embed related content strategies in the `included` array of `PlacementListResponse`.
* **`PlacementListResponse.included`** — new optional `ContentStrategyResponse[]` field populated when `include=contentStrategy` is supplied and placements are linked to a content strategy.

## 19.0.0 - 2026-05-20
### Breaking Changes
* **`ContentStrategyAttributes.filters`** — the required `filters: ContentStrategyFilter[]` array field has been removed and replaced with `filter?: ContentStrategyFilter | undefined`; update all object literals and property accesses from `filters` (array) to `filter` (single optional value).
* **`CreateContentStrategyAttributes.filters`** — same breaking rename as above; replace `filters: [...]` with `filter: ContentStrategyFilter.XYZ` (or omit the field entirely if no filter is needed).
* **`UpdateContentStrategyAttributes.filters`** — same breaking rename as above; replace `filters: [...]` with `filter: ContentStrategyFilter.XYZ` (or omit the field entirely if no filter is needed).

## 18.2.0 - 2026-05-19
### Added
* **`contentStrategyId`** — new optional field on `CreateMainPageAttributes`, `CreatePushNotificationAttributes`, `UpdateMainPageAttributes`, and `UpdatePushNotificationAttributes` to link a placement to a content strategy at creation or update time.
* **`contentStrategyId`** — new optional field on `MainPagePlacementAttributes` and `PushNotificationPlacementAttributes` response types, surfacing the ID of any content strategy linked to the placement.
* **`ListPlacementsRequest["filter[contentStrategyId]"]`** — new optional query parameter on the placements list endpoint to filter results by a linked content strategy ID.

## 18.1.0 - 2026-05-19
### Added
* **`ContentStrategiesClient`** — new sub-client accessible via `client.organizations.contentStrategies` with `create`, `list`, `get`, `update`, and `delete` operations for organization content strategies.
* **`ContentStrategyFilter`** — new const enum with values for configuring offer selection (`NewlyLive`, `ExpiringSoon`, `HighestCashback`, `Personalized`) used when creating or updating a content strategy.
* **`ContentStrategyResponse`** and **`ContentStrategyListResponse`** — new response types returned by content strategy endpoints, including full attributes and cursor-based pagination support.
* **`CreateContentStrategyRequestBody`**, **`UpdateContentStrategyRequestBody`**, and related request interfaces — new request body and data wrapper types for creating and updating content strategies, covering fields such as `name`, `filters`, `categories`, `categoryExclusions`, and `merchantExclusions`.
* **`ListContentStrategiesRequest`** — new paginated list request type supporting `filter[name]`, `page[after]`, and `page[size]` query parameters.

## 18.0.0 - 2026-05-14
### Breaking Changes
* **`LocationAttributes.partnerIds`** — field changed from optional (`LocationPartnerId[] | undefined`) to required (`LocationPartnerId[]`); existing code that constructs `LocationAttributes` without `partnerIds` will no longer compile — add `partnerIds: []` (or the appropriate array) to all `LocationAttributes` object literals.

## 17.0.0 - 2026-05-14
### Breaking Changes
* **`EarnedRewardAttributes`** — interface has been removed; update any references to use `RewardNotificationAttributes` directly.
* **`EarnedRewardApprovedData.attributes`** — type changed from `EarnedRewardAttributes` to `RewardNotificationAttributes`; remove any code that relied on the old subtype.
* **`RewardNotificationAttributes`** — two new required fields added: `transactionId: string` and `transactionAmountInCents: number`; existing object literals that construct this type must be updated to include both fields.
* **`EarnedRewardSettledAttributes`** — `transactionTimestamp` field removed from this interface (it is now inherited from `RewardNotificationAttributes`); no action needed unless code referenced it specifically on this subtype.
### Added
* **`RewardNotificationAttributes.transactionTimestamp`** — optional transaction timestamp (ISO format) is now part of the base `RewardNotificationAttributes` interface, available on all notification attribute types.
* **`RewardNotificationAttributes.transactionId`** — new required field surfacing the originating transaction ID on all reward notification attribute types.
* **`RewardNotificationAttributes.transactionAmountInCents`** — new required field surfacing the originating transaction amount (in cents) on all reward notification attribute types.

## 16.2.0 - 2026-05-12
### Added
* **`LocationPartnerId`** — new interface representing a third-party partner ID (e.g. a Google place ID) associated with a reward location.
* **`LocationPartnerIdType`** — new const enum with a `Google` value, used as the `type` discriminant on `LocationPartnerId`.
* **`LocationAttributes.partnerIds`** — new optional field (`LocationPartnerId[] | undefined`) that surfaces third-party partner IDs for LOCAL reward locations.

## 16.1.3 - 2026-05-07
* chore: correct required scope in createBulkTransactionsUploadUrl JSDoc
* Update the `<b>Required scopes:</b>` annotation in the
* `TransactionsClient` JSDoc from `transaction:write` to `files:write`,
* reflecting the actual OAuth scope required by the endpoint.
* Key changes:
* Fix required scope annotation from `transaction:write` to `files:write` in `createBulkTransactionsUploadUrl` JSDoc
* 🌿 Generated with Fern

## 16.1.2 - 2026-04-30
* chore: deprecate uploads endpoints and update bulk upload docs
* Mark the three `UploadsClient` endpoints (create upload, add upload
* part, update upload) as `@deprecated` in favour of the bulk transactions
* upload URL flow. Also expand the `createBulkTransactionsUploadUrl` JSDoc
* to document `historicalTransactionsFile` support and add a second usage
* example. The `FileUploadType` enum description is tightened for clarity.
* Key changes:
* Add `@deprecated` JSDoc tags to `UploadsClient.createUpload`, `createUploadPart`, and `updateUpload`, pointing consumers to `createBulkTransactionsUploadUrl`
* Expand `createBulkTransactionsUploadUrl` JSDoc to document `historicalTransactionsFile` support and add a second `@example` block
* Tighten `FileUploadType` enum description for `historicalTransactionsFile`
* 🌿 Generated with Fern

## 16.1.1 - 2026-04-28
* chore: update asset URL examples in rewards type JSDoc comments
* Refresh the inline code example URLs in LocationsResponseObject and
* OffersResponseObject TSDoc blocks to use the current attribution URL
* format with proper JWT tokens. The old placeholder asset URLs have been
* replaced with realistic attribution-service URLs, and example field
* ordering has been normalised (url → alt → type).
* Key changes:
* Replace placeholder asset URLs in LocationsResponseObject TSDoc examples with attribution-service URLs
* Replace placeholder asset URLs in OffersResponseObject TSDoc examples with attribution-service URLs
* Reorder asset object properties in examples (url, alt, type)
* 🌿 Generated with Fern

## 16.1.0 - 2026-04-23
### Added
* **`EarnedRewardAttributes["transactionTimestamp"]`** — new optional ISO 8601 string field exposing the originating transaction timestamp on earned reward notification payloads.
* **`EarnedRewardSettledAttributes["transactionTimestamp"]`** — new optional ISO 8601 string field exposing the originating transaction timestamp on earned reward settled notification payloads.

## 16.0.0 - 2026-04-17
### Breaking Changes
* **`CommissionEarnedDetails["issuer"]`** — the `issuer` property has been removed; only `user` remains. Remove any access to `.commissionEarned.issuer` in your code.
* **`RewardedTransactionAttributes["status"]`** — type narrowed from `KardApi.RewardedTransactionStatus` enum to the string literal `"SETTLED"`. Update any comparisons that reference `RewardedTransactionStatus` enum values on rewarded transactions.
* **`RewardedTransactionAttributes["cardBIN"]` and `["cardLastFour"]`** — both optional fields have been removed from `RewardedTransactionAttributes`. Remove any references to these properties.
* **`RewardedTransactionUnion`** — now a discriminated union of `RewardedTransaction | ApprovedTransaction`; callers using exhaustive type narrowing must handle the new `"approvedTransaction"` variant or a compile error will occur.
### Added
* **`ApprovedTransaction`** — new interface representing a pre-settlement approved transaction with `id`, `attributes`, and `relationships`.
* **`ApprovedTransactionAttributes`** — new interface for approved transaction attributes with a hardcoded `status: "APPROVED"`, `transactionId`, `transactionAmountInCents`, and `transactionTimestamp`.

## 15.0.0 - 2026-04-17
* feat!: remove MerchantNetwork types, change organizations.get() signature, and update child org response types
* Several breaking changes are introduced in this SDK regeneration:
* `organizations.get()` no longer accepts an `organizationId` parameter and now
* calls `GET /v2/issuer` instead of `GET /v2/issuers/{organizationId}`.
* `ChildrenClient.create()`, `get()`, and `update()` now return
* `ChildOrganizationResponse` instead of `ExternalOrganizationResponse`.
* `ChildOrganizationListResponse.data` now typed as `ChildOrganizationResponse[]`
* instead of `ExternalOrganizationResponse[]`.
* `MerchantNetwork` and `MerchantNetworkName` exported types have been removed.
* `ExternalOrganizationAttributes` has had multiple fields removed
* (`externalId`, `parentOrganizationId`, `merchantNetworks`, `nationalOffers`,
* `localOffers`, `useAttribution`, `createdAt`, `updatedAt`) and three new
* required fields added (`affiliateCommissionSplit`, `cardlinkedCommissionSplit`,
* `cardlinkedUserCommissionSplit`).
* Key changes:
* Remove `MerchantNetwork` and `MerchantNetworkName` exported types
* Change `OrganizationsClient.get()` to take no `organizationId` parameter, targeting `GET /v2/issuer`
* Replace `ExternalOrganizationResponse` with new `ChildOrganizationResponse` type on all children client methods
* Add new `ChildOrganizationResponse` and `ChildOrganizationAttributes` types
* Slim down `ExternalOrganizationAttributes`, removing 7 fields and adding 3 required commission-split fields
* 🌿 Generated with Fern

## 14.4.0 - 2026-04-16
### Added
* **`MerchantAsset`** — new interface representing a signed attribution asset (logo, banner, etc.) for a merchant, with `type`, `url`, and optional `alt` fields.
* **`MerchantAssetType`** — new enum with values `ImgView` (`"IMG_VIEW"`) and `BannerView` (`"BANNER_VIEW"`) identifying the kind of merchant asset.
* **`TransactionMerchantAttributes["assets"]`** — new optional field returning an array of `MerchantAsset` objects on merchant data within earned rewards responses.

## 14.3.0 - 2026-04-16
### Added
* **`PlacementTypeFilter`** — new enum type with values `placementMainPage` and `placementPushNotification` used to filter placements by type.
* **`ListPlacementsRequest["filter[type]"]`** — new optional filter on `listPlacements` to narrow results to a specific placement type using `PlacementTypeFilter`.
* **`ListPlacementsRequest["filter[name]"]`** — new optional filter on `listPlacements` to narrow results by exact placement name.
* **`PlacementsClient`** — now throws `KardApi.InvalidRequest` on HTTP 400 responses from the list placements endpoint.

## 14.2.0 - 2026-04-16
### Added
* **`RewardsClient.placementOffers()`** — new method to retrieve offers for a placement slot, sorted by highest cash back and limited by the placement's available slots; maps to `GET /v2/issuers/{organizationId}/users/{userId}/placements/{placementId}/offers`.
* **`GetOffersByPlacementRequest`** — new request interface with optional filters (`filter[search]`, `filter[purchaseChannel]`, `filter[category]`, `filter[isTargeted]`, `include`, `supportedComponents`) for the placement offers endpoint.

## 14.1.0 - 2026-04-16
### Added
* **`KardApiClient.organizations`** — new lazy-initialized accessor exposing `OrganizationsClient` for managing organization resources tied to the authenticated issuer.
* **`ChildrenClient`** — new sub-client at `client.organizations.children` supporting full lifecycle management of child organizations (list, create, get, update, delete) via paginated cursor-based endpoints.
* **`PlacementsClient`** — new sub-client at `client.organizations.placements` supporting full CRUD operations for main-page and push-notification placement resources.
* **New shared types** added across the `internalOrganizations` namespace including pagination, enrollment, placement, cadence, and external organization interfaces.
* **Subpath exports** `./organizations`, `./organizations/children`, and `./organizations/placements` added to `package.json` for direct deep imports.

## 14.0.0 - 2026-04-16
### Breaking Changes
* **`GetEarnedRewardsRequest["filter[status]"]`** — type changed from `string` to `KardApi.RewardedTransactionStatus`; callers passing raw strings such as `"APPROVED,SETTLED"` will get a compile error and must switch to a single `RewardedTransactionStatus` enum value (e.g. `RewardedTransactionStatus.Approved` or `RewardedTransactionStatus.Settled`).
### Changed
* **`GetEarnedRewardsRequest["filter[status]"]`** — the field now accepts only a single transaction status rather than a comma-separated list; update any usage that passed multiple statuses to use separate filtered requests if needed.
* **`getEarnedRewards` client** — `filter[status]` is now omitted from the outgoing query string when the value is `null` or `undefined`, preventing a bare `filter[status]=` parameter from being sent to the server.

## 13.0.0 - 2026-04-15
### Breaking Changes
* **`GetEarnedRewardsResponse`** — now includes a required `meta` field of type `GetEarnedRewardsMeta`; any code that constructs this type (e.g. in tests or mocks) must add `meta: { lifetimeRewardsInCents: number }` to avoid compile errors.
### Added
* **`GetEarnedRewardsMeta`** — new interface exported from the transactions module containing `lifetimeRewardsInCents`, which reports the user's lifetime rewards total in cents across all matched transactions.
* **`GetEarnedRewardsRequest["filter[status]"]`** — new optional parameter accepting a comma-separated string of statuses (e.g. `"APPROVED,SETTLED"`) to filter rewarded transaction results; defaults to `SETTLED` when omitted.
* **`RewardedTransactionStatus.Approved`** — new `"APPROVED"` enum value added to `RewardedTransactionStatus`.

## 12.4.0 - 2026-04-14
* ## [12.4.0] - 2025
* ### Changed
* **`BaseClientOptions`** — refactored to compose auth credentials via `OAuthAuthProvider.AuthOptions` instead of top-level `clientId` and `clientSecret` fields; update options objects to conform to the new intersection type.
* ### Added
* **`KardApiClient.fetch()`** — passthrough method for making arbitrary HTTP requests that automatically inherit the client's configured authentication, retry, logging, and timeout settings.
* **`OAuthTokenOverrideAuthProvider`** — new auth provider that accepts a pre-issued bearer token directly as an alternative to the client-credentials flow.
* **`OAuthAuthProvider.createInstance()`** — factory method that automatically selects the appropriate auth provider based on supplied options, along with new exported types `OAuthAuthProvider.ClientCredentials`, `OAuthAuthProvider.TokenOverride`, and `OAuthAuthProvider.AuthOptions`.
* **`makePassthroughRequest`** function and **`PassthroughRequest`** namespace — exported from the SDK core to allow arbitrary HTTP requests that inherit the client's auth, base URL, retry logic, and logging.
* **`KardApiError`** and **`KardApiTimeoutError`** — now expose an optional `cause` property and correctly capture stack traces for easier root-cause tracing.
* **`Fetcher.TimeoutError`** and **`Fetcher.UnknownError`** — now include an optional `cause` field exposing the underlying error for improved debugging and error chaining.
* ### Fixed
* **`UploadPartMultiStatus`** — now correctly sets its prototype chain using `new.target.prototype` and captures a proper stack trace, ensuring `instanceof` checks and stack traces work reliably in transpiled environments.
* **`BasicAuth`** — credentials are now optional; encoding is skipped when both `username` and `password` are empty strings, preventing malformed `Authorization` headers.

## 12.3.0 - 2026-04-10
* The `getEarnedRewards` method now accepts an optional `include` parameter, allowing callers to request related resources such as merchant and offer data in a single response. Pass a comma-separated string (e.g. `"merchant,offer"`) via the `include` field on `GetEarnedRewardsRequest`.

## 12.2.1 - 2026-04-10
* refactor: move CardNetwork type from transactions to commons
* The `CardNetwork` enum has been relocated from
* `src/api/resources/transactions/types/` to
* `src/api/resources/commons/types/` and is now re-exported from the
* commons index. The transactions index no longer exports it directly.
* Key changes:
* Moved `CardNetwork` definition to `commons/types/CardNetwork.ts`
* Added `CardNetwork` export to `commons/types/index.ts`
* Removed `CardNetwork` re-export from `transactions/types/index.ts`
* Added JSDoc comment describing supported card networks
* 🌿 Generated with Fern

## 12.2.0 - 2026-04-07
* The SDK now exports two new types, `AttributionFilter` and `AttributionState`, to represent placement context for attribution events. The `NotificationAttributionAttributes` and `OfferAttributionAttributes` interfaces gain a new optional `state` field of type `AttributionState`, which carries the rank position and active filters present when a user viewed an offer.

## 12.1.0 - 2026-04-07
* The SDK now exports a `FileUploadType` enum (`IncomingTransactionsFile`, `HistoricalTransactionsFile`) to represent the category of transaction file being uploaded. The `type` field on `CreateFileUploadData` and `FileUploadUrlData` has been widened to accept any `FileUploadType` value, enabling uploads of historical/back-filled transaction data in addition to real-time incoming transactions.

## 12.0.0 - 2026-04-06
* The `offer`, `merchant`, `location`, and `userOffer` notification types have been removed from the SDK. The `NotificationType` enum no longer includes `Offer`, `Merchant`, `Location`, or `UserOffer` values, and the corresponding variants have been removed from `NotificationDataUnion`. All associated exported types — including `WebhookOfferData`, `WebhookMerchantData`, `WebhookLocationsData`, `WebhookUserOfferData`, `BrokerAmount`, `BrokerAsset`, `BrokerReward`, `LocationAddress`, `LocationCoordinates`, `TimePeriod`, `OfferStatus`, `OfferType`, `UserOfferStatus`, `MerchantSource`, `LocationStatus`, and related enums — have also been removed. Update any code that references these types or handles these notification variants.

## 11.0.1 - 2026-04-03
* docs: remove deprecated financialInstitutionName from examples
* Remove the deprecated `financialInstitutionName` field from JSDoc
* example snippets in the transactions client and request body type.
* This reflects the ongoing deprecation of `financialInstitutionName`
* in favor of `financialInstitutionId` and keeps documentation
* consistent with the current recommended API usage.
* Key changes:
* Removed `financialInstitutionName` from the example in `TransactionsClient` JSDoc
* Removed `financialInstitutionName` from the example in `TransactionsRequestBody` JSDoc
* 🌿 Generated with Fern

## 11.0.0 - 2026-04-03
* The `financialInstitutionName` field in `CoreTransactionAttributes` is now optional (`string | undefined`), down from a previously required `string`. This reflects its deprecation in favor of `financialInstitutionId`. Existing code that accesses `financialInstitutionName` without an `undefined` check will need to be updated — for example, replace `attrs.financialInstitutionName.toUpperCase()` with `attrs.financialInstitutionName?.toUpperCase()`.

## 10.1.0 - 2026-04-02
* The `CoreTransactionAttributes` type now includes an optional `financialInstitutionId` field, providing a unique identifier for the financial institution associated with a transaction. The `financialInstitutionName` field has been deprecated in favor of `financialInstitutionId`.

## 10.0.1 - 2026-04-01
* docs: update example message in NotificationPayload
* Update the example notification message string in the
* NotificationPayload type documentation to reflect the latest
* wording used for earned reward notifications.
* Key changes:
* Replaced the example `message` value in the `NotificationPayload`
* JSDoc from "You have earned a 72 cent reward..." to the updated
* "Thanks for shopping at McDonald's! We're checking to see if your
* purchase qualifies for cash back."
* 🌿 Generated with Fern

## 10.0.0 - 2026-03-30
* The `cardLastFour` property in `CoreTransactionAttributes` has been replaced with `cardLastFours` as an array of strings. Existing code accessing `cardLastFour` will need to be updated to use `cardLastFours[0]` for the first card number, or handle the array appropriately when multiple candidate cards are provided.

## 9.0.0 - 2026-03-27
* The X-Kard-Target-Issuer header configuration has been moved from client initialization options to a request-specific field. For token requests, pass the X-Kard-Target-Issuer value directly in the GetTokenRequest object instead of the client options or request options.

## 8.1.0 - 2026-03-25
* The CoreTransactionAttributes interface now includes an optional `cardLastFour` property that provides the last four digits of the card used for transactions.

## 8.0.0 - 2026-03-18
* The user update and get methods now return `UserResponseObject` instead of `UpdateUserObject`. Existing code calling these methods will need to update type annotations and potentially handle the new response structure. The SDK also introduces new specialized types for user update requests (`UpdateUserRequestDataUnion`) and adds support for a `historicalTransactionsSent` attribute.

## 7.0.0 - 2026-03-18
* The progress bar configuration API has been restructured for better layout organization. The `ProgressBarLabel` and `ProgressBarLabelPosition` types have been removed and replaced with `ProgressBarLabelPair` which uses `left` and `right` properties. The `ProgressBar.segmentIcon` field has been replaced with a `segments` field that provides layout-specific segment configuration. Update your code to use the new paired label structure and segments configuration object.

## 6.0.0 - 2026-03-17
* The ProgressBar interface now includes a required `labels` property that allows configuration of text labels around progress bars in different view layouts. This breaking change enables more flexible progress bar presentation but requires existing code to provide label configuration.

## 5.3.0 - 2026-03-17
* The ProgressBar interface now includes an optional `segmentIcon` property that allows customization of SVG icons for each segment when the progress bar is displayed in segmented mode.

## 5.2.0 - 2026-03-16
* New optional `xKardTargetIssuer` parameter available on client configuration and individual request options to override the X-Kard-Target-Issuer header. This enables dynamic targeting of different issuers within the Kard platform.

## 5.1.0 - 2026-03-16
* The SDK now supports a new ProgressBar component type in the rewards system. The ProgressBar interface allows tracking offer redemption progress with configurable display options including segmented progress bars and custom labels.

## 5.0.0 - 2026-03-13
* The `financialInstitutionName` field in transaction objects has been changed from a restricted enum to an open string type. Existing code using `FinancialInstitutionName` enum constants must be updated to use string literals instead (e.g., replace `KardApi.FinancialInstitutionName.FirstFinancialBank` with `"First Financial Bank"`).

## 4.10.0 - 2026-03-13
* The offers response object now includes an optional metadata field that provides information about the full result set across all pages, including all distinct categories available in the filtered results.

## 4.8.0 - 2026-03-09
* The `GetOffersByUserRequest` now supports a new optional `filter[search]` parameter for case-insensitive filtering of offers by merchant name.

## 4.7.2 - 2026-03-09
* fix: correct API endpoint URL for transaction uploads
* Updates the transactions upload endpoint from `/transactions/upload` to `/transactions/uploads` to match the correct API specification. This fixes potential 404 errors when uploading transaction data.
* Key changes:
* Updated POST endpoint URL in TransactionsClient.upload method
* Corrected timeout error message to reflect proper endpoint path
* Ensures API calls reach the correct server endpoint
* 🌿 Generated with Fern

## 4.8.0 - 2026-03-04
* feat: add logo flare support and expand component options
* Enhance the offers API with logo flare functionality for better visual customization of offer displays. The logo flare system provides flexible styling options including border colors, badge positioning, and icon support.
* Key changes:
* Add LogoFlare interface with border color and optional badge configuration
* Add LogoFlareBadge interface with icon and position properties
* Add LogoFlareBorderColor and LogoFlareBadgePosition enums for styling options
* Add "SECONDARY" option to ButtonStyle enum for additional CTA button styles
* Add "boostedReward" and "logoFlare" component types to ComponentType enum
* Add boostedReward and logoFlare fields to OfferComponents interface
* Update documentation comments to be more concise for supportedComponents parameters
* 🌿 Generated with Fern

## 4.7.0 - 2026-03-03
* feat: add bulk transaction upload URL generation
* Add new createBulkTransactionsUploadUrl method to enable bulk file uploads for transactions. This method generates up to 10 presigned PUT URLs for uploading JSONL transaction files (up to 5GB each) directly to storage, with 15-minute expiration times. Files can be uploaded as plain JSONL or gzip-compressed format.
* Key changes:
* Add createBulkTransactionsUploadUrl method to TransactionsClient
* Create new type definitions for file upload request/response handling
* Move ForbiddenError from files module to commons for shared usage
* Clean up module exports by removing files-specific error exports
* Add comprehensive documentation and usage examples
* 🌿 Generated with Fern

## 4.6.0 - 2026-03-03
* feat: add file processing result notification type
* This change extends the notification system to support file processing results, enabling the API to notify clients when file processing operations complete.
* Key changes:
* Add FileProcessingResult to NotificationType enum
* Create FileResultData interface with id and attributes fields
* Extend NotificationDataUnion to include FileProcessingResult type
* Add optional errors field to NotificationPayload for error handling
* Include comprehensive documentation example for file processing notifications
* 🌿 Generated with Fern

## 4.5.0 - 2026-03-03
* feat: add FinancialInstitutionName enum type for structured institution names
* Replace string-based financial institution names with a strongly-typed enum containing
* predefined bank and credit union names. This improves type safety and ensures consistent
* naming across the API.
* Key changes:
* Add FinancialInstitutionName enum with 37 predefined financial institutions
* Replace string type with FinancialInstitutionName enum in CoreTransactionAttributes
* Update documentation examples to use enum values instead of string literals
* Export new FinancialInstitutionName type from transactions module
* 🌿 Generated with Fern

## 4.4.0 - 2026-03-02
* feat: add optional startIcon field to CtaComponent
* Add support for displaying icons on CTA buttons by introducing an optional startIcon field to the CtaComponent interface. This enhancement allows for more visually appealing and intuitive button designs while maintaining backward compatibility.
* Key changes:
* Add optional startIcon field of type string to CtaComponent interface
* Include JSDoc documentation for the new field
* Maintain backward compatibility with existing implementations
* 🌿 Generated with Fern

## 4.3.2 - 2026-02-27
* chore: update Fern CLI version
* Updates the Fern CLI version from 3.90.4 to 3.93.2 in the metadata configuration. This is a routine maintenance update that brings the project up to date with the latest CLI tooling improvements and bug fixes.
* Key changes:
* Update cliVersion from 3.90.4 to 3.93.2 in .fern/metadata.json
* Maintain compatibility with existing generator configurations
* Ensure project stays current with Fern toolchain updates
* 🌿 Generated with Fern

## 4.3.1 - 2026-02-26
* chore: update Fern CLI version to 3.90.4
* This commit updates the Fern CLI version used in the project metadata from 3.88.1 to 3.90.4, bringing the project up to date with the latest CLI improvements and bug fixes.
* Key changes:
* Update cliVersion from 3.88.1 to 3.90.4 in .fern/metadata.json
* Maintain compatibility with existing generator configuration
* Ensure project uses latest Fern CLI capabilities
* 🌿 Generated with Fern

## 4.3.0 - 2026-02-25
* feat: add boost offer functionality to users attributions API
* Introduce a new boost method in the AttributionsClient that allows recording when a user boosts an offer. This creates attribution events with eventCode=BOOST and medium=CTA, enabling tracking of user engagement with promotional content.
* Key changes:
* Add boost method to AttributionsClient with full error handling and documentation
* Create BoostOfferRequest and BoostOfferResponse type definitions with attributes support
* Extend EventCode enum to include "BOOST" for attribution tracking
* Add support for optional offer data inclusion via include parameter
* Update API documentation with usage examples and parameter descriptions
* 🌿 Generated with Fern

## 4.2.1 - 2026-02-25
* chore: update Fern CLI version
* Update the Fern CLI version from 3.76.0 to 3.88.1 in the metadata configuration. This internal tooling update ensures the project uses the latest CLI features and improvements.
* Key changes:
* Bump cliVersion from 3.76.0 to 3.88.1 in .fern/metadata.json
* Keep generator configuration unchanged
* Maintain compatibility with existing generator versions
* 🌿 Generated with Fern

## 4.2.0 - 2026-02-23
* feat: add baseReward component type and field to offer components
* This change introduces a new "BaseReward" component type and corresponding baseReward field to the OfferComponents interface. This enhancement provides better structure for displaying formatted reward information in offer components.
* Key changes:
* Add "BaseReward" component type to ComponentType enum
* Add optional baseReward field to OfferComponents interface
* Include documentation for the new baseReward field as "Formatted reward string"
* 🌿 Generated with Fern

## 4.1.2 - 2026-02-20
* chore: downgrade Fern CLI version to 3.76.0
* Update the CLI version from 3.79.2 to 3.76.0 in the metadata configuration. This change may be due to compatibility requirements or rolling back to a stable version.
* Key changes:
* Downgrade cliVersion from 3.79.2 to 3.76.0 in .fern/metadata.json
* Maintain existing generator configuration and versions
* 🌿 Generated with Fern

## 4.1.1 - 2026-02-18
* refactor: update package export path for helpers module
* Refactor the package exports to use a cleaner path for the helpers module,
* changing from "./src/helpers/hem.ts" to "./helpers/hem". This simplifies
* the import path for consumers while maintaining full TypeScript support
* and compatibility with both CommonJS and ESM module systems.
* Key changes:
* Update export path from "./src/helpers/hem.ts" to "./helpers/hem" in package.json
* Update corresponding export path in .fern/metadata.json configuration
* Maintain all existing type definitions and module format support
* 🌿 Generated with Fern

## 4.1.0 - 2026-02-18
* feat: add package export for HEM helper module
* Add new package export configuration to expose the HEM (hash email) helper
* utility. This enhancement provides developers with direct access to the HEM
* functionality through a dedicated export path, improving the SDK's usability
* for email hashing operations.
* Key changes:
* Add export configuration for src/helpers/hem.ts in package.json
* Configure dual module support (ESM/CommonJS) for HEM helper
* Update Fern generator metadata to include new package export config
* Clean up .gitignore by removing unnecessary Claude-related entries
* 🌿 Generated with Fern

## 4.0.1 - 2026-02-18
* chore: update Fern CLI version to 3.79.2
* This change updates the Fern CLI version in the metadata configuration from 3.29.0 to 3.79.2, bringing the project up to date with the latest tooling improvements and bug fixes.
* Key changes:
* Update cliVersion from 3.29.0 to 3.79.2 in .fern/metadata.json
* Maintain compatibility with existing generator configuration
* Ensure access to latest Fern CLI features and stability improvements
* 🌿 Generated with Fern

## 4.0.0 - 2026-02-17
* refactor: remove agent skills and custom HEM helper function
* This change removes agent-specific documentation and the custom HEM helper functionality,
* simplifying the SDK by removing non-core features. The changes affect documentation,
* configuration, and custom helper exports.
* Key changes:
* Delete agent skills documentation and symlink in .agents/ and .claude/
* Remove HEM helper function exports from package.json
* Clean up .gitignore by removing .claude directory exclusions
* Remove custom helper functions documentation from reference.md
* 🌿 Generated with Fern

## 3.0.0 - 2026-02-17
* refactor: simplify transaction attributes structure
* Streamlines transaction data model by replacing complex nested objects with direct property access. This change improves API usability and reduces data structure complexity while maintaining essential financial institution information.
* Key changes:
* Replace nested financialInstitution object with direct financialInstitutionName string property
* Remove CoreMerchant interface and associated merchant property
* Remove FinancialInstitution interface (rssdId no longer exposed)
* Update documentation examples to reflect simplified structure
* Clean up exports to remove unused types
* 🌿 Generated with Fern

## 2.3.0 - 2026-02-06
* feat: add action configuration support to CTA components
* Add new CtaAction interface to define configurable button actions for CTA components. This enhancement allows buttons to specify custom HTTP endpoints and methods to be called when clicked, providing greater flexibility in user interaction handling.
* Key changes:
* Add CtaAction interface with url and method properties for HTTP action configuration
* Add optional action property to CtaComponent interface to support custom button behaviors
* Export new CtaAction type in the rewards module index
* 🌿 Generated with Fern

## 2.2.2 - 2026-02-06
* fix: correct API endpoint path in attribution activation
* Remove incorrect "/attributions" segment from the offer activation endpoint URL to match the correct API specification. This fixes the endpoint path from `/v2/issuers/{organizationId}/users/{userId}/attributions/offers/{offerId}/activate` to `/v2/issuers/{organizationId}/users/{userId}/offers/{offerId}/activate`.
* Key changes:
* Remove "/attributions" from offer activation endpoint URL
* Update timeout error message to reflect corrected endpoint path
* Ensure API calls target the proper endpoint structure
* 🌿 Generated with Fern

## 2.2.1 - 2026-02-05
* fix: correct API endpoint path for offer activation
* Update the offer activation endpoint URL to include the correct path segment.
* The endpoint was missing '/attributions' in the path, which has been added
* to ensure proper routing to the attributions service.
* Key changes:
* Fix endpoint path from /users/{userId}/offers/ to /users/{userId}/attributions/offers/
* Update corresponding timeout error message to reflect correct endpoint path
* Ensure API calls are routed to the proper attributions service
* 🌿 Generated with Fern

## 2.2.0 - 2026-02-05
* feat: add core transaction support and offer activation endpoint
* Add support for core banking transaction type with limited card-level data alongside the existing transaction and matched transaction types. Also introduce new offer activation endpoint for user attribution events.
* Key changes:
* Add coreTransaction type with CoreTransactionAttributes, FinancialInstitution, and CoreMerchant types
* Update transaction endpoints to support third transaction type from core banking systems
* Add users.attributions.activate() endpoint for recording offer activation events
* Update documentation to clarify ISO 8601 timestamp format requirements
* Add new EventCode.ACTIVATE and OfferMedium.CTA enum values
* Remove references to deprecated includeLocal query parameter in location endpoints
* 🌿 Generated with Fern

## 2.1.0 - 2026-02-04
* feat: add UI component support for offers and locations
* Add support for UI components in offer and location endpoints through a new
* supportedComponents query parameter. This allows clients to request specific
* UI component types and receive structured component data for rendering offers.
* Key changes:
* Add supportedComponents parameter to GetLocationsByUserRequest and GetOffersByUserRequest
* Implement supportedComponents query parameter handling in client methods
* Add ComponentType enum with shortDescription, longDescription, cta, tags, and detailTags
* Add OfferComponents interface for structured UI component data
* Add CtaComponent interface and ButtonStyle enum for call-to-action buttons
* Add optional components field to OfferCommonFields for including UI component data
* 🌿 Generated with Fern

## 2.0.0 - 2026-01-29
* refactor: rename Webview to WebView for consistent casing
* Update API naming convention to use proper camelCase for WebView across the codebase.
* This improves consistency and follows standard naming conventions for multi-word identifiers.
* Key changes:
* Rename getWebviewToken method to getWebViewToken
* Rename WebviewTokenResponse type to WebViewTokenResponse
* Update file name from WebviewTokenResponse.ts to WebViewTokenResponse.ts
* Update documentation and examples to reflect new naming
* 🌿 Generated with Fern

## 1.0.1 - 2026-01-29
* docs: update section heading from "Webview Authentication" to "Webview"
* Update documentation section heading to simplify and improve clarity. The section
* covers webview functionality with authentication being just one aspect, so the
* broader "Webview" title is more appropriate.
* Key changes:
* Rename section heading from "Webview Authentication" to "Webview"
* Maintain existing functionality and API endpoints
* Improve documentation organization and readability
* 🌿 Generated with Fern

## 1.0.0 - 2026-01-29
* Initial release of the TypeScript SDK.
* Provides core client functionality, authentication support, and documented usage examples to help you get started quickly.
