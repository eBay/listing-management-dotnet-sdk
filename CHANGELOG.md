# ChangeLog

## 0.7.3 (12/16/2026)

### Fixed

- `Content-Language` and the other content headers (such as `Content-Disposition` and `Expires`) are now sent on requests without a body, such as `GET`, when you set them in `RequestOptions.Headers` or the configuration's default request options. They were dropped, because .NET only attaches content headers to a request body.

## 0.7.2 (12/16/2026)

### Fixed

- GraphQL `Decimal` inputs, such as prices, costs and tax percentages in `CreateListingAsync`, `UpdateListingAsync`, `RelistListingAsync`, `BulkUpdateInventoryAsync` and `CreateSecondChanceListingAsync`, and the price range filter of `SellerListingsAsync`, are now sent as JSON strings, such as `"25.00"`, as the GraphQL `Decimal` type specifies. They were sent as JSON numbers. Property types are unchanged (`decimal`).

## 0.7.1 (12/11/2026)

### Security

- On .NET Framework 4.7.2 the SDK now requires `System.Text.Json` 10.0.16 or later (was 10.0.0). 10.0.0 through 10.0.15 have two high-severity denial-of-service vulnerabilities: [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) and [CVE-2026-136570](https://github.com/advisories/GHSA-mr7c-36pq-2g89). .NET 8, 9 and 10 apps use the runtime's own `System.Text.Json`, so the SDK cannot patch it there: install the .NET runtime update that fixes these CVEs.

## 0.7.0 (11/26/2026)

### Breaking changes

- The following operations changed signature on `MediaClient`:
| Operation | Previous signature | New signature |
| --- | --- | --- |
| `UploadVideoAsync` | `UploadVideoAsync(string videoId, string? contentLength, string? contentRange, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `UploadVideoAsync(string videoId, Stream body, string? contentLength, string? contentRange, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |

### Added

- Local mock servers: base URL properties accept plain `http` when the host is a loopback host (`127.0.0.1`, `::1` or `localhost`) that you also add to `ListingManagementConfiguration.AllowedHosts`. Before, every base URL had to use HTTPS. Every other host still requires HTTPS. `ListingManagementConfiguration.LoopbackHosts` lists the loopback hosts.

### Changed

- Fixed declared multipart uploads so `CreateImageFromFileAsync` and `UploadFileAsync` send the caller’s file with a matching multipart boundary and leave the stream open.
- Updated the `media` OpenAPI document to the latest definitions.
- Hosts are compared case-insensitively and without IPv6 brackets, so `[::1]` and `::1` match.

## 0.6.0 (11/17/2026)

Updates the GraphQL client to eBay's current GraphQL schema. The REST APIs are unchanged.

### Breaking changes

#### `SellerListingsAsync` returns a success or an error

eBay's `sellerListings` query now returns either the listings or an error, and eBay rejects the query 0.5.0 sends ("cannot select field: listings on union"). `SellerListingsAsync` still returns `ISellerListings_SellerListings`, but `Listings` moved to the success type:

```csharp
var result = await client.GraphQL.SellerListingsAsync(input);
switch (result)
{
    case ISellerListings_SellerListings_ListingsSuccess success:
        // success.Listings, as before
        break;
    case ISellerListings_SellerListings_ListingIdsMaxLimitError tooMany:
        // more listing ids than tooMany.MaxAllowed
        break;
}
```

`ISellerListings_SellerListings_SellerListingsOutput` and `SellerListings_SellerListings_SellerListingsOutput` are removed.

#### Removed input fields

eBay removed these deprecated input fields from the schema:

- `CompanyName` from `CreateListingSellerContactInput`, `RelistListingSellerContactInput` and `UpdateListingSellerContactInput` (no longer supported)
- `RateTableId` from `CreateListingShippingOptionsInput`, `RelistListingShippingOptionsInput` and `UpdateListingShippingOptionsInput`. Use `ShippingRateTableId`.
- `ShippingDiscountRuleId` from the same three types. Use `CombinedShippingRuleId`.
- `EndListingInput.ListingIdentifierInput`. Use `EndListingInput.ListingIdentifier`.

#### GraphQL enum values renumbered

New marketplaces are inserted between existing members, which changes the numeric values of the members after them in `BusinessPolicyMarketplace` and `ListingMarketplace`. Code that uses the member names is unaffected.

### Added

- `SellerListingInput.ItemsFilter` (`SellerListingItemsSelectionInput`): select items of a multiple-SKU listing by SKU.
- `SellerActiveListingSearchFilterInput.PriceRange` (`SellerListingPriceRangeInput`): filter `SellerListingSearchAsync` by price.
- `SellerListingSearchAsync` result types for the new errors `MinPriceExceedsMaxPriceError` and `SellerListingSearchInvalidPageCursorError`.
- Result types for the new `SubsidiaryListingViolation` and `SubsidiaryListingWarning` in the violations and warnings of `CreateListingAsync`, `CreateSecondChanceListingAsync`, `RelistListingAsync`, `UpdateListingAsync`, `EndListingAsync` and `BulkUpdateInventoryAsync`.
- `ListingPartialSuccess` as a listing type in `SellerListingsAsync` results.
- Marketplaces `EbayBefr` and `EbayCafr` (both enums), `EbayBenl` and `EbayMotorsUs` (`ListingMarketplace`) and `EbayUsMotors` (`BusinessPolicyMarketplace`).

### Fixed

- `SellerListingsAsync` works again (see Breaking changes).
- Responses that contain a `SubsidiaryListingViolation` or `SubsidiaryListingWarning` no longer fail with `GraphQLException` ("Unknown __typename").
- A GraphQL input object with no properties set is sent as `{}` instead of `null`. Before, a call such as `StartListingPreviewsCreationAsync(new StartListingPreviewsCreationInput())` failed because eBay rejects `null` for a required input, and an empty object in a required field (for example `CreateListingItemTermsInput.PricingTerms`) was sent as `null`. Passing `null` itself works as before: it is sent as `null` where the operation accepts it and rejected where it doesn't.

## 0.5.0 (11/06/2026)

### Breaking changes

#### Removed StrawberryShake types

The typed GraphQL client is now generated by the SDK generator instead of StrawberryShake. Every type that `ListingGraphQLClient` accepts or returns keeps its name, namespace (`EBay.ListingManagement.Generated.GraphQL`) and members. The result interfaces, result classes, input classes and enums are unchanged. Only StrawberryShake's own plumbing is no longer public:

- `IListingManagementGraphQLClient`, `ListingManagementGraphQLClient`, and the per-operation `I{Operation}Query`, `I{Operation}Mutation`, `{Operation}Query`, `{Operation}Mutation` and `{Operation}{Kind}Document` types
- `AddListingManagementGraphQLClient` (namespace `Microsoft.Extensions.DependencyInjection`). Use `AddListingManagementSdk`.
- the `EBay.ListingManagement.Generated.GraphQL.State` namespace, `{Enum}Serializer` and `{Input}InputValueFormatter`
- input classes no longer implement `State.I{Input}Info`

#### File downloads return the file

`FeedClient.GetResultFileAsync`, `GetInputFileAsync` and `GetLatestResultFileAsync`, and `MediaClient.DownloadPostOrderDocumentAsync` now return `Task<Stream?>` with the downloaded file. Before, they returned `Task` and the file was discarded. Code that only awaited them compiles unchanged; recompile against 0.5.0.

#### Simpler dependency injection

- `AddListingManagementSdk` now registers only the configuration and a singleton `ListingManagementClient`. `InventoryClient`, `FeedClient`, `MediaClient`, `StoresClient` and `ListingGraphQLClient` are no longer registered individually: inject `ListingManagementClient` and use its `Inventory`, `Feed`, `Media`, `Stores` and `GraphQL` properties.
- The SDK no longer uses `IHttpClientFactory` or registers named `HttpClient`s, and no longer depends on `Microsoft.Extensions.Http`. To customise HTTP (proxy, client certificates, test doubles), use the new `ListingManagementClient(ListingManagementConfiguration, HttpMessageHandler)` constructor.

### Security

- The access token is sent only to trusted hosts. Before, it was attached to requests for any HTTPS host configured as a base URL. The client constructors now throw `InvalidOperationException` when a base URL uses a host that is not trusted.

### Added

- `ListingManagementConfiguration.AllowedHosts` for additional hosts trusted with the access token, and `ListingManagementConfiguration.DefaultAllowedHosts`. The eBay production hosts (`api`, `apim` and `apiz.ebay.com`), their sandbox counterparts (for example `api.sandbox.ebay.com`) and the sandbox GraphQL host `graphqlapi.sandbox.ebay.com` are trusted by default.
- Target framework `net472` (.NET Framework 4.7.2).
- Typed GraphQL operations work with the standalone `new ListingManagementClient(config)` constructor. Before, they needed dependency injection.

### Changed

- Dependency minimums are lowered to the versions Kiota itself requires, so projects can keep older compatible versions: `Microsoft.Kiota.Bundle` >= 1.22.0 and `Microsoft.Extensions.DependencyInjection.Abstractions` >= 6.0.0. Previously the SDK required the newest 10.0.x packages. On .NET Framework the SDK requires `System.Text.Json` >= 10.0.0, matching the oldest supported .NET LTS (.NET 10). None of these minimums has a known vulnerability, and each release is tested at both the minimum and the latest versions.
- `GraphQL.ExecuteRawUnsafeAsync` under dependency injection now throws `UnauthorizedException` for HTTP 401 and `GraphQLException` for other non-2xx responses. It used to throw a raw `HttpRequestException`. Standalone mode already behaved this way.
- On .NET Framework the SDK's HttpClients allow 64 connections per host instead of the `ServicePointManager` default of 2.
- `ListingManagementConfiguration.HttpTimeout` and `RequestOptions.Headers` have `set` accessors instead of `init`, so projects compiled with C# 7.3 can assign them. Existing source compiles unchanged; recompile code that was built against 0.4.0.
- REST documentation links now point to `https://developer.ebay.com` instead of site-relative paths.

### Deprecated

eBay marks the in-store pickup and location-hours fields of the Inventory API as deprecated, so these generated members now carry `[Obsolete]` (compiler warning CS0618 where used):

- `Availability.PickupAtLocationAvailability`, `AvailabilityWithAll.PickupAtLocationAvailability`, `PickupAtLocationAvailability`, `AvailabilityTypeEnum`
- `InventoryLocation`, `InventoryLocationFull` and `InventoryLocationResponse`: `LocationInstructions`, `OperatingHours`, `SpecialHours`; `InventoryLocationResponse.Phone`
- `OperatingHours`, `SpecialHours`, `Interval`

### Fixed

- `MediaClient.CreateImageFromFileAsync` and the other file uploads no longer close the stream you pass in.
- `CreateListingAsync` no longer throws `GraphQLException` ("Value cannot be null.") when the response is a `CreateListingValidationSuccess`.

## 0.4.0 (09/25/2026)

### Added

- Target frameworks `net8.0` and `net9.0`, in addition to `net10.0`.

## 0.3.0 (09/14/2026)

### Breaking changes

#### Renamed operations

| Client | Previous | Current |
| --- | --- | --- |
| `ListingGraphQLClient` | `GetSellerListingsAsync` | `SellerListingsAsync` |
| `ListingGraphQLClient` | `GetSellerListingSearchAsync` | `SellerListingSearchAsync` |
| `ListingGraphQLClient` | `GetVideosByIdsAsync` | `VideosByIdsAsync` |

#### Changed signatures

`FeedClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `CreateCustomerServiceMetricTaskAsync` | `(CreateServiceMetricsTaskRequest body, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string acceptLanguage, CreateServiceMetricsTaskRequest body, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `CreateTaskAsync` | `(CreateTaskRequest body, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string xEBAYCMARKETPLACEID, CreateTaskRequest body, string? acceptLanguage, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetCustomerServiceMetricTasksAsync` | `(Action<RequestConfiguration<Customer_service_metric_taskRequestBuilder.Customer_service_metric_taskRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string feedType, string? dateRange, int? limit, int? lookBackDays, int? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetInventoryTasksAsync` | `(Action<RequestConfiguration<Inventory_taskRequestBuilder.Inventory_taskRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string feedType, string? scheduleId, int? lookBackDays, string? dateRange, int? limit, int? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetOrderTasksAsync` | `(Action<RequestConfiguration<Order_taskRequestBuilder.Order_taskRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string? dateRange, string? feedType, int? limit, int? lookBackDays, int? offset, string? scheduleId, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetSchedulesAsync` | `(Action<RequestConfiguration<ScheduleRequestBuilder.ScheduleRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string feedType, int? limit, int? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetScheduleTemplatesAsync` | `(Action<RequestConfiguration<Schedule_templateRequestBuilder.Schedule_templateRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string feedType, int? limit, int? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetTasksAsync` | `(Action<RequestConfiguration<TaskRequestBuilder.TaskRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string? dateRange, string? feedType, int? limit, int? lookBackDays, int? offset, string? scheduleId, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |

`InventoryClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `GetInventoryItemsAsync` | `(Action<RequestConfiguration<Inventory_itemRequestBuilder.Inventory_itemRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string? limit, string? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetInventoryLocationsAsync` | `(Action<RequestConfiguration<LocationRequestBuilder.LocationRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string? limit, string? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
| `GetOffersAsync` | `(Action<RequestConfiguration<OfferRequestBuilder.OfferRequestBuilderGetQueryParameters>>? configure, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string sku, string? format, string? limit, string? marketplaceId, string? offset, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |

`MediaClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `UploadVideoAsync` | `(string videoId, Stream body, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` | `(string videoId, string? contentLength, string? contentRange, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |

### Added

`ListingGraphQLClient`:

- `UserSavedSearchesAsync`

`MediaClient`:

- `DownloadPostOrderDocumentAsync(string documentId, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)`
- `RemovePostOrderDocumentAsync(string documentId, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)`
- `UploadPostOrderDocumentAsync(Stream fileContent, string fileName, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)`
