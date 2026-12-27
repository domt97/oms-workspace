# Merchants and members

A merchant is a business that sells on the marketplace, with one or more stores. People work for it as owner, manager or staff. One person can work for several
merchants, with one role in each.

| Id | Function | State |
|---|---|---|
| MER-01 | Register a merchant | Built |
| MER-02 | See my merchants | Built |
| MER-03 | See the members | Built |
| MER-04 | Invite a person | Built |
| MER-05 | Accept an invitation | Built |
| MER-06 | Revoke an invitation | Built |
| MER-07 | Edit a member | Built |
| MER-08 | Remove a member | Built |
| MER-09 | Transfer the ownership | Built, no page |
| MER-10 | Suspend a merchant | Not built |

**What each role may do** (BR-USR-06, BR-MER-07)

| | Owner | Manager | Staff |
|---|---|---|---|
| Stores | All | The assigned ones | The assigned ones |
| Create a store | Yes | No | No |
| Store settings, hours, closing, products, stock changes | Yes | Yes | No, only look |
| Orders | Yes | Yes | Yes |
| Invite, edit and remove managers | Yes | No | No |
| Invite, edit and remove staff | Yes | Yes, when the person has at least one store and all of them are also the manager's | No |

Nobody changes their own role or the owner's. A manager or staff member has at most 100 stores.

---

## MER-01 Register a merchant

**User story:** As a business owner, I want to register my business myself, so that I can start selling without waiting for anybody.

| | |
|---|---|
| **Who** | Any signed-in person |
| **Where** | Seller Centre → "Your merchants" → "Register a merchant" |
| **Before** | The person has registered fewer than 5 merchants |
| **After** | The merchant exists and is active at once. The person is its owner |

**Main flow**
1. The person types a merchant code and the business name.
2. The person presses **Register**.
3. The page of the new merchant opens, without stores.

**Other flows**

| Case | What happens |
|---|---|
| The code has other characters | "Use letters (A–Z) and digits only: no spaces, symbols or accents." The button is off |
| The code is taken | "Merchant code already exists" |
| The person has registered 5 merchants | "You can register at most 5 merchants" |
| No clear answer | "Look for the merchant in the list above before you register again" |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Merchant code | Yes | 1 to 50 letters or digits. Small letters become capitals. Unique on the marketplace |
| Business name | Yes | At most 255 characters |

**Rules:** BR-MER-02, BR-MER-04, BR-MER-05, BR-MER-06, BR-MER-08, BR-MER-11

**Acceptance criteria**
1. Given a signed-in person, when they register "TEAHOUSE", then the merchant is active and they are its owner.
2. Given the code TEAHOUSE exists, when somebody registers "teahouse", then it is refused.
3. Given a person who registered 5 merchants, when they register a sixth, then it is refused. Being invited to more merchants still works.

**Open points**
- One person can create several accounts and so register more than 5 (open question 33).
- Should somebody check a new merchant before it sells? (Q37)

---

## MER-02 See my merchants

**User story:** As a person who works for merchants, I want to see them with my role, so that I open the right one.

| | |
|---|---|
| **Who** | Any signed-in person |
| **Where** | Seller Centre → "Your merchants" |
| **After** | Nothing changes |

**Main flow**
1. The page lists the merchants with name and role.
2. "Open" leads to the merchant with its stores: code, name and status of each store. A manager or staff member sees only the assigned stores.
3. A person with exactly one merchant gets there directly after signing in.

**Other flows**

| Case | What happens |
|---|---|
| No merchant | "You are not a member of any merchant yet. Accept an invitation, or register your business below." |
| A member without stores | "You have no stores here yet. The owner gives them to you." |
| An owner without stores | "No stores yet." with "Create your first store" |
| The person is not a member of the opened merchant | "Could not open the merchant" and "Merchant not found", with "Choose another merchant" |
| The list cannot be read | "Could not load your merchants" with "Try again" |

**Rules:** BR-MER-09, BR-USR-03, BR-USR-06

**Acceptance criteria**
1. Given a person who is owner of one merchant and staff of another, then both are listed with the right role.
2. Given staff with 2 of 5 stores, when they open the merchant, then they see these 2.
3. Given a person who is not a member, then they see nothing of the merchant's stores.

---

## MER-03 See the members

**User story:** As an owner or manager, I want to see who works for the merchant and where, so that I can keep the access right.

| | |
|---|---|
| **Who** | The owner sees everybody. A manager sees themselves and the staff they may handle. Staff see nobody |
| **Where** | Seller Centre → merchant → Members |
| **After** | Nothing changes |

