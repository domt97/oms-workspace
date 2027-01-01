# Accounts

One account per person, for buying and for working at a merchant. It is used in the storefront and in the Seller Centre with one sign-in. An account alone gives
no access to any merchant (area "Merchants and members").

| Id | Function | State |
|---|---|---|
| ACC-01 | Sign up | Built |
| ACC-02 | Sign in | Built |
| ACC-03 | Stay signed in | Built |
| ACC-04 | Sign out | Built |
| ACC-05 | Sign out everywhere | Built |
| ACC-06 | Change the password | Built |
| ACC-07 | Forgot password | Not built |
| ACC-08 | Confirm an email address | Not built |
| ACC-09 | Close the account | Not built |

**Rules for every username and password**

| What | Rule | Id |
|---|---|---|
| Username | 3 to 64 characters: a–z, 0–9, dot, underscore, hyphen; at least one letter; not starting with `service-account-` | BR-USR-08 |
| Password | 12 to 128 characters; not the username; not a common password; not one of the last 3. No special characters are required | BR-USR-09 |

**On every form of this area:** when the page was open too long, it says "The page is out of date. Reload it and try again." When nobody can say whether the person is
signed in, the page says "Cannot check whether you are signed in" with "Try again".

**In the Seller Centre**, signing out, signing out everywhere and changing the password first ask for a confirmation when a stock change has no answer yet.

---

## ACC-01 Sign up

**User story:** As a new customer or employee, I want to create an account with a username and a password, so that I can order or work for a merchant.

| | |
|---|---|
| **Who** | Anyone |
| **Where** | Storefront or Seller Centre → sign-in page → "Create one" |
| **Before** | Nobody has this username |
| **After** | The account exists and the person is signed in |

**Main flow**
1. The person types a username, a password, and the password again.
2. The page checks each field while typing.
3. The person presses **Create account**.
4. The account is created, and the person is signed in at once.
5. In the storefront, the page "Who receives your orders?" asks for name and phone. "Not now" skips it.

**Other flows**

| Case | What happens |
|---|---|
| The username is taken | "This username is taken. If you tried to sign up just now, the account may be yours: try to sign in." |
| The username has a wrong form | "Use 3 to 64 characters.", "Use only a–z, 0–9, dot, underscore and hyphen (no capitals or spaces).", or "Use at least one letter." |
| The username starts with `service-account-` | Refused by the server, with the username rule and "It must not start with service-account-" |
| The password has a wrong length, or is the username | "Use 12 to 128 characters.", or "The password must differ from the username." |
| The password is too common | "This password is not allowed: it may be too common, equal to the username, or one you used recently. Choose another one." |
| The two passwords differ | "The two passwords differ." |
| More than 30 sign-ups in an hour from one network address | "Too many attempts. Try again in 12 minutes." |
| The account is created, but signing in fails | "Account created. Sign in to continue." |
| No answer | "No answer from the server. The account may exist already: try to sign in, or sign up again later." |

**Fields**

| Field | Required | Rule |
|---|---|---|
| Username | Yes | See above |
| Password | Yes | See above |
| Repeat the password | Yes | The same as the password |

No email address and no phone number is asked for. The page warns: "Keep the password safe: there is no “forgot password” yet."

**Rules:** BR-USR-08, BR-USR-09, BR-USR-10, BR-USR-14

**Acceptance criteria**
1. Given a free username and a good password, when the form is sent, then the person is signed in without typing again.
2. Given a username that exists, then the account is not created and the page says that it is taken.
3. Given a valid username and a password of 11 characters typed twice, then the button is off; given 12 characters, then it is on.
4. Given a very common password of 12 characters, then it is refused.
5. Given the username "12345", then the page asks for at least one letter.
6. Given a new account, then it has no access to any merchant.

---

## ACC-02 Sign in

**User story:** As a person with an account, I want to sign in, so that I reach my cart, my details or my work.

| | |
|---|---|
| **Who** | Everyone with an account, except platform administrators |
| **Where** | Storefront or Seller Centre → "Sign in" |
| **Before** | The account exists |
| **After** | The person is signed in, in the storefront and the Seller Centre of this browser |

**Main flow**
1. The person types username and password and presses **Sign in**.
2. The page they wanted opens.
3. In the storefront, a person without a customer profile is asked for name and phone first, and can skip it.

**Other flows**

