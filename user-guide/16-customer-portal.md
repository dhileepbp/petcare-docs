# 16. Customer portal

**For:** pet parents (customers), and the staff who give them access.
**Staff side:** Customers → a customer → **Configuration** tab, and the **Portal login link** button.

The customer portal is a separate website where a customer signs in to see their own pets and bookings, update their details, manage their pets, and **request** a new booking. It is not the staff app. Customers never see other customers' data, prices set by staff, or any staff page.

Portal addresses follow this pattern:

```
https://<portal address>/en/t/<workspace>/cp/<page>
```

On the development server, DoggyVille's sign-in page is:

`https://portal.35.200.225.209.sslip.io/en/t/doggyville/cp/login`

The part after `/t/` is your workspace name (here `doggyville`). `cp` stands for customer portal. The portal address belongs to the server it runs on, so it will change when you move to a production domain. Page text is in English for every language prefix.

> **About the screenshots in this chapter.** They were taken from the running portal on the development server, using a made-up test customer ("ZZ Shots Priya Sharma", pets *Buddy* and *Luna*), who was removed afterwards. They have no red numbered callouts. The lists under each picture describe what you see, top to bottom. The portal was checked through automated page tests and screenshots, and it has not been tested by a real customer yet.

## Part 1: Give a customer access (staff)

