# Customer profile

The name and phone number of the person who usually receives the orders. The profile saves typing at the checkout. It is not needed for browsing or for the cart.

| Id | Function | State |
|---|---|---|
| PROF-01 | Save name and phone number | Built |
| PROF-02 | Delete the profile | Built |

---

## PROF-01 Save name and phone number

**User story:** As a customer, I want to save my name and phone number, so that I do not type them for each order.

| | |
|---|---|
| **Who** | The signed-in customer, only their own profile |
| **Where** | Storefront → account page → "Your details"; also right after signing in, as long as there is no profile |
| **Before** | The customer is signed in |
| **After** | The profile is saved and fills in the recipient at the checkout (CHK-01) |

**Main flow**
1. The customer types name and phone number and presses **Save**.
2. The page shows "Saved."
3. At the next checkout both are filled in and can be changed there (CHK-01).

**Right after signing in**
1. A customer without a profile sees "Who receives your orders?" with the same form.
2. After saving, or with "Not now", the page they wanted opens.

**Other flows**

| Case | What happens |
|---|---|
| The name is only spaces, too long, or has a character that cannot be stored | "Enter your name.", "Use at most 255 characters.", or "The name has a character that cannot be saved." |
| The phone number is not valid | "Enter a phone number, e.g. 0901 234 567, or with the country code: +84…" |
| The profile was changed on another device meanwhile | The saved one is shown beside the typed one. The customer chooses "Use the saved ones" or "Save mine" |
| It was changed on another device, but cannot be read now | "Your details were changed somewhere else, and could not be read. What you typed is not saved." with "Read again" |
| The profile was deleted on another device | "Your details were deleted somewhere else. Save to create them again." |
| Another person signed in in the same browser | "Someone else has signed in in this browser. Nothing was saved." |
| The sign-in had ended, the service is busy, or the page was open too long | "You were not signed in any more.", "The service is busy." or "The page is out of date.", each with "Nothing was saved." |
| No clear answer | "It is not known whether it was saved. Save again: that is safe." |
| The profile cannot be read | "Could not load your details" with "Try again" |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Name | Yes | At most 255 characters |
| Phone number | Yes | A number of Vietnam (0901 234 567), or of another country with its code (+65…). Spaces, dots, hyphens and brackets are allowed |

The number is not checked by a message or call. The page says so.

**Privacy:** name and phone number are personal data. No merchant can read the profile. They must not appear in technical logs; the database's own logs can still hold them (open question 71).

**Rules:** BR-USR-15, BR-USR-07

**Acceptance criteria**
1. Given no profile, when name and phone are saved, then they are there after signing in on another device.
2. Given the number typed as 0901.234.567 or +84 901 234 567, then both are saved as the same number and shown as 0901 234 567.
3. Given an invalid number, then "Save" is off.
4. Given two devices with the same profile open, when both save different names, then the second one is asked and nothing is overwritten silently.
5. Given a customer who presses "Not now", then they can add items to the cart.

---

## PROF-02 Delete the profile

**User story:** As a customer, I want to delete my name and phone number, so that the marketplace does not keep them.

| | |
|---|---|
| **Who** | The signed-in customer |
| **Where** | Storefront → account page → "Your details" → "Delete…" |
| **Before** | A profile exists |
| **After** | Name and phone number are deleted. The sign-in, the cart and the work for merchants stay |

**Main flow**
1. The customer presses **Delete…**. The page explains: "Deletes your name and phone number here. Your sign-in stays, and so do your cart and your work for shops."
2. The customer presses **Yes, delete my details**, or **Cancel**.
3. The page shows "Your details are deleted. You are still signed in; your cart and your work for shops are not affected."

**Other flows**

| Case | What happens |
|---|---|
| No clear answer | "It is not known whether it was deleted. Delete again: that is safe." |
| Already deleted on another device | It counts as deleted |
| Another person signed in, the sign-in had ended, the service is busy, or the page was open too long | The texts of PROF-01, with "Nothing was deleted." |

**Rules:** BR-USR-18

**Acceptance criteria**
1. Given a deleted profile, when the checkout opens, then name and phone are empty.
2. Given a deleted profile, then the person is still signed in and is still a member of their merchants.
3. *Once placing orders is on:* given an order placed before, then it keeps its own name, phone and address.

**Open points**
- Decided but not built: the cart is deleted together with the profile. It comes before real orders are opened (milestone M6, [ADR 0011](../adr/0011-cart-service.md)); the text of the page changes with it.
