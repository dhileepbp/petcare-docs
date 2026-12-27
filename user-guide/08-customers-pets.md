# 8. Customers & pets

**Where:** **Customers** (`/en/t/doggyville/customers`)

A customer is a pet parent. Pets belong to a customer, so create the customer first. Bookings need both.

## The customers list

![Customers list](images/08-customers-list.png)

1. **Search by name, email, or phone...**
2. **Active Only / Show All**: a filter on status. The list starts on *Active Only*.
3. **Pets**: the customer's pets as small tags. The **+** beside them adds another pet.
4. **Row menu (⋯)**: Navigate, Edit, Delete.

Columns: Name, Pets, Status, Email, Phone. The line *"1 customer"* under the title is the count. Click **Add Customer** (top right) to create one. Next to it, **Generate Portal Link** creates a one-time registration link for a new customer to sign themselves up ([Customer portal](16-customer-portal.md#a-new-customer-send-a-registration-link)). Customer labels (such as VIP) appear next to the name once you have created them in [Settings → Labels](14-settings.md#labels).

![Customer row menu](images/08-customer-row-menu.png)

1. **Navigate**: open the customer's page.
2. **Edit**: change their details.
3. **Delete**: asks for confirmation, then **soft-deletes** the customer: they leave the list but the record is kept.

## Add a customer

The form is a three-step dialog: **Basic Info → Address → Documents**. A note at the top reads *"* Fields are required"*. **Next** checks the current step before moving on, and **Back** returns. The same dialog is used by **Edit Customer** and is titled *Edit Customer* then.

> The screenshot below shows an earlier version of this form, with a single *Address* box. The form now has the steps and fields listed here.

![Add New Customer](images/08-customer-add.png)

**Step 1: Basic Info**

| Field | Required | Notes |
|-------|----------|-------|
| **Name** | Yes | *"Name is required"* if empty. |
| **Phone** | Yes | At least 10 characters: *"Valid phone number is required"*. The phone is also the customer's [portal](16-customer-portal.md) sign-in ID, and no two customers can share one. |
| **Email** | No | Must be a valid email if filled. |

**Step 2: Address.** All six fields are required for a new customer.

| Field | Notes |
|-------|-------|
| **Flat/Unit No** | For example `A-101`. *"Flat/Unit number is required"*. |
| **House No** | For example `123`. |
| **Apartment/Building Name** | |
| **Area** | The area or locality. |
| **City** | |
| **Pincode** | Exactly 6 characters: *"Valid pincode is required"*. |

**Step 3: Documents**

| Field | Required | Notes |
|-------|----------|-------|
| **ID Proof (Upload URL)** | No | Upload the file to your document storage, then paste its web address here. |

On the last step click **Create** (or **Update** when editing). You see *Customer created successfully* or *Customer updated successfully*. The form no longer shows the old single-line **Address** box. Customers created before this change keep the old text in their record, and you fill in the six fields above by editing the customer.

## The customer page

![Customer overview](images/08-customer-overview.png)

1. **Overview**: counts of active memberships, subscriptions, and vouchers, the customer's pets, and vaccinations that are expiring.
2. **Pets**: the full pet list.
3. **Bookings**: this customer's reservations.
4. **Memberships**: their plans ([Memberships](12-memberships.md)).
5. **Add Pet**: starts the pet wizard.
6. **Edit Customer**: change contact details.

The action bar under the name has one more button that the screenshot predates: **Portal login link**. It creates a one-time link that lets this customer set a password for the [customer portal](16-customer-portal.md#an-existing-customer-send-an-invite-or-reset-link).

The remaining tabs are **Service Rates, Invoices, Payments, Vouchers, Contacts, Addresses, Configuration, Notifications, and Audit Log**. The amount at the top right (here ₹0.00) is the customer's balance. **Add Labels** next to the name assigns customer labels.

![Customer page, full](images/08-customer-overview-full.png)

### Tabs in brief

| Tab | What it holds |
|-----|---------------|
| **Service Rates** | Special prices for this customer. **Add Rate** picks a service, a price, and an optional note. |
| **Contacts** | Other people to contact, with a relationship (spouse, parent, sibling, friend, emergency, other). |
| **Addresses** | Saved addresses: a label (home, work, other), address line 1 (required), city, state, and pincode (all required). These are extra addresses, separate from the main address on the customer. |
| **Bookings** | This customer's bookings. Open one to check in, check out, change the service, cancel, or, for a pending request from the customer portal, **Confirm request** ([Customer portal](16-customer-portal.md#part-3-what-staff-do-with-a-request)). |
| **Configuration** | **Portal Access** switch (on by default), **Default Branch**, **Preferred Language**, **Tax Exempt**, **Credit Limit**, **Notes**, then **Save Settings**. Below them, the **Portal login** card sets the customer's portal password ([Customer portal](16-customer-portal.md#set-the-password-yourself)). |
| **Audit Log** | A record of changes. It includes portal events: a customer editing their details or pets, a password being set, and Portal Access being switched. |

*Service Rates, Contacts, and Addresses are described from the application's code; they were not opened in the screenshots. Configuration, Bookings, and the portal entries in the Audit Log were written from the code after the screenshots were taken.*

## Pets

Open the **Pets** tab, or use **Add Pet**.

![Pets tab](images/08-customer-pets.png)

1. **Add Pet**: opens a three-step wizard titled *Add Pet for <customer name>*. The same button also sits at the right of the *"1 pet"* line.

Each pet is listed with its name, status, gender, weight, and a **Labels** button. Next to **Edit Customer** and **Add Pet** at the top there is a **Create Booking** button, which starts a booking for this customer.

### Step 1: Basic Info

![Pet step 1](images/08-pet-step1.png)

1. **Basic Info**: the current step.
2. **Name** *(required)*.
3. **Pet Type** *(required)*: **Dog** or **Cat**.
4. **Status**: **Pending Trial** (default), **Active**, **Inactive**, or **Deceased**.
5. **Weight (kg)**: optional.

Also on this step: **Gender** (*Not specified*, *Male*, *Female*), **Breed**, **Color**, and **Born** (date).

### Step 2: Identity & Vaccinations

> The screenshot shows an earlier version of this step, which had only the identity fields. The vaccination fields below were added afterwards.

![Pet step 2](images/08-pet-step2.png)

*Identity Information*

1. **Kennel Identifier**: an optional unique reference, for example from an outside reporting system.
2. **Microchip Number**: the RFID chip number, if the pet is tagged.
3. **Registration**: the local municipality registration number, if your city requires one.

*Vaccination & Prevention* (all optional)

| Field | Notes |
|-------|-------|
| **Corona Vaccine Date** | A date. |
| **Lepto Vaccine Date** | A date. |
| **Last Date of Tick Prevention** | A date. |
| **Other Vaccines** | Free text for any other vaccine, with dates. |

These three dates drive [vaccine notifications](#vaccine-notifications). They are also shown, read-only, to the customer in the [portal](16-customer-portal.md#pets).

### Step 3: Behavioral & Care

> The screenshot shows an earlier version of this step, which held only the special mentions.

![Pet step 3](images/08-pet-step3.png)

*Special Mentions.* Tick boxes with a description beside each:

1. **Altered**: the pet has been spayed or neutered.
2. **Deceased**: marks the pet as deceased.
3. **Escape Artist**: the system tries to put this pet in a covered run when one is free.
4. **Banned**: the pet cannot be booked for boarding or daycare, in the system or the customer portal.
5. **Board Separately**: the pet must not share space with other animals.

*Behavioral Issues.* Tick boxes: **Aggressive with Pets**, **Aggressive with Humans**, **Excessive Humping**, **Separation Anxiety**, **Food Aggression**, **Excessive Barking**, **Pulls While Walks**. A text box, **Other Behavioral Issues**, covers anything else. Customers can tick these themselves in the portal, but only you can untick them.

*Feeding Instructions.* One **Instructions** box for meal times, quantities, food brand, and special needs (for example *"2 cups twice daily at 8 AM and 6 PM. Royal Canin Medium Adult. No treats between meals."*).

Click **Create Pet** on the last step (**Update Pet** when editing). You see *Pet created successfully* or *Pet updated successfully*. A pet that a customer adds in the portal arrives with the status **Pending Trial**; set the real status here.

### Pet records

Opening a pet shows tabs including **General** and **Vaccinations**. The **General** tab lists the pet's basic info, identity, and the special mentions that are switched on, with an **Edit** button that opens the same three-step form. Vaccination types come from [Settings → Vaccine types](14-settings.md#vaccine-types); required types are flagged for every pet. *This part is described from the code and was not captured.*

The vaccine dates, behaviour ticks, and feeding instructions you set in the form live on the pet itself. The **General** tab does not display them, but the form shows them again when you click **Edit**.

## Vaccine notifications

**Where:** Operations → **Vaccine Notifications** (`/en/t/doggyville/vaccines/notifications`)

This page keeps a to-do list of vaccines that are about to run out. *It is described from the application's code; it was not captured.*

1. Click **Check Expiring Vaccines**. The system looks at every **Active** pet and, for each **Corona**, **Lepto**, and **tick prevention** date that falls in the **next 14 days**, adds a *Pending* notification. A date that already has one is not added twice. You see *"Vaccine check complete. N new notifications created."*
2. The table lists **Pet, Customer, Email, Vaccine, Expiry Date, Days Until Expiry, Status**. Dates within 7 days are highlighted. Search it by customer name.
3. When there are pending items, a **Send N Pending Notifications** button appears.

**Sending does not deliver anything yet.** No email or SMS service is connected, so the button reports *"No notifications were delivered. N remain pending because no email or SMS channel is configured yet."* and leaves them Pending. Use the list to phone or message customers yourself until a channel is set up.

You need permission to edit the **Customer** module to use this page.

## Feeding time alert

While you are signed in, the app checks every minute for feedings that are **due and not yet logged today**. When one appears, a **Feeding Time Alert** window opens over the page: *"N pets need to be fed now"*. Each entry shows the pet, the meal (breakfast, lunch, dinner, or snack), the time, the quantity, the food, and any notes or feeding instructions, with a **Complete** button. Click **Complete** after feeding to log it. **Close** hides the window, and it stays closed until a *new* feeding becomes due.

There is no screen yet for creating feeding schedules, so the alert only shows feedings that were added directly in the database. The **Feeding Instructions** text on the pet is separate and always available to staff.

## Checklist

- [ ] Customer created with name and phone
- [ ] At least one pet added, with the right type and status
- [ ] Special mentions ticked where they matter (Banned, Board Separately)
- [ ] Vaccine dates and feeding instructions filled in, so notifications and care notes work
- [ ] Portal access decided for the customer ([Customer portal](16-customer-portal.md))

Next: [Bookings](09-bookings.md).
