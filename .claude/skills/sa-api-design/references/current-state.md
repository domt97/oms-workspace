# REST API design — how the OMS does it today (snapshot)

Moved out of `SKILL.md` so the rules load without it. This is a hand-written snapshot, not a rule: before relying on
a line, check it against `architecture/generated/<service>.md` and the code — code wins. A gap listed here without an
open-question number is not yet in `architecture/open-questions.md`.

## OMS today (verified in code)
**Paths**
- stores-service: `/v1/store/merchants/{merchantId}/stores/{storeId}/...` (controllers under `infrastructure/rest/api`, class-level `@RequestMapping("/v1/store")`). Internal: `/internal/v1/store/merchants/{merchantId}/stores/{storeId}/order-quote` (`OrderQuoteInternalController` under `infrastructure/rest/internal`, `@Hidden`; a read sent as `POST` because of the SKU list) and `/internal/v1/store/cart-items` (`CartItemsInternalController`, the same way; merchants and stores in the body, because one call reads up to 10 stores).
- inventory-service: seller paths under `/v1/inventory/merchants/{merchantId}/stores/{storeId}/...` (`StoreInventoryController`); the anonymous storefront read under `/v1/inventory/inventories/products/{productId}`, without a merchant (open question 6). Internal (`@Hidden`): `/internal/v1/inventory/inventories` (`InventoryInternalController`) and `/internal/v1/inventory/availability` (`AvailabilityInternalController`, a read sent as `POST`, shaped like `cart-items`).
- A customer's own data has `me` in the path and no customer id: `/v1/customer/me`, `/v1/cart/me/...`, `/v1/order/me/orders/...`, `/v1/order/me/delivery-quotes`; the customer comes from the token.
- Prefix convention: `/v<major>/<service>/...` for public APIs and `/internal/v<major>/<service>/...` for service-to-service calls. `architecture/generated/<service>.md` lists every endpoint with its visibility.

**Validation and errors**
- Request DTOs use Jakarta validation with `@Valid`. Exception: `ImportStoreProductsRequest` (`POST .../products/import`) has **no `@Valid` and no constraints**.
- Errors use `oms-core` `GlobalExceptionHandler` (`oms-core/.../rest/GlobalExceptionHandler.java`). Body is `ErrorResponse {error, errors[], status, timestamp, path, code?}` (`code` from oms-core 1.2.0, left out when unset).

  | Exception | Status |
  |-----------|--------|
  | `NotFoundException` | 404 |
  | `ValidationException` and bean validation | 400 (bean validation lists `field: message`) |
  | `BusinessException` | 422 |
  | anything else | 500 `Internal Server Error` (message hidden) |

  Services extend the handler: `StoreExceptionHandler`, `InventoryExceptionHandler`.
- Bad paging input becomes **500, not 400** on endpoints that use `PageUtils.toPageRequest` directly: an unknown `sortBy` or `direction` throws from Spring Data or `Sort.Direction.valueOf`, which the catch-all maps to 500. stores-service product search and collection products check paging in the controller (`RestPaging`) and allow-list `sortBy` (`StoreProductPersistenceAdapter.toSearchPageRequest`) → 400; follow that pattern.

**Paging and responses**
- Paging: `pageNumber`/`pageSize`/`sortBy`/`direction` query params mapped to `DomainPageRequest`. Response is `PagedResult<T>` (`oms-core/.../domain/page/PagedResult.java`). Max page size only on collection products (100); product search has none because the storefront depends on it (`integration.md` → Front-end consumers).

**Write semantics**
- Store state changes use action sub-resources: `PUT .../stores/{storeId}/close`, `PUT .../reopen`, `POST .../availability/{storeAvailabilityId}/cancel`, `POST .../collections/{collectionId}/add-products`. Name path variables `<thing>Id` (not `{id}`): the MDC defaults in oms-core `app.logging.mdc.fields` cover the common ones; others are added per service in `application.yaml`.
- Stock adjustment (`POST …/stock-adjustments`) requires an `Idempotency-Key` header (UUID), kept on the movement it makes, unique per inventory (BR-INV-12): the example to copy for a POST that moves quantities. The cart's add (`POST /v1/cart/me/lines`) keeps its key per customer for 24 hours, and a refused add leaves it free.

**Documentation and clients**
- OpenAPI via springdoc 2.3.0 (`/swagger-ui.html`, `@Operation`/`@ApiResponses` on every public endpoint). Internal endpoints are `@Hidden`.
- Service-to-service: `InventoryServiceClient` and `PromotionServiceClient` of stores-service are ports without adapters. Built: order-service's `StoresOrderQuoteClient` (`RestClient`) and cart-service's `ServicesFacts` and `OrderCheckouts` on `InternalCalls` (JDK `HttpClient`, one time limit for the token and several calls; see `sa-resilience-observability`).

## Known gaps
- inventory's storefront read by product has no merchant in the path (open question 6).
- Import request not validated; invalid `sortBy`/`direction` → 500 outside product search; no max page size on product search.
- No shared HTTP client for service-to-service calls: each client sets its own time limits, and whether a call may be repeated is in its contract (`integration.md`).
- stores-service update-product's two kinds of 409 have no `ErrorResponse` `code` and differ only by message (other errors carry one, e.g. `MEMBER_BUSY`, `INSUFFICIENT_STOCK`; oms-core `BusinessException.withCode`, `GlobalExceptionHandler.errorResponse(...)`): oms-web re-reads the product to tell them apart.
