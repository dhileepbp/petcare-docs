# 9. Bookings, calendar, and daycare & boarding

**Where:** Bookings → **All Bookings**, **Booking Calendar**, **Daycare & Boarding**

A booking ties a customer's pet to a service, a branch, and a time. Before booking, you need a [service](02-services.md) assigned to a [branch](03-branches.md) with capacity above zero, plus a [customer and pet](08-customers-pets.md).

## All Bookings

**Route:** `/en/t/doggyville/bookings`

![All Bookings](images/09-bookings-list.png)

1. **In-House**: pets currently checked in.
2. **Arriving**: arriving on the chosen date.
3. **Departing**: due to leave on the chosen date.
4. **Pending**: not yet confirmed.
5. **Grooming**: grooming bookings.

There is also a **Departed** tab. Each tab shows a count. The page opens on **In-House**.

Under the tabs:

- **Run Availability** cards: *Available*, *Occupied*, *Overlapping* kennel runs (here 10 / 0 / 0).
- **Service Availability**: one row per service with **Max, Booked, In-Prog, Avail** (for example Boarding 10 / 0 / 0 / 10).
- **Filters:** a service drop-down (*All Services*), a date box, and a reset button.
- The table summary shows **TOTAL** and **RUNS**.

Table columns: **NUMBER, STATUS, SERVICE, ARRIVAL, DEPARTURE, CHECKED IN, CHECKED OUT, PET NAME, CUSTOMER, COUPONS, BALANCE, RUN**, and a final arrow that opens the booking.

![All Bookings, full page](images/09-bookings-list-full.png)

**New Booking** (top right) starts the booking wizard.

### Booking statuses

A booking moves through: **Pending → Confirmed → Checked in → In progress → Checked out → Completed → Invoice generated → Payment pending → Closed**, or **Cancelled** at any point it is still allowed.

Check-out is blocked while the booking still has started, unfinished tasks. A message titled *"Open tasks must be closed first"* tells you to close them on the Dispatch Board ([Tasks & operations](10-tasks-operations.md)). Tasks that were never started are cancelled automatically at check-out.

### Requests from the customer portal

