# Customer profile

`customer-service` keeps one small record per customer: a name and a phone number. How to read a function: [README.md](README.md). Decision:
[ADR 0010](../adr/0010-customer-accounts.md). Its place among the other services, and the races one by one: [customer-accounts.md](../flows/customer-accounts.md). Fields and error codes:
[integration.md](../integration.md).

| Function | Started by | State |
|---|---|---|
| [Show the profile](#show-the-profile) | Account page, checkout page, after signing in | Built |
| [Save the profile](#save-the-profile) | Account page, after signing in | Built |
| [Delete the profile](#delete-the-profile) | Account page | Built |

The service calls no other service, sends and reads no messages, and has no job.

## The data

| Table | One row is | What keeps it correct |
|---|---|---|
| `customers` | One customer's name and phone number | The customer id is the primary key: one profile per customer. The phone number is stored in the international form, for example `+84901234567` |

**Name:** 1 to 255 characters, not only spaces, without characters that cannot be stored, and kept exactly as sent. It is never trimmed, so a repeated save matches. **Phone number:** `+` and 8 to 15 digits, the first one not 0. The page turns a number of Vietnam
into this form; a number of another country is typed with its code.

Each row has a **`revision`**: a random value that is new after every change. The page sends back the one it has read. When it is no longer the stored one, somebody else has saved in between.

## Rules every function follows

- **The customer comes from the token.** No call names a customer, so nobody can ask for the profile of another person. Merchants cannot read it at all.
- **The page's user must be the signed-in user.** Saving and deleting carry `X-Expected-User`; a different one is refused with `SIGNED_IN_USER_CHANGED`, a missing or malformed one with 400. So an old tab never writes into the profile of the person who signed in after it.
- **Name and phone number are in no log line, error answer or metric** (BR-USR-15), and no answer may be kept by a cache. Log levels and other settings keep it so and must not be changed: customer-service's `CLAUDE.md`, *Personal data never reaches a
  log*; tests `PersonalDataLogIT`, `RedactionTest`, `ApplicationConfigTest`.
- **The body of a save is JSON of at most 4 KB,** checked before the sign-in: 415 or 413.
- **Every call may be repeated safely.** A busy or lost database is answered with 503 `CUSTOMER_BUSY`: after 3 s without a connection, or 5 s in a transaction. The write may have been saved all the same. When the network to the
  database is gone in the middle of a call, it ends after 30 s. Any other failure of the database is 500.

## Show the profile

| | |
|---|---|
| **Business function** | [PROF-01](../requirements/customer-profile.md); BR-USR-15 |
| **Started by** | `GET /v1/customer/me` |
| **Code** | `CustomerProfileController` → `GetProfileService` → `CustomerProfilePersistenceAdapter` |
| **Steps** | Read the row of this customer |
| **Transaction** | One, read only, 5 s |
| **At the same moment** | Another person has signed in in this browser: the `customerId` in the answer is not the user of the page, and the page shows nothing of it |
| **Errors** | 401; 403 the token's user is not a UUID; 404 there is no profile, which is normal; 503 |
| **Tests** | `ProfileServicesTest`, `CustomerProfileSliceTest`, `ProfileIT` |

## Save the profile

| | |
|---|---|
| **Business function** | [PROF-01](../requirements/customer-profile.md); BR-USR-07, BR-USR-15 |
| **Started by** | `PUT /v1/customer/me` with name, phone number, and the `revision` the page has read (none for a new profile) |
| **Code** | `CustomerProfileController` → `ProfileRestMapper` → `SaveProfileService` → `CustomerProfilePersistenceAdapter` |
| **Steps** | 1. Check name and phone number, and report every wrong field at once.<br>2. Compare the page's user with the signed-in user.<br>3. Read the stored profile.<br>4. There is none: create it.<br>5. It already says the same: answer it, write nothing.<br>6. It says something else: write only when the `revision` is still the stored one.<br>7. The write finds that another one came first: run steps 3 to 6 once more, then give up with 409 `PROFILE_CHANGED`. |
| **Transaction** | One, 5 s, read committed: the second reading must see the other write. No row is locked before the write |
| **At the same moment** | Two devices save different names: the first one is stored. The second finds another `revision` and gets 409, and the page shows both. Two devices create the profile: the primary key lets one win, and the other is compared with it as in step 5 and 6. A profile is created while it is being deleted: 409 `PROFILE_CHANGED`; sent again after the delete, it is created |
| **Repeated** | The same content again is 200 and changes nothing, so a call whose answer was lost can be sent again |
| **Errors** | 400 with every wrong field (also for a missing or malformed `X-Expected-User`, or a body that is not the expected JSON); 401; 403; 404 the profile was deleted meanwhile; 409 `PROFILE_CHANGED` or `SIGNED_IN_USER_CHANGED`; 413; 415; 503 |
| **Tests** | `ProfileValuesTest`, `ProfileServicesTest`, `CustomerProfileSliceTest`, `ProfileIT` |

*Example: Lan has the page open on her phone and on her laptop. On the phone she saves a new number. On the laptop she corrects her name and presses "Save". The laptop still has the old `revision`, so nothing
is overwritten: she sees the number from the phone beside her own text and chooses. "Save mine" saves the whole form, so also the old number, unless she corrects it first.*

## Delete the profile

| | |
|---|---|
| **Business function** | [PROF-02](../requirements/customer-profile.md); BR-USR-18 |
| **Started by** | `DELETE /v1/customer/me` |
| **Code** | `CustomerProfileController` → `ProfileRestMapper` → `DeleteProfileService` → `CustomerProfilePersistenceAdapter` |
| **Steps** | Compare the page's user with the signed-in user, then delete the row for good |
| **Transaction** | One, 5 s |
| **At the same moment** | Deleting needs no `revision`: it also removes a change that was saved a moment before. A device that had read the profile saves its change after the delete: 404, the profile does not come back. A form that never saw a profile creates a new one |
| **Repeated** | 204 again |
| **Errors** | 400 `X-Expected-User` is missing or not a UUID; 401; 403; 409 `SIGNED_IN_USER_CHANGED`; 503 |
| **Tests** | `ProfileServicesTest`, `CustomerProfileSliceTest`, `ProfileIT` |

The sign-in, the cart and the work for merchants stay.

## When something else is down

| What | What happens |
|---|---|
| customer-service or its database | The account page says that it could not load the details. Signing in goes on without the form for a new customer; name and phone number at the checkout stay empty. The cart and the shops work |
| Keycloak | The service goes on checking tokens with the keys it has loaded, for about an hour. A service that starts during the outage answers 503 `AUTH_UNAVAILABLE`; so does a running one when the outage lasts longer than that. People who are signed in get 503 from the gateway within 5 minutes ([sign-in-and-gateway.md](sign-in-and-gateway.md)) |

## Settings that matter

- `OMS_SECURITY_ISSUER_URI`, `OMS_SECURITY_JWK_SET_URI`: without them the service does not start.
- `DB_URL` (with `currentSchema=customer`), `DB_USER`, `DB_PASSWORD`: the default is a local Postgres, so set them everywhere else.
- Health and metrics are on port 9098 without a sign-in: keep it off the public network.

There is no switch.

## Known limits

- Deleting the profile does not delete the cart yet (BR-USR-18); it comes before real orders open ([ADR 0011](../adr/0011-cart-service.md), M6).
- The phone number is not checked by a message or a call (BR-USR-15).
- The database's own logs can still hold a name or a number (open question 71).
- order-service has the same rule for the name of the recipient. A change of one must be made in the other too.
- Nothing raises an alarm (open question 70).