A customer signs in with their **phone number** and a password. Nothing is sent by the system: there is no email or SMS service connected yet, so **you send the link or the password yourself**, for example on WhatsApp. See [Known limits](#known-limits).

Pick the case that fits.

### A new customer: send a registration link

Use this when the person is not in PetCare Pro yet.

1. Open **Customers** (`/en/t/doggyville/customers`).
2. Click **Generate Portal Link** (next to **Add Customer**).
3. Enter the customer's **Phone Number** *(required)*. The phone is treated as already verified when they use the link.
4. Choose **Link Expiration**: 24 hours, 48 hours, **72 hours (default)**, 1 week, or 2 weeks.
5. Click **Generate Link**, then copy the link with the copy button and send it. Click **Done**.

The customer opens the link, fills in their details, adds at least one pet (up to 10), signs the service agreement, and **chooses a password**. This creates the customer record, the pets, and the portal login in one go, and signs them in. A link works **once**.

### An existing customer: send an invite or reset link

Use this when the customer is already in PetCare Pro, or has forgotten their password.

1. Open the customer's page ([Customers & pets](08-customers-pets.md#the-customer-page)).
2. Click **Portal login link**.
3. Click **Create link**.
4. Copy the link and send it. The dialog tells you which kind it is:
   - *"The link lets this customer create their password and sign in."* (no account yet: an **invite**)
   - *"This customer already has an account. The link lets them choose a new password."* (a **reset**)

The link works once and expires in **48 hours**. Creating a new link cancels the one before it. The dialog also shows the address where the customer signs in afterwards.

### Set the password yourself

Use this when the customer cannot use a link, for example they are standing at the front desk.

1. Open the customer's page and click the **Configuration** tab.
2. Find the **Portal login** card. It shows:
   - **Login ID**: the customer's phone number.
   - **Account**: *Created* or *Not created yet*.
   - **Last sign-in**: a date and time, or *Never*.
   - **Portal access**: *Enabled* or *Disabled*.
3. Type a password, or click **Generate** to get a random one. The eye icon shows or hides it. The copy button copies it.
4. Click **Create login** (no account yet) or **Set new password** (account exists).

Rules and effects:

- The password needs at least 8 characters, with letters and a number.
- Setting a password **signs the customer out of every device**, clears a lockout, and cancels any link you sent earlier.
- After saving you see *"Password saved. Copy it now and share it with the customer securely."* The system stores it scrambled and **cannot show it again**. Copy it before you leave the page.
- The action is written to the customer's **Audit Log** tab. The password itself is never logged.
- It works even when Portal Access is off. The customer still cannot sign in until you switch it on.

### Switch a customer's portal access on or off

On the same **Configuration** tab, the **Portal Access** switch controls whether the customer may use the portal.

- It is **On by default**. A customer who has never had their configuration saved counts as On.
- Click **Save Settings** after changing it.
- **Turning it off** signs the customer out straight away, refuses their sign-in, and makes any link you already sent stop working. They see *"Portal access is turned off"* only after entering the right password, so the message cannot be used to find out who has an account. You cannot create a new link for them while it is off.
- Each change is recorded in the Audit Log.

The same tab also holds **Default Branch**, **Preferred Language**, **Tax Exempt**, **Credit Limit** (₹), and **Notes**.

## Part 2: What the customer sees

### Sign in

![Portal sign-in on a phone](images/16-portal-login-phone.png)

1. **Phone number**: the 10-digit mobile number. A leading `+91` or spaces are ignored, so `+91 89717 88300` and `8971788300` are the same login.
2. **Password**: the eye icon shows it.
3. **Sign in**: stays disabled until both fields have text.
4. The line below the card says *"New here, or forgot your password? Ask DoggyVille for a link."* There is no "forgot password" email.

Five wrong passwords in a row lock the account for 15 minutes. Setting a new password (above) unlocks it at once. A wrong password and an unknown phone number give the same message, on purpose.

A sign-in lasts 7 days on that device. **Sign out** is on the Profile page (and in the top bar on a computer).

### Navigation

On a **phone**, four tabs sit at the bottom: **Home**, **Bookings**, **Pets**, **Profile**. On a **computer**, the same tabs sit in the top bar with **Sign out**. While the customer is in the middle of a task (booking a visit, adding or editing a pet, editing details), the tabs are hidden, a **Back** button appears, and the main button sticks to the bottom of the screen.

### Home

![Portal home on a phone](images/16-portal-home-phone.png)

![Portal home on a computer](images/16-portal-home-desktop.png)

1. A greeting with the customer's first name.
2. **Next up**: the next booking as a highlighted card, with its status, a friendly day (*Tomorrow*, *In 4 days*), the date and time, the branch, and the price once set.
3. **Book a visit** and **Add a pet** shortcuts.
4. **Also coming up**: other upcoming bookings. A request that is not confirmed yet shows *Awaiting confirmation* and the line *"You asked for this date. We will confirm the time."*
5. **Your pets** (with **Manage**) and **Recent activity** (with **History**).

### Bookings

![Portal bookings](images/16-portal-bookings.png)

1. **Book a visit** (top right).
2. **Upcoming** and **Past** bookings as cards. Each shows the service, the pet, a status pill (*Confirmed*, *Awaiting confirmation*, *Completed*, and so on), the date, the branch, and the price.

The portal only **lists** bookings. To cancel or change one, the customer contacts you.

### Book a visit

The customer asks for a visit in up to four short steps, with a progress bar (*Step 2 of 4*). If the customer has only one pet, the pet step is skipped. If there is only one branch, the branch question is skipped.

1. **Who is this for?** Choose the pet.
2. **Where?** (only with several branches), then **What do you need for <pet>?**

   ![Choose a service](images/16-portal-book-service.png)

3. **When?** A **Date** *(required)*, an optional **Until** date (*"Only for stays, like boarding"*), and an optional **Anything we should know?** note.

   ![Choose a date](images/16-portal-book-date.png)

   The page says *"You choose the date. The team confirms the exact time and the price."*

4. **Check and send.** The pet, service, branch, and date are listed, each with **Change**. The page says *"This sends a request. Nothing is charged until the team confirms it."* Click **Send request**.

   ![Check and send](images/16-portal-book-review.png)

The customer then sees **Request sent**, with **View bookings** and **Back to home**.

Things that stop a request:

- A pet that is marked **Banned**, or deceased, cannot be booked: *"This pet cannot be booked online. Please contact us."*
- A customer can have at most **10 requests** waiting for confirmation at once.
- Only services that the chosen branch offers can be picked.

### Pets

The **Pets** tab lists the customer's pets. Opening one shows:

![A pet in the portal](images/16-portal-pet.png)

1. A header with the name, type, breed, and gender, and an **Edit <name>** button.
2. **About**: age, weight, colour, spayed or neutered, and microchip.
3. **Care and behaviour**: feeding notes, and a chip for each behaviour the owner ticked (for example *Food aggression*).
4. **Health records**: Corona vaccine, Lepto vaccine, and last tick prevention dates, read-only. The page says *"Vaccination records are kept by the pet care team. Bring your certificates to your next visit."*
5. **<Pet>'s visits**: that pet's bookings, with a **Book a visit** link.
6. **Remove <pet> from my account**.

**Add a pet** (from Home, or the Pets tab) and **Edit** open a form with *The basics* (name, gender, breed), a **More details** fold (colour, date of birth, weight, microchip number, spayed or neutered), and *Care and behaviour* (feeding instructions, and the **Does your pet...** chips). **Save changes** sticks to the bottom of the screen.

What a customer can and cannot do with a pet:

| They can | They cannot (staff only) |
|----------|--------------------------|
| Add a pet. A new pet starts as **Pending Trial**. | Change a pet's **type** (dog or cat) after it is created. Contact you if it is wrong. |
| Edit name, breed, colour, gender, birth date, weight, microchip, spayed or neutered, and feeding instructions. | Change the pet's **status**, or the **Banned**, **Deceased**, **Escape Artist**, and **Board Separately** flags. |
| **Tick** a behaviour chip. | **Untick** a behaviour chip. The page says *"To remove a tick, contact us."* This stops an owner hiding something you recorded after an incident. |
| Remove a pet. | Edit vaccination records, the kennel, photos, or your behaviour notes. |

**Removing a pet** hides it from the customer's account and keeps its history. It is refused while the pet has a booking that is not finished: *"<Pet> has a booking that is not finished. Cancel or complete it first, or contact us."* Staff can only bring a removed pet back through the database; there is no screen for it yet.

### Profile and details

![Portal profile](images/16-portal-profile.png)

1. The customer's name and phone, and **Edit details**.
2. **Contact and address**: phone (the sign-in ID), email, and address. A note says *"To change your phone number, please contact the pet care team."*
3. **Service agreement**: *Signed on* the date.
4. **Sign out**.

**Edit details** lets the customer change their name, email, and address. They cannot change the phone number, because it is their login. Change it for them on the customer's page.

## Part 3: What staff do with a request

A request from the portal is a normal booking in the **Pending** state. Its notes start with *"[Customer portal request]"*. It carries only the **date** the customer chose. **Time, price, kennel, and capacity are your decisions.**

**There is no alert when a request arrives.** Check for them as part of your day:

- On the [Dashboard](07-dashboard.md), the request shows in **Today's appointments** when its date is today, with a **Needs confirmation** pill instead of *Due*.
- On [All Bookings](09-bookings.md), open the **Pending** tab.
- The customer's **Bookings** tab shows it as *Awaiting Confirmation*.

To confirm it:

1. Click the row (from the Dashboard or All Bookings). It opens the customer's **Bookings** tab on that booking.
2. Click **Confirm request**. A notice reminds you: *"This booking was requested and has not been confirmed."*
3. Fill in **Start date** *(required)*, **Start time** *(required)*, and **Price**. The price is **filled in for you**, from the most specific price that exists: the pet's, then the customer's, then the branch price, then the service's default price. A line under the field says which one it used (*"Filled from the service's default price. You can change it."*). If you type your own price, a **Use ₹500.00 again** link brings the default back. If no price exists at all you are asked to enter one.
4. Click **Confirm booking**. You see *"Booking confirmed. You can now check the pet in."*

You can also **Cancel** a pending request from the same screen. Afterwards, check-in works as for any booking ([Bookings](09-bookings.md)).

## Known limits

- **Nothing is sent automatically.** Links and passwords are shared by you, by hand. Email and SMS are not connected, so there is no password-reset email and no confirmation message to the customer.
- **No alert for new requests.** Look for them on the Dashboard and the **Pending** tab.
- **New customers on the sign-in page:** there is no self-sign-up. The sign-in page only works for customers you have invited.
- **Page language:** the portal text is English only. The language in the address (`/en/`, `/de/`, ...) changes only the address.
- **Removed pets** can be restored only by a developer or administrator in the database.
- **The service agreement** a new customer signs is a standard template. Have it reviewed before you rely on it.
- **After you add a new workspace** (tenant), a developer must run the portal access grants once for it, or its customers cannot use the portal.
- **Customer separation** is enforced in the application's code. It is not additionally enforced by the database.

## Checklist

- [ ] Portal address known and tested on a phone
- [ ] Customers who need access have a link sent, or a password set
- [ ] **Portal Access** left On for customers who should use it, Off for those who should not
- [ ] Someone checks the Dashboard and the **Pending** tab for portal requests every day
- [ ] The service agreement text has been reviewed

Related: [Customers & pets](08-customers-pets.md) · [Bookings](09-bookings.md) · [Dashboard](07-dashboard.md)