| Case | What happens |
|---|---|
| Wrong username or password | "Invalid username or password." The text is the same for every reason, so nobody can find out which accounts exist |
| 5 wrong tries for one username from one network address within 15 minutes | From the next try on: "Too many attempts. Try again in 14 minutes." Wrong current passwords (ACC-06) count too |
| More than 60 sign-ins in a minute from one network address | "Too many attempts. Try again in 40 seconds." |
| 30 wrong tries for one account | The account is locked, at most 5 minutes at a time. The text stays "Invalid username or password." People already signed in stay signed in, but cannot change the password during the lock |
| A platform administrator | Refused like a wrong password. They use another page |
| The service is not available | "Cannot sign in right now. Try again in 5 seconds." |

**Fields:** username and password, both required.

**Rules:** BR-USR-08, BR-USR-10, BR-USR-12, BR-USR-13, BR-USR-14

**Acceptance criteria**
1. Given a person who signs in in the storefront, when they open the Seller Centre in the same browser, then they are already signed in.
2. Given an unknown username and a known one with a wrong password, then both get the same text.
3. Given 5 wrong tries, when the right password is typed within the waiting time, then it is refused with "Too many attempts".
4. Given a person with a customer profile who came from the product page, when they sign in, then that page opens again.

**Open points**
- A one-time code when signing in, first for owners, is planned for later (BR-USR-11).

---

## ACC-03 Stay signed in

**User story:** As a signed-in person, I want to stay signed in while I use the site, but not forever, so that nobody else uses my account later.

| | |
|---|---|
| **Who** | Every signed-in person |
| **After** | Without activity the sign-in ends after 30 minutes, and always after 10 hours |

**Main flow**
1. In the storefront every click, key and scroll counts as activity. In the Seller Centre only what loads or saves data counts, and coming back to the tab; typing a long
   text without saving does not.
2. After 30 minutes without activity the sign-in ends. In the storefront it can end up to 5 minutes earlier. Pages that ask for news by themselves keep it alive: a store's orders page as long as it is open, and, once the real checkout is opened,
   a customer's page with an order that waits for the store (at most 10 minutes each time it is opened or shown again) and the checkout while an order is being placed.
3. An open page that needs the sign-in says "Your session has ended. Sign in again to go on where you were."
4. When the same person signs in again, the page is as it was, with what was typed.

**Other flows**

| Case | What happens |
|---|---|
| The page is opened or loaded again after the end | Only the normal text, for example "Sign in to see your cart." What was typed is gone |
| Another person signs in in the same browser | The pages of the first person are gone |
| The person signed out in another tab | "You are signed out." |

**Rules:** BR-USR-17

**Acceptance criteria**
1. Given 31 minutes without activity and no open page that asks for news, when the person opens their cart, then they must sign in again.
2. Given a person who works without a break, then after 10 hours they must sign in again.
3. Given a half-filled form when the sign-in ends, when the same person signs in again on that page, then the form still has the text.

---

## ACC-04 Sign out

**User story:** As a signed-in person, I want to sign out, so that the next person at this computer cannot use my account.

| | |
|---|---|
| **Who** | Every signed-in person |
| **Where** | Storefront → account page → "Sign out"; Seller Centre → "Sign out" at the top |
| **After** | The person is signed out of the storefront and the Seller Centre in this browser. Other browsers stay signed in |

**Main flow**
1. The person presses **Sign out**.
2. The page shows "You are signed out."

**Other flows**

| Case | What happens |
|---|---|
| No clear answer | "No clear answer from the server: you may still be signed in. Try again." |

**Rules:** BR-USR-14

**Acceptance criteria**
1. Given a person signed in on two computers, when they sign out on one, then the other stays signed in.
2. Given a person who signs out in the storefront, then the Seller Centre in this browser asks for the sign-in too.

---

## ACC-05 Sign out everywhere

**User story:** As a person who used a foreign computer or lost a phone, I want to end all my sign-ins at once, so that nobody else can go on with them.

| | |
|---|---|
| **Who** | Every signed-in person |
| **Where** | Account page, storefront or Seller Centre → "Sign out everywhere…" |
| **After** | This sign-in ends at once, every other one within 5 minutes |

**Main flow**
1. The person presses **Sign out everywhere…**, then **Yes, sign out everywhere**. "Cancel" stops it.
2. The page shows "You are signed out."

**Other flows**