**Fields shown:** user ID, "You" for the own row, role, stores ("All stores" for the owner, "No store yet", or up to 5 names "and 3 more").

The page has no names: "People are shown by user ID, there are no names yet. Everybody finds their own under “Your account”."

**Other flows**

| Case | What happens |
|---|---|
| The list cannot be read | "Could not load the list" with "Try again" |
| Staff open the page by its link | "Your role does not allow this. Ask the owner of the merchant." |

**Rules:** BR-USR-06, BR-USR-07, BR-MER-07

**Acceptance criteria**
1. Given a manager of stores A and B, and staff of stores B and C, then the manager does not see this staff member.
2. Given staff, then the menu has no "Members".

---

## MER-04 Invite a person

**User story:** As an owner or manager, I want to invite a colleague with a role and stores, so that they get exactly the access they need.

| | |
|---|---|
| **Who** | Owner: manager or staff. Manager: staff only, for their own stores |
| **Where** | Members → "Invitations" → "Invite someone" |
| **After** | An invitation code exists. It works once, for 7 days |

**Main flow**
1. The user chooses the role and the stores.
2. The user presses **Create an invitation code**.
3. The code is shown once: "Copy the code now: it is not shown again. Give it only to the person you invite, whoever has it can use it once."
4. The user copies it, presses **Done, hide it**, and gives it to the colleague outside the system.

**Other flows**

| Case | What happens |
|---|---|
| A manager chooses no store | "Choose at least one store." |
| The owner chooses no store | It works: "Without a store they can sign in, but see nothing of this merchant’s stores." |
| More than 100 stores | "Choose at most 100 stores." |
| A code is still shown | A second one cannot be created: "First copy and hide the code above." |
| No clear answer | "No clear answer from the server. If a new invitation is in the list below, nobody has its code: revoke it, then invite again." |

**Fields:** role ("Staff" or "Manager"); stores, 0 to 100 for the owner, 1 to 100 for a manager.

**Rules:** BR-MER-07, BR-MER-10

**Acceptance criteria**
1. Given a manager, then the role "Manager" cannot be chosen and only their own stores are offered.
2. Given a created code, when the page is loaded again, then the code is not shown any more.
3. Given an invitation, then the list shows when it was made, by whom, role, stores, state and until when it is valid.

**Open points**
- The system sends no email or message. The user passes on the code.

---

## MER-05 Accept an invitation

**User story:** As an invited person, I want to type my code, so that I can start working for the merchant.

| | |
|---|---|
| **Who** | Any signed-in person who has the code |
| **Where** | Seller Centre → "Your merchants" → "Accept an invitation" |
| **Before** | The code was not used, not revoked, and is not older than 7 days |
| **After** | The person is a member with the role and stores of the invitation |

**Main flow**
1. The person pastes the code and presses **Join the merchant**.
2. The page of the merchant opens.

**Other flows**

| Case | What happens |
|---|---|
| The text is not a code | "A code has 43 letters, digits, “-” or “_”. Copy the whole code." |
| Unknown, revoked or too old | "This invitation is unknown, revoked or older than 7 days. Ask for a new one." |
| Already used by somebody else | "This invitation has already been used. If that was you, the merchant is in your list." |
| The person already works for this merchant | "You already work for this merchant. The invitation was not used." |
| The inviting person may no longer give this access | "The person who invited you may no longer give this access. Ask for a new invitation." |
| No clear answer | "No clear answer from the server. Look at your merchants; if the new one is not there, you can safely try again." |

**Rules:** BR-MER-07, BR-MER-09, BR-MER-10

**Acceptance criteria**
1. Given a valid code for staff of store A, when it is accepted, then the person sees store A and no other store.
2. Given a used code, when a second person types it, then they get no access.
3. Given an invitation of a manager who was removed meanwhile, then it is refused.
4. Given a code that is 8 days old, then it is refused.

---

## MER-06 Revoke an invitation

**User story:** As an owner or manager, I want to stop an invitation, so that a lost or wrong code cannot be used.

| | |
|---|---|
| **Who** | Owner: every invitation. Manager: staff invitations for their own stores, also those of the owner |
| **Where** | Members → "Invitations" → "Revoke" |
| **Before** | The state is "Waiting" |
| **After** | The state is "Revoked" and the code does not work any more |

**Main flow**
1. The user presses **Revoke** and confirms "Revoke this invitation? Its code stops working."
2. The list shows "Revoked".

**Other flows**