A customer can ask for a visit in the [customer portal](16-customer-portal.md). The request arrives as a **Pending** booking (shown as *Awaiting Confirmation* on the customer's Bookings tab) with the note *"[Customer portal request]"*. It has a **date only**: no start time, price, or kennel. Nothing is charged and no capacity is held until you confirm it.

- **Where you see it:** the **Pending** tab here, the customer's **Bookings** tab, and the [Dashboard](07-dashboard.md), where it carries a **Needs confirmation** pill. You are not notified when one arrives, so check these daily.
- **To confirm it**, open the booking from any of those places and click **Confirm request**. Set the **Start date**, **Start time**, and **Price**. The price is filled in from the default (pet, customer, branch, or the service's default price) and a line under it names the source; you can overtype it. Click **Confirm booking**. You see *"Booking confirmed. You can now check the pet in."* Until you do, **check-in is not offered**.
- **To decline it**, use **Cancel** on the same screen. A pending request can be cancelled.
- A customer can have at most 10 requests waiting at once.

A row's link to the booking reads **Review request** for a pending booking and **View Details** for any other. It takes you to the customer's **Bookings** tab with that booking open. That is where **Confirm request**, check-in, check-out, and **Cancel** live.

## Create a booking

Click **New Booking**, or go to `/en/t/doggyville/bookings/new`. The page is titled *New Booking: Create a new booking for a customer*, with three steps: **Date & Time → Details → Review**. You can click a finished step to go back.

### Step 1: Date & Time

![New Booking, step 1](images/09-booking-new-step1.png)

1. Choose the **branch** at the top (here *Hyderabad*).
2. Pick a day on the **calendar**. Past days are greyed out.
3. The **Available Times** panel then lists time slots. A slot that has reached its service capacity is unavailable.
4. Click **Next**.

### Step 2: Details

*Described from the application's code; not captured.* Fields:

| Field | Required | Notes |
|-------|----------|-------|
| **Customer** | Yes | Pick one. **Quick Add Customer** creates one on the spot. |
| **Pet** | Yes | Lists the chosen customer's pets. **Quick Add Pet** creates one. |
| **Service** | Yes | Only services available at that branch and date are listed. |
| **Branch** | Yes | |
| **Amount (INR)** | No | Fills in from the service's default price, or the branch price. |
| **Staff member** | No | |
| **Notes** | No | Up to 1,000 characters. |

For **Boarding**, a kennel picker (a numbered kennel or a named area) appears. If every space is full, an **Overcommit a space** tick box lets you assign an occupied space anyway.

Error messages: *"Customer is required"*, *"Pet is required"*, *"Service is required"*, *"Branch is required"*.

### Step 3: Review

The review shows two cards, **Date & Time** and **Booking Details**, each with an **Edit** button. A **coupon** box (*Enter coupon code*, **Apply**) and a Subtotal and Total sit below. Click **Confirm Booking**. You see *Booking created successfully*, or *"Booking created — kennel not assigned"* if the kennel could not be saved (assign it afterwards).

## Booking Calendar

**Route:** `/en/t/doggyville/booking-calendar`

A day view with one column per staff member, plus an **Unassigned** column.

![Booking Calendar](images/09-booking-calendar.png)

1. **Today**: jump to today. The arrows on its left step one day back or forward; the calendar icon opens a date picker.
2. **Branch** filter.
3. **Staff** filter.

There is also a **Service** and a **Status** filter, a week strip at the top (a dot marks days with bookings), and a colour legend: Pending, Confirmed, Checked In, In Progress, Checked Out, Completed, Invoice Generated, Payment Pending, Closed, Cancelled.

A booking is a coloured block at its time (here *pet1 · Daycare · c1, 9:00 AM – 10:00 AM* in the Unassigned column). Hover it to see customer, pet, service, branch, time, status, and amount. Click an **empty slot** to open *New Booking* with the date, time, and staff already filled in.

## Daycare & Boarding (kennel runs)

**Route:** `/en/t/doggyville/kennel-runs`

This page shows which kennels are in use, **one day at a time**, for the selected branch. It replaced a long table with one row for every kennel and every day. The line under the title reads, for example, *"16 of 30 kennels in use on Sunday, 27 December"*.

![Daycare & Boarding, day view](images/09-kennel-runs.png)

1. **Date controls**: previous day, the date button (opens a calendar), next day, and **Today**. You can go a year either way.
2. **Day strip**: seven buttons, three days before to three days after the day you chose. Each shows the weekday (or *Today*), the date, *used/total* kennels, and a small bar that is green when the day is open, amber when it is filling up, and red when it is full. Click a day to switch to it. Moving within the loaded days is instant.
3. **Day / Week** switch.
4. **Search**: *Search pet, owner or booking #*. It matches a pet name, an owner name, a booking number, or a kennel label such as *Suite 07*.
5. **Filter tiles**: **In use**, **Arriving**, **Leaving**, and **Free**, each with a count for the chosen day. Click a tile to show only those kennels; click it again to clear the filter. The selected tile gets a purple outline.
6. **Kennel cards**: one card for each kennel that has a pet. A card shows the kennel (*Suite 01*), a status label, the pet, the owner, *Overnight* or *Daycare*, the dates (for example *25 Dec – 30 Dec · 5 nights*), and extra labels when they apply. Click a card to open its details.
7. **Free kennels**: every empty kennel as a small numbered square in one wrapped row, so a dozen empty kennels take one line.
8. **Play areas**: a bar for each named area (*Large Dog Room 3 / 10*), with a *Full* label when it is at capacity.
9. **No kennel or area yet**: bookings on that day that have neither a kennel nor an area, for example a request from the [customer portal](16-customer-portal.md) that has not been placed. It only appears when there are some. Click one to see it.

A red banner above the tiles, *"1 kennel has overlapping bookings on this day."*, appears when two bookings cover the same kennel on the same day.

> The screenshots in this section were taken from a test workspace with made-up pets and owners, not from DoggyVille's data. The numbers on the screenshot (30 kennels, 16 in use) come from that test data.

### Statuses on a card

| Label | Meaning |
|-------|---------|
| **In kennel** (green) | The pet has been checked in (*Checked in* or *In progress*). |
| **Reserved** (blue) | A pending or confirmed booking for this day; the pet has not arrived. |
| **Conflict** (red) | Two or more bookings cover the same kennel on the same day. The card shows the earliest-created booking and a *+N overlapping* label. |
| **Leaving today** (amber) | The only booking in the kennel ends today. |

Extra labels on a card:

- **Arriving today**: the stay starts today.
- **Same-day visit**: the booking starts and ends on today's date, for example a short daycare visit. These show as *Daycare*, with the date and *same day*, and count as in use for that day. They also count in the **Arriving** and **Leaving** tiles, because the pet does both.
- *<pet> leaving*: one pet leaves a kennel that another pet arrives in on the same day.

Every status has a word and an icon, not only a colour.

### How a stay counts toward a day

- A **multi-day stay** covers its check-in day up to, but **not** including, its check-out day. A pet checking out on the 29th is shown as *Leaving today* on the 29th, and the kennel counts as free for new arrivals.
- A **same-day visit** covers that one day. Before this was changed, these visits did not appear on the page at all.
- The day strip, the filter tiles, the *Play areas* bars, and the Week view all follow the same rule, so their numbers agree.

> **A same-day visit and an overnight stay in the same kennel on the same day show as a Conflict**, even if the visit ends before the other pet arrives. The page works by calendar date, not by clock time. Open the card to read the times and decide.
>
> **The booking form is stricter in a different way.** When you create a booking, it still checks kennel and area space by nights only, so it does **not** stop you booking a same-day visit into a kennel or area that is already used by another same-day visit. The Daycare & Boarding page will show that as a Conflict or a full area afterwards.

### Details panel

Clicking a card opens a panel on the right (full width on a phone) with each booking in that kennel.

![Details panel for a kennel with two overlapping bookings](images/09-kennel-runs-detail.png)

1. The first booking: the pet, **Booking #**, status, **Owner**, **Service**, **Stay type**, **Check-in**, **Check-out**, and **Length** (*Same day* or *N nights*).
2. Any other booking in the same kennel on the same day. Here *Suite 13* holds a confirmed stay for Simba and a pending one for Oreo, so both are listed and you can see which to move.
3. **Open booking**: opens the booking on the customer's Bookings tab.

### Filtering

![Filtered to arrivals](images/09-kennel-runs-arriving.png)

Clicking **Arriving** (here 7) leaves only the kennels with a pet arriving today. The same works for **In use**, **Leaving**, and **Free**.

### Week view

Choose **Week** to see the older grid: one column for each of the seven days, with a **Summary** row (*"N occupied · N available of N kennels"* and *Available*, *Filling up*, or *Full*), a **Status** row of small counters, then a row for each kennel, then your named areas.

![Daycare & Boarding, week view](images/09-kennel-runs-week.png)

1. **Day / Week** switch.
2. **Show empty kennels**: by default the grid shows **only kennels that have a booking in those seven days**. Switch this on to list all of them.
3. The grid. Today's column is outlined. A pet name carries small icons: a house for an overnight stay, a sun for daycare, an arrow in for check-in, and an arrow out for check-out. A same-day visit shows both arrows. A red triangle marks an overlap. The legend above the grid reads *Available, Occupied, In-Process, Overlapped*.

### Limits

- The page works by **calendar date**. It does not show clock times; open a card for those.
- Only bookings with a kennel number are shown on kennel cards. A booking with a named area but no kennel counts toward the area bar only.

## Running a booking (service execution)

Each booking has its own execution screen, reached from the booking's **Execute** action (there is no sidebar link). The screen depends on the service category:

- **Boarding:** cards for *Boarding Details, Check In* (optional kennel number), *Log Activity* (Feeding, Walking, Cleaning, Medication), *Upload Media*, *Check Out*, and a *Timeline*.
- **Grooming:** *Start session*, a **Before** photo or video and an **After** photo or video, then *Complete session*. Both pictures are required to complete it.
- Other categories (dog park, pool, training, vet) have their own screens; not documented here.

*Described from the application's code; not captured.*

## Cancelling

On the bookings list, a row action **Cancel** cancels the booking with the note *"Cancelled by admin"*. You see *Booking cancelled*.

## Known quirk

The older in-page **Create Booking** dialog (title *Create Booking — Step N of 3*) labels the amount field in dollars, `Amount ($)`. Amounts everywhere else are in ₹.