| Case | What happens |
|---|---|
| No clear answer | "No clear answer from the server: some browsers may still be signed in. Try again later." |
| The sign-in had already ended | "Nothing was signed out: your session had already changed. Try again." |

**Rules:** BR-USR-11

**Acceptance criteria**
1. Given a person signed in on two computers, when they sign out everywhere on one, then the other asks for the sign-in at its next use after 5 minutes.

---

## ACC-06 Change the password

**User story:** As a signed-in person, I want to change my password, so that my account is safe when someone else may know the old one.

| | |
|---|---|
| **Who** | Every signed-in person |
| **Where** | Account page, storefront or Seller Centre → "Change password" |
| **Before** | The person knows the current password |
| **After** | Only the new password works. Every other sign-in of this person ends within 5 minutes; this one stays |

**Main flow**
1. The person types the current password, the new one, and the new one again.
2. The person presses **Change password**.
3. The page shows "Password changed. Your other browsers are signed out within 5 minutes."

**Other flows**

| Case | What happens |
|---|---|
| The current password is wrong | "The current password is not right." |
| 5 wrong tries within 15 minutes, together with wrong sign-ins | From the next try on: "Too many attempts. Try again in 14 minutes." Signing in with this username from this network address is stopped too |
| The account is locked after 30 wrong tries | "The current password is not right.", also for the right one, at most 5 minutes at a time |
| The new password has a wrong length, is the username, or the two differ | The texts of ACC-01 |
| The new password is too common, or the current one, or one of the last 3 | "This password is not allowed: it may be too common, equal to the username, or one you used recently. Choose another one." |
| Two changes at the same time | "Another password change is running. Wait a moment, then try again." |
| Changed, but the other browsers could not be signed out | "Password changed, but your other browsers could not be signed out. Use “Sign out everywhere”." |
| Changed, but this sign-in ended too | "Your password was changed. Sign in with the new one." When other browsers could not be signed out, the page adds that "Sign out everywhere" should be used after signing in |
| The sign-in had already ended | "This form was not used: your session had already changed. If you just changed your password, it worked." |
| Not clear whether it was changed | "It is not known whether your password was changed. Sign in with the new password; if that fails, use the old one." |
| The service is not available | "The password was not changed: the service is unavailable. Try again in 5 seconds." |

**Fields:** current password; new password (rules above); the new password again. All required.

**Rules:** BR-USR-09, BR-USR-10, BR-USR-11, BR-USR-12

**Acceptance criteria**
1. Given the right current password and a good new one, when it is changed, then the old one no longer works for signing in.
2. Given one of the last 3 passwords as the new one, then it is refused.
3. Given another computer that is signed in, when the password is changed, then it asks for the sign-in at its next use after 5 minutes.
4. Given a wrong current password, then nothing is changed and the person stays signed in.
5. Given 5 wrong current passwords, when the right one is typed at once, then it is refused with "Too many attempts".

---

## ACC-07 Forgot password

**User story:** As a person who forgot the password, I want to set a new one by email, so that I do not lose my account.

**State:** not built. It must be there before real orders open.

**Decided so far**
- It works with the confirmed email address (ACC-08), on the marketplace's own pages.
- Until then a platform administrator sets a password, and the person should change it at once.

**Rules:** BR-USR-11, BR-USR-16

**Open points**
- How long is the code valid, and how many tries are allowed?
- Which mail provider sends the messages? (open question 77)
- What does a person do who never confirmed an address?

---

## ACC-08 Confirm an email address

**User story:** As a customer, I want to confirm my email address once, so that I can recover my account and order.

**State:** not built. It must be there before real orders open.

**Decided so far**
- Signing up does not ask for it. It is needed before the first real order.
- The person gets a code by email and types it in.
- The same address is used for "forgot password".

**Rules:** BR-USR-16

**Open points**
- May two accounts have the same address? How does a person add or change it? (open question 77)
- Do employees who only work for a merchant need it too?

---

## ACC-09 Close the account

**User story:** As a person, I want to close my account for good, so that nobody can use it any more and the marketplace keeps no more of my data than it must.

**State:** not built, not designed. It must be there before the public launch.

**Decided so far**
- Deleting the customer profile (area "Customer profile") is not the same: the sign-in stays.
- Orders already placed keep their own name, phone and address.

**Rules:** BR-USR-18

**Open points**
- What happens to a person who is the owner of a merchant? (open question 88)
- How long are placed orders with personal data kept? (open question 59)