| Case | What happens |
|---|---|
| Accepted a moment before | "This invitation was already accepted: the person is a member now. Remove them under Members if needed." |
| No clear answer | "No clear answer from the server. You can safely try again." |

**States of an invitation:** "Waiting", "Accepted", "Revoked", "Expired" (after 7 days).

**Rules:** BR-MER-07, BR-MER-10, BR-USR-06

**Acceptance criteria**
1. Given a revoked invitation, when its code is typed, then it is refused.
2. Given an accepted invitation, then it has no "Revoke".

---

## MER-07 Edit a member

**User story:** As an owner or manager, I want to change a colleague's role or stores, so that the access follows the work.

| | |
|---|---|
| **Who** | Owner: every manager and staff member. Manager: staff with at least one store, all of them among the manager's own |
| **Where** | Members → "Edit" |
| **After** | The person has the new role and stores. In orders and stock it can take a moment until the change counts |

**Main flow**
1. The user presses **Edit**, changes the role or the stores, and presses **Save**.
2. The page shows "The member was saved."

**Other flows**

| Case | What happens |
|---|---|
| Somebody else changed the member meanwhile | "Someone else changed this member meanwhile. Your changes were not saved." The user loads the latest version |
| The member was changed after a try without a clear answer | "This member has changed, perhaps by your earlier try. Check the latest version." |
| The member was removed meanwhile | "The member you were editing is no longer in your list." |
| No store, or more than 100 | As in MER-04 |
| No clear answer | "No clear answer from the server. You can safely try again." |

**Rules:** BR-MER-07, BR-MER-10

**Acceptance criteria**
1. Given staff of store A, when the owner gives them store B instead, then they see B and no longer A.
2. Given a manager, then they cannot make a staff member a manager.
3. Given two people who edit the same member, then the second one is told and overwrites nothing.
4. Given the own row or the owner's, then there is no "Edit" and no "Remove".

---

## MER-08 Remove a member

**User story:** As an owner or manager, I want to remove a person who left, so that they no longer see our orders and stock.

| | |
|---|---|
| **Who** | The same as MER-07 |
| **Where** | Members → "Remove" |
| **After** | The person has no access to the merchant. The account and their shopping stay |

**Main flow**
1. The user presses **Remove** and confirms, for example "Remove this staff from the merchant? They lose access to all its stores."
2. The page shows "The member was removed."

**Other flows**

| Case | What happens |
|---|---|
| Somebody else removed the person already | "This person is no longer in your list of members." |
| No clear answer | "Could not remove the member": "No clear answer from the server. You can safely try again." |

**Rules:** BR-MER-07

**Acceptance criteria**
1. Given a removed person, when they open the merchant, then they see "Merchant not found" and nothing of its stores.
2. Given a removed person, when they are invited again and accept, then they are a member again.
3. *Once placing orders is on:* given an order the person accepted before, then the stored data still say who accepted it. No page shows it.

---

## MER-09 Transfer the ownership

**User story:** As a merchant that changes hands, we want the platform to make another person the owner, so that the business can go on.

| | |
|---|---|
| **Who** | Only a platform administrator |
| **Where** | **No page.** It is done with a technical call |
| **After** | The merchant has exactly one owner, the new one. The old owner is no longer a member |

**Main flow**
1. The administrator names the merchant and the new owner's user ID.
2. The new person is the owner. The old owner can be invited again by the new one.

**Other flows**

| Case | What happens |
|---|---|
| The merchant has no owner | The person becomes the owner |
| The person is already a manager or staff of this merchant | They become the owner and are a manager or staff no longer |
| The merchant does not exist | It is refused |

A transfer neither uses nor frees one of the 5 places of MER-01.

**Rules:** BR-MER-06, BR-MER-08, BR-MER-11

**Acceptance criteria**
1. Given a transfer, then the old owner has no access and the new one has all stores.
2. Given the person is already the owner, when it is repeated, then nothing changes.

---

## MER-10 Suspend a merchant

**User story:** As the marketplace, we want to stop a merchant that breaks the rules, so that customers are protected.

**State:** not built: nobody can suspend a merchant yet. What happens to a suspended merchant is partly built.

**Decided so far**
- Only a platform administrator suspends and activates again.
- A suspended merchant gets no new orders. Its stores show "This shop is not taking orders" in the cart.
- Orders already placed are finished.

**Built so far:** the merchant's page shows "Suspended", and the cart and placing an order refuse its stores. The public pages of its stores and products do not show it yet.

**Rules:** BR-MER-05, BR-MER-06

**Open points**
- May a suspended merchant still sign in, see its data and get paid? (rule BR-MER-05, Q35)
