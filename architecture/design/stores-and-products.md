# Stores and products

`stores-service` knows the merchants, who works for them, their stores and their products. How to read a function: [README.md](README.md). Decisions: [ADR 0008](../adr/0008-store-staff-identity-and-access.md) (members) and
[ADR 0011](../adr/0011-cart-service.md) (the read for the cart). Fields and error codes: [integration.md](../integration.md).

| Function | Started by | State |
|---|---|---|
| [Register a merchant](#register-a-merchant) | Seller Centre | Built |
| [Show merchants, stores and members](#show-merchants-stores-and-members) | Seller Centre | Built |
| [Invite a person](#invite-a-person) | Seller Centre, members page | Built |
| [Accept an invitation](#accept-an-invitation) | Seller Centre | Built |
| [Revoke an invitation](#revoke-an-invitation) | Seller Centre, members page | Built |
| [Edit or remove a member](#edit-or-remove-a-member) | Seller Centre, members page | Built |
| [Transfer the ownership](#transfer-the-ownership) | Platform administrator, no page | Built |
| [Create a store](#create-a-store) | Seller Centre | Built |
| [Show a store](#show-a-store) | Storefront, Seller Centre | Built |
| [Change settings and hours, close and reopen](#change-settings-and-hours-close-and-reopen) | Seller Centre, store page | Built |
| [Add or cancel a closure](#add-or-cancel-a-closure) | Seller Centre, store page | Built |
| [Show and search products](#show-and-search-products) | Storefront, Seller Centre | Built |
| [Create a product](#create-a-product) | Seller Centre | Built |
| [Change a product](#change-a-product) | Seller Centre | Built |
| [Import products from Excel](#import-products-from-excel) | Seller Centre | Built |
| [Group products in collections](#group-products-in-collections) | Seller Centre | Built |
| [Answer what a cart holds](#answer-what-a-cart-holds) | cart-service | Built |
| [Answer an order quote](#answer-an-order-quote) | order-service | Built |

Suspending a merchant (MER-10) is not built.

## The parts

```mermaid
flowchart LR
    gw[oms-gateway] -->|user calls| st[stores-service]
    cart[cart-service] -->|cart items| st
    order[order-service] -->|order quote| st
    st --- db[(Postgres: store)]
    st -->|reads import files| s3[(S3)]
    browser[browser] -->|uploads the import file| s3
    st -->|ProductCreated, ProductUpdated, MerchantMemberChanged| kafka[Kafka]
    kafka --> inv[inventory-service]
    kafka -->|members only| ord[order-service]
```

## The data

| Table | One row is | What keeps it correct |
|---|---|---|
| `merchants` | One merchant, with its code | Unique code |
| `merchant_registration_counters` | How many merchants one account has registered | At most 5, checked in the statement that counts |
| `merchant_members` | One person in one merchant: owner, manager or staff | One row per merchant and person; at most one active owner per merchant; a version that rises with every change |
| `merchant_member_stores` | One store of one manager or staff member | |
| `merchant_invitations`, `merchant_invitation_stores` | One invitation; only a hash of its code is stored | Unique hash |
| `stores`, `store_addresses`, `store_configs`, `store_business_hours` | One store, its address, settings and hours per day | Unique code per merchant |
| `store_availability` | One closure of a store | |
| `store_products`, `product_skus`, `product_images` | One product, its options (SKUs) and pictures | Unique option code per store, removed options included; a version per product |
| `store_collections`, `product_collections` | A collection and its products | A product is in a collection once |
| `outbox_events` | A message to send. Always empty: the row is inserted and deleted in one transaction, and Debezium reads the insert from the database's log | |

Members, stores and options are never deleted: a member becomes `REMOVED`, a store `CLOSED`, an option gets a removal date. Rows that connect two things (a member and a store, a product and a collection) are deleted, and so are a product's picture rows when its pictures change.

## Rules every function follows

- **In the calls of the Seller Centre on a merchant or store, who may do it is checked before anything is looked up** (except the three public reads: a store, its products, a product), always in the same order: the person is an active member of the merchant (else 404 "Merchant not found"), has this store (else 404 "Store not found"), and has a role that may do it (else 403). So a
  stranger never learns which ids exist.
- **A change that a member makes in the Seller Centre** (to a store, product, collection, member or invitation) **keeps their own member row locked** until it is saved. When the owner removes a manager in the same moment, the manager's change is either completely before the removal, or refused. A wait of more than 2 s is 503
  `MEMBER_BUSY`, and nothing is saved.
- **Every query asks for the merchant and the store,** not only for the id.
- **A message is in the outbox in the same transaction** as the change. A message about a product or member is a snapshot of what the other services need, not only the change.
- **Member rows are always locked in the same order,** so that two changes never wait for each other in a circle.

| Who | May |
|---|---|
| Owner | Everything in the merchant |
| Manager | Everything in their own stores; invite, edit and remove staff of these stores |
| Staff | See their own stores; no change here |

## Register a merchant

| | |
|---|---|
| **Business function** | [MER-01](../requirements/merchants-and-members.md); BR-MER-02, BR-MER-04, BR-MER-05, BR-MER-06, BR-MER-08, BR-MER-11 |
| **Started by** | `POST /v1/store/merchants` |
| **Code** | `MerchantController` → `CreateMerchantService` → `MerchantPersistenceAdapter`, `MerchantRegistrationCounterPersistenceAdapter`, `MerchantMemberPersistenceAdapter`, `OutboxEventPersistenceAdapter` |
| **Steps** | 1. Is the code free?<br>2. Count this registration for the account, if there are fewer than 5.<br>3. Create the merchant, active at once.<br>4. Make the signed-in person its owner and write the message. |
| **Transaction** | One, 10 s. A registration that fails is not counted |
| **At the same moment** | One account registers two merchants: the second waits for the first at the counter, so 5 is never passed |
| **Repeated** | 409 `MERCHANT_CODE_TAKEN`: the first one worked |
| **Errors** | 400; 409 `MERCHANT_CODE_TAKEN`, then `MERCHANT_LIMIT_REACHED` |
| **Messages sent** | `MerchantMemberChanged` for the owner |
| **Tests** | `CreateMerchantServiceTest`, `MerchantRegistrationIT`, `MerchantLimitIT` |

The code is checked before the limit. So a person who sends the fifth registration twice reads "the code is taken", not "you have too many".

## Show merchants, stores and members

| | |
|---|---|
| **Business function** | [MER-02, MER-03](../requirements/merchants-and-members.md); BR-MER-07, BR-MER-09, BR-USR-03, BR-USR-06, BR-USR-07 |
| **Started by** | `GET /v1/store/me/memberships`; under `/v1/store/merchants/{merchantId}`: `GET` itself, `/stores`, `/members`, `/invitations` |
| **Code** | `MemberController` → `ListMyMembershipsService`, `ListMemberStoresService`; `MerchantController` → `GetMerchantService`; `MerchantMemberController` → `ListMembersService`; `InvitationController` → `ListInvitationsService` |
| **Steps** | Check the member, then read one page: 20 entries, at most 50, with a marker for the next page |
| **What each role sees** | Stores: the owner all, others their own. Members: the owner all, a manager themselves and the staff they may edit, staff nothing (403). Invitations: the owner all, a manager those they could make themselves |
| **Errors** | 400; 403; 404 |
| **Tests** | `MemberListServicesTest`, `MemberListIT`, `InvitationListIT`, `GetMerchantServiceTest` |

A member is shown by user id; names are not kept here (BR-USR-07).

## Invite a person

| | |
|---|---|
| **Business function** | [MER-04](../requirements/merchants-and-members.md); BR-MER-07, BR-MER-10 |
| **Started by** | `POST /v1/store/merchants/{merchantId}/invitations` with a role and the stores |
| **Code** | `InvitationController` → `CreateInvitationService` → `InvitationCodeGenerator`, `MerchantInvitationPersistenceAdapter` |
| **Steps** | 1. Lock the own member row and check: the owner may invite managers and staff, with any stores or none; a manager only staff, for at least one of their own stores.<br>2. Make a random code and store its hash.<br>3. Answer with the code. It is shown only this once. |
| **Repeated** | A second invitation with another code. The first one stays valid |
| **Errors** | 400; 403; 404 for a store the person does not have; 503 `MEMBER_BUSY` |
| **Tests** | `InvitationServicesTest`, `MerchantInvitationTest`, `InvitationWriteIT`, `InvitationConcurrencyIT` |

The code works for 7 days and once. Whoever has it can use it, so it is never in a web address, a log line or an error text.

## Accept an invitation

| | |
|---|---|
| **Business function** | [MER-05](../requirements/merchants-and-members.md); BR-MER-07, BR-MER-09, BR-MER-10 |
| **Started by** | `POST /v1/store/invitations/accept` with the code |
| **Code** | `InvitationAcceptController` → `AcceptInvitationService` |
| **Steps** | 1. Find and lock the invitation by the hash of the code.<br>2. Is it still open and not too old?<br>3. Could its creator still make it today? A manager who was removed or lost the store could not.<br>4. Create the member, or bring a removed one back with the role of the invitation.<br>5. Mark the invitation as accepted and write the message. |
| **Transaction** | One, 10 s |
| **At the same moment** | Two people use one code: the second waits for the invitation's lock and gets 409 `INVITATION_USED`. Accepting and revoking: the first one wins |
| **Repeated** | 409 `INVITATION_USED`, also for the person who has accepted it |
| **Errors** | 400 when the code does not have the right form; 404 unknown, revoked or too old; 409 `INVITATION_USED`, `INVITATION_INVALID` (step 3), `ALREADY_MEMBER`; 503 `MEMBER_BUSY`. A refusal writes nothing, so the invitation stays open |
| **Messages sent** | `MerchantMemberChanged` for the new member |
| **Tests** | `InvitationServicesTest`, `InvitationAcceptIT`, `InvitationAcceptRaceIT` |

## Revoke an invitation

| | |
|---|---|
| **Business function** | [MER-06](../requirements/merchants-and-members.md); BR-MER-07, BR-MER-10, BR-USR-06 |
| **Started by** | `POST /v1/store/merchants/{merchantId}/invitations/{invitationId}/revoke` |
| **Code** | `InvitationController` → `RevokeInvitationService` |
| **Steps** | Check the person before reading the invitation, lock it, set it to `REVOKED` |
| **Repeated** | 200, nothing is written |
| **Errors** | 403; 404; 409 `INVITATION_USED` when it was already accepted; 503 `MEMBER_BUSY` |
| **Tests** | `InvitationServicesTest`, `InvitationWriteIT`, `InvitationAcceptRaceIT` |

## Edit or remove a member

| | |
|---|---|
| **Business function** | [MER-07, MER-08](../requirements/merchants-and-members.md); BR-MER-07, BR-MER-10 |
| **Started by** | Under `/v1/store/merchants/{merchantId}/members/{memberId}`: `PUT` with role, stores and the version the page has read, or `POST /remove` |
| **Code** | `MerchantMemberController` → `EditMemberService` or `RemoveMemberService` → `MemberTargetLocks`, `MerchantAccessPolicy`, `MerchantMemberPersistenceAdapter` |
| **Steps** | 1. Lock the own row and the row of the other member.<br>2. Decide on the rows as they are now: may this person change that one, and give these stores?<br>3. Edit: role and stores are already the same → nothing to do. Otherwise the version must be the one the page has read.<br>4. Save, replace the stores and write the message. |
| **Transaction** | One, 10 s; a lock is waited for at most 2 s |
| **At the same moment** | Two edits: the second finds another version and gets 409 `MEMBER_CHANGED`. A removal and a change by the removed person: see *Rules* |
| **Repeated** | Edit: 200, nothing is written. Remove: 200 for the owner, 404 for a manager, who no longer sees the removed person |
| **Errors** | 400; 403 for the own row or a role that may not; 404; 409 `MEMBER_CHANGED`; 503 `MEMBER_BUSY` |
| **Messages sent** | `MerchantMemberChanged`. A removed member has no stores in it |
| **Tests** | `MemberEditServicesTest`, `MemberEditIT`, `MemberEditRaceIT` |

The other services learn of it by the message, normally within a second or two. Until then a removed member can still change stock or accept orders there ([stock.md](stock.md#follow-the-members)).

## Transfer the ownership

| | |
|---|---|
| **Business function** | [MER-09](../requirements/merchants-and-members.md); BR-MER-06, BR-MER-08, BR-MER-11 |
| **Started by** | `POST /v1/store/admin/merchants/{merchantId}/owner`, with a platform administrator's token. The gateway does not pass it on |
| **Code** | `AdminMemberController` → `AssignMerchantOwnerService` → `MemberLocks`, `MerchantMemberPersistenceAdapter` |
| **Steps** | 1. Lock the merchant, the old owner and the new one.<br>2. Remove the old owner first: the database allows only one.<br>3. Make the other person the owner, as a new member if needed. |
| **Transaction** | One, 10 s; a lock is waited for at most 2 s |
| **At the same moment** | Two transfers wait for each other at the merchant's row. A person who is not a member yet is made owner while accepting an invitation: when both run at once, the one that writes the member second is refused, the transfer with 409 `OWNER_CONFLICT`, the accept with 409 `ALREADY_MEMBER` (`INVITATION_INVALID` when the old owner made the invitation) |
| **Repeated** | 200, nothing is written |
| **Errors** | 400; 401; 403; 404; 409 `OWNER_CONFLICT`; 503 `MEMBER_BUSY` |
| **Messages sent** | `MerchantMemberChanged` for each of the two |
| **Tests** | `AssignMerchantOwnerServiceTest`, `OwnerTransferIT` |

**Repairing the copies:** when another service has lost messages about members, the administrator calls `POST /v1/store/admin/merchant-members/republish`. It sends every member again with a higher version, at most 500 members or 5 s in one call; a busy
member stops the call. The administrator repeats it with the returned cursor until `busy` is false and there is no cursor (`RepublishMemberSnapshotsService`, `RepublishIT`).

## Create a store

| | |
|---|---|
| **Business function** | [STO-01](../requirements/stores.md); BR-STO-01, BR-STO-02, BR-STO-03, BR-STO-05, BR-STO-09, BR-ORD-10 |
| **Started by** | `POST /v1/store/merchants/{merchantId}/stores` |
| **Code** | `StoreController` → `CreateStoreService` → `SellerAccessGuard`, `StorePersistenceAdapter` |
| **Steps** | 1. Only the owner.<br>2. Check the code, then put it in capitals. Check the currency.<br>3. Save the store, active at once, with address, settings and hours. |
| **Transaction** | One, 10 s |
| **At the same moment** | Two stores with one code: the unique key lets one pass |
| **Repeated** | 409 `STORE_CODE_TAKEN`: the first one worked |
| **Errors** | 400; 403; 404; 409 `STORE_CODE_TAKEN`; 503 `MEMBER_BUSY` |
| **Tests** | `CreateStoreServiceTest`, `StoreTest`, `StoreConfigTest`, `StoreCodeAndCurrencyIT` |

Code and currency never change: the code is part of every order number, and every price of the store is in this currency. No message is sent; the other services ask when they need a store.

## Show a store

| | |
|---|---|
| **Business function** | [STO-02](../requirements/stores.md), [SHOP-04](../requirements/storefront.md); BR-STO-02, BR-USR-06 |
| **Started by** | `GET /v1/store/merchants/{merchantId}/stores/{storeId}`, without sign-in |
| **Code** | `StoreController` → `GetStoreService` → `StorePersistenceAdapter` |
| **Steps** | Read the store with address, settings and hours |
| **Errors** | 404 |
| **Tests** | `GetStoreServiceTest`, `StoreControllerTest` |

The page works out "Open now" itself, from the status and the hours. Closures are not in the answer, so the page does not know them.

## Change settings and hours, close and reopen

| | |
|---|---|
| **Business function** | [STO-03, STO-04, STO-06](../requirements/stores.md); BR-STO-02 to BR-STO-09 |
| **Started by** | `PUT` under `…/stores/{storeId}`: `/configs`, `/business-hours`, `/close`, `/reopen` |
| **Code** | `StoreConfigController` → `SettingStoreConfigService`, `SettingBusinessHourService`; `StoreController` → `CloseStoreService`, `ReopenStoreService`; all → `SellerAccessGuard`, `StorePersistenceAdapter` |
| **Steps** | 1. Owner, or manager of this store.<br>2. Read the store, change it by its own rules (the currency must stay the same; every day must be there), save it. |
| **Transaction** | One, 10 s |
| **At the same moment** | Nothing compares versions. The `stores` row, with the open or closed state in it, is written whole, so the later save wins. The settings and each day's hours are rows of their own: a save of the settings and a save of the hours both survive. See *Known limits* |
| **Repeated** | Settings and hours: the same again. Closing a closed store or opening an open one is refused |
| **Errors** | 400; 403; 404; 409 `STORE_CURRENCY_FIXED`, or the store is already closed; 422 a day is missing, or the store to reopen is not closed; 503 `MEMBER_BUSY` |
| **Tests** | `SettingStoreConfigServiceTest`, `SettingBusinessHourServiceTest`, `CloseStoreServiceTest`, `ReopenStoreServiceTest`, `BusinessHourTest`, `StoreCodeAndCurrencyIT` |

A change counts from the next question on: the cart and the checkout always ask for the store as it is now.

## Add or cancel a closure

| | |
|---|---|
| **Business function** | [STO-05](../requirements/stores.md); BR-STO-04 |
| **Started by** | `POST …/stores/{storeId}/availability` and `POST …/availability/{storeAvailabilityId}/cancel` |
| **Code** | `StoreController` → `AddStoreAvailabilityService` or `CancelStoreAvailabilityService` → `StoreAvailabilityPersistenceAdapter` |
| **Steps** | 1. Owner, or manager of this store.<br>2. Save the closure with start and, if wanted, end; or mark it as cancelled. |
| **Transaction** | One, 10 s |
| **Repeated** | Adding again makes a second closure. Cancelling again is refused |
| **Errors** | 400; 403; 404; 422 already cancelled; 503 `MEMBER_BUSY` |
| **Tests** | `AddStoreAvailabilityServiceTest`, `CancelStoreAvailabilityServiceTest`, `StoreAvailabilityTest`, `StoreAvailabilityPersistenceAdapterTest` |

**When is a store open?** One place decides it, for the cart and for the checkout: `Store.openAt`. The store is active, the time is within today's hours in the store's own time zone, and no closure covers this moment. A time zone that
cannot be read counts as closed, and so does an open day without times.

## Show and search products

| | |
|---|---|
| **Business function** | [PRD-01](../requirements/products.md), [SHOP-01 to SHOP-05](../requirements/storefront.md); BR-CAT-10, BR-USR-06 |
| **Started by** | Without sign-in, under `…/stores/{storeId}/products`: `GET /search` and `GET /{productId}` |
| **Code** | `StoreProductController` → `SearchProductService` or `GetStoreProductDetailService` → `StoreProductPersistenceAdapter` |
| **Steps** | Check that merchant and store belong together, then read one page of products, or one product with its options and pictures |
| **Errors** | 400; 404 |
| **Tests** | `SearchProductServiceTest`, `GetStoreProductDetailServiceTest`, `StoreProductControllerTest` |

Removed options are left out. Products that are not on sale are in the answer too; the storefront leaves them out itself. The size of a page has no upper limit here, although this call needs no sign-in. The answer has no stock; the page asks inventory-service for it ([stock.md](stock.md#show-the-stock-of-a-product)). There is no search over all stores (open question 34).

## Create a product

| | |
|---|---|
| **Business function** | [PRD-02](../requirements/products.md); BR-CAT-02, BR-CAT-05, BR-CAT-08, BR-CAT-10 to BR-CAT-12, BR-CAT-14, BR-STO-09 |
| **Started by** | `POST …/stores/{storeId}/products` |
| **Code** | `StoreProductController` → `CreateStoreProductUseCaseService` → `SellerAccessGuard`, `StoreProductPersistenceAdapter`, `OutboxEventPersistenceAdapter` |
| **Steps** | 1. Owner, or manager of this store.<br>2. Check the product and its options; every price must be in the store's currency.<br>3. Is an option code already used in this store?<br>4. Save the product and write the message. |
| **Transaction** | One, 10 s |
| **At the same moment** | Two products with one option code: the unique key lets one pass, the other gets 409 |
| **Repeated** | 409: the option codes are in use, by the first one |
| **Errors** | 400; 403; 404; 409; 503 `MEMBER_BUSY` |
| **Messages sent** | `ProductCreated` with version 0 |
| **Tests** | `CreateStoreProductUseCaseServiceTest`, `StoreProductTest`, `StoreProductPersistenceAdapterTest`, `ProductCreatedEventJsonTest`, `OutboxEventHelperTest` |

What happens next, step by step: [product-created.md](../flows/product-created.md). Until inventory-service has read the message, the new product has no stock row and cannot be bought.

## Change a product

| | |
|---|---|
| **Business function** | [PRD-03](../requirements/products.md); BR-CAT-01, BR-CAT-07 to BR-CAT-12, BR-CAT-14, BR-INV-08, BR-INV-09 |
| **Started by** | `PUT …/stores/{storeId}/products/{productId}` with the whole product and the version the page has read |
| **Code** | `StoreProductController` → `UpdateStoreProductService` → `StoreProductPersistenceAdapter`, `OutboxEventPersistenceAdapter` |
| **Steps** | 1. Owner, or manager of this store.<br>2. Compare the sent product with the stored one: what is new, changed, removed?<br>3. Nothing is different: answer, write nothing.<br>4. Raise the version, only if it is still the one the page has read. This locks the product.<br>5. Are the codes of new options free?<br>6. Save the changes and write the message with the new version. |
| **Transaction** | One, 10 s |
| **At the same moment** | Two people change one product: the second gets 409 and loads it again. Nothing is overwritten silently |
| **Repeated** | After a lost answer: 200, nothing is written |
| **Errors** | 400; 403; 404; 409 (the version, or an option code in use); 422; 503 `MEMBER_BUSY` |
| **Messages sent** | `ProductUpdated` with the whole product and its version |
| **Tests** | `UpdateStoreProductServiceTest`, `StoreProductReplaceTest`, `StoreProductUpdatePersistenceTest`, `ProductUpdatedOutboxEventTest` |

A removed option stays in the table with a removal date, and its code stays reserved in the store: old orders and the stock history still name it. The way of the message: [product-updated.md](../flows/product-updated.md).

## Import products from Excel

| | |
|---|---|
| **Business function** | [PRD-04](../requirements/products.md); BR-CAT-13, BR-CAT-16, BR-CAT-17, BR-STO-09 |
| **Started by** | `POST …/products/import-uploads`, then the upload from the browser to S3, then `POST …/products/import` with the file name |
| **Code** | `StoreProductController` → `CreateImportUploadService` → `S3ImportUploadSigner`; → `ImportProductService` → `ProductExcelReader`, `StoreProductImportHandler` |
| **Steps** | 1. Give the browser an address where it may upload exactly one file of this size, for 15 minutes.<br>2. The browser sends the file to S3, not through our services.<br>3. Import: check the person, and that this store has no other import running.<br>4. Wait for a free place, at most 40 s.<br>5. Read the file, with limits on size and rows.<br>6. Check every row.<br>7. Save all products and their messages. |
| **Transaction** | Only step 7: one for the whole file, 30 s. All products are saved, or none |
| **At the same moment** | Two imports for one store: 409. Two instances do not know of each other; there the unique option code stops the second. The person is checked again in step 7: somebody who was removed while the file was read saves nothing |
| **Repeated** | 200 with `FAILED`: the option codes are in use. Nothing is saved twice |
| **Errors** | 400; 403; 404; 409; 422; 503 when no place is free, or `MEMBER_BUSY`. **A row that breaks a rule is 200 with the status `FAILED`** and the reason; a file that cannot be read is 400 or 422 |
| **Messages sent** | `ProductCreated` for each product |
| **Tests** | `CreateImportUploadServiceTest`, `S3ImportUploadSignerTest`, `ImportProductServiceTest`, `ProductExcelReaderTest`, `StoreProductImportHandlerTest`, `ProductImportLimitsTest` |

The places protect the server: one import needs much memory and holds a database connection. S3 deletes an uploaded file after 7 days.

## Group products in collections

| | |
|---|---|
| **Business function** | [PRD-05](../requirements/products.md); BR-CAT-06, BR-CAT-15 |
| **Started by** | Under `…/stores/{storeId}/collections`: `GET`, `POST`, and for one of them `GET`, `GET /products`, `POST /add-products`, `POST /remove-products` |
| **Code** | `StoreCollectionController` → `CreateStoreCollectionService`, `AddProductCollectionService`, `RemoveProductFromCollectionService`, `GetListStoreCollectionService`, `GetStoreCollectionService`, `GetCollectionProductsService` → `StoreCollectionPersistenceAdapter` |
| **Steps** | 1. Reading: every member of the store. Changing: owner, or manager of the store.<br>2. A product to add must be of this store.<br>3. Add or remove all of them in one statement. |
| **Transaction** | One, 10 s |
| **At the same moment** | Two people add the same product: it is in the collection once |
| **Repeated** | Adding or removing again changes nothing, 200. Creating again makes a second collection |
| **Errors** | 400; 403; 404; 409 when a lock fails; 422 for an empty list on add or remove; 503 `MEMBER_BUSY` |
| **Tests** | `CreateStoreCollectionServiceTest`, `AddProductCollectionServiceTest`, `RemoveProductFromCollectionServiceTest`, `StoreCollectionTest`, `StoreCollectionPersistenceAdapterTest` |

No message is sent: no other service knows collections, and customers do not see them.

## Answer what a cart holds

| | |
|---|---|
| **Business function** | [CART-02](../requirements/cart.md); BR-CRT-03, BR-STO-04 |
| **Started by** | `POST /internal/v1/store/cart-items`, by cart-service only |
| **Code** | `CartItemsInternalController` → `GetCartItemsService` → `LimitedReads`, four persistence adapters |
| **Steps** | 1. Wait for one of 4 places, at most 0.2 s.<br>2. Read stores, merchants, closures and options in four queries, whatever the size of the cart (up to 10 stores and 100 options).<br>3. Answer the facts: name, price, picture, status, open or not. cart-service decides what they mean. |
| **Transaction** | One, read only, 2 s |
| **Errors** | 400; 401 or 403 for another caller; 503 `CART_ITEMS_BUSY` when no place is free; 500 when the database is too slow. An unknown store or option is not an error: `found: false` |
| **Tests** | `GetCartItemsServiceTest`, `CartItemsInternalControllerTest`, `InternalAccessSliceTest`, `CartItemsIT` |

## Answer an order quote

| | |
|---|---|
| **Business function** | [CHK-02, CHK-03](../requirements/checkout.md); BR-STO-02, BR-STO-04 |
| **Started by** | `POST /internal/v1/store/merchants/{merchantId}/stores/{storeId}/order-quote`, by order-service (and by `ops` for support) |
| **Code** | `OrderQuoteInternalController` → `GetOrderQuoteService` → `LimitedReads`, four persistence adapters |
| **Steps** | 1. Wait for one of 2 places, at most 0.4 s.<br>2. Read the store, its status and its merchant's status, whether it is open, its settings and the options with their prices.<br>3. Answer the facts. order-service applies the rules ([orders.md](orders.md)). |
| **Transaction** | One, read only, 2 s |
| **At the same moment** | The answer promises nothing. A price that changes a second later does not change the order |
| **Errors** | 400; 401 or 403; 404; 503 `ORDER_QUOTE_BUSY` when no place is free; 500 when the database is too slow |
| **Tests** | `GetOrderQuoteServiceTest`, `OrderQuoteInternalControllerTest`, `OrderQuoteRequestTest`, `StoreOpenAtTest` |

**Why there are places:** the service has 12 database connections. Imports take at most 4 by default, cart pages 4, order quotes 2. So at least 2 are left for the sellers and the storefront, however many carts are open.

## When something else is down

| What | What happens |
|---|---|
| S3 | No import. Everything else works |
| Kafka or Debezium | Changes are saved; the messages go out later. Until then new products cannot be bought, and changed members keep their old access in the other services |
| inventory-service, order-service, cart-service | Nothing changes here |
| Keycloak | People who are signed in get 503 within 5 minutes ([sign-in-and-gateway.md](sign-in-and-gateway.md)). The storefront's reads go on |
| stores-service itself | No shop or product page can be shown. The cart shows the saved names and prices and says that they are not current; adding and ordering are refused with 503. The calls for stock and for a store's orders still work, from the copies of the members |

## Settings that matter

All of them with their reasons are in stores-service's `application.yaml`.

| Setting | Default | Meaning |
|---|---|---|
| `app.security.internal-access` | in the file | Which service may call which internal address. A new caller is added here first |
| `CART_ITEMS_PERMITS`, `ORDER_QUOTE_PERMITS` | 4, 2 | The places above; these are also the highest values |
| `IMPORT_MAX_BYTES`, `IMPORT_MAX_PRODUCTS`, `IMPORT_MAX_SKUS`, `IMPORT_MAX_IMAGES` | 5 MB, 1,000, 10,000, 20,000 | Limits of one import |
| `IMPORT_MAX_PERMITS` | 4 | The most imports at one time; fewer when the server has little memory. `IMPORT_PERMITS` above 0 sets the number directly |

## Known limits

- **Two people change one store in the same moment:** nothing compares versions. A person who saves the settings or the hours can undo a "Close store" or "Reopen store" that ran in the same second. Of two saves of the settings the later one wins.
- **The server does not check opening hours.** Opening after closing is saved, and the store is then never open on that day. Only the page checks it.
- Name, address, email and phone of a store cannot be changed.
- The time zone is not checked (open question 64). A closure whose end is before its start is saved and never counts.
- There is no call that lists closures.
- Rows of an import file that name an unknown product are left out without telling the seller; only the log says it.
- Nobody can suspend a merchant (Q35).
- There is no public product catalog over all stores (open question 34).
- Closing a store tells nobody. The other services ask each time, so this is no problem today.
- A lost product message has no repair tool (open question 40). For members there is one, see [Transfer the ownership](#transfer-the-ownership).
- Nothing raises an alarm (open question 70).
