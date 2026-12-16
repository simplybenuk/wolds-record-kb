# Calendar (beta)

Calendar provides online booking, diary scheduling and appointment requests for canine rehabilitation practices.

/// note | Beta
Calendar is currently in beta. Owners and admins can turn beta access on or off in [Organisation settings](organisation-settings-and-export.md#beta-access).
///

## Calendar navigation

When beta access is enabled, the main navigation includes **Calendar** (`/booking`), structured into three tabs:

- **Schedule**: your calendar diary and list of appointments.
- **Requests**: client booking requests awaiting practitioner review.
- **Settings**: booking page configuration, services, working hours, booking rules, and payments.

## Schedule and diary

The **Schedule** tab displays your appointments and diary availability.

### Calendar views

Switch views using the view buttons in the calendar header:

- **Week**: 7-day view of appointments and availability blocks.
- **Day**: single-day detailed schedule.
- **Agenda**: chronological list of upcoming appointments.

Use **Previous**, **Today** and **Next** to navigate dates.

### Block time in your diary

Practitioners can block time in their diary with a note (for example, lunch, cleaning, or personal time). Public booking, client reschedules and approved moves will not offer that time.

1. Select **Block time** from the calendar header (or click an empty slot and choose **Block time**).
2. Enter the **Date**, **Start time** and **End time**.
3. Enter a **Note** (for example, "Lunch"). Your colleagues can see this note, but health details should not be included.
4. Select **Save**.

To edit or remove a block, select the blocked slot on the calendar, update the details or choose **Remove block**.

### Appointment details

Selecting an appointment opens a drawer with its details and three tabs:

- **Session**: the appointment's session notes, with links to the **Client
  record** and **Dog record**.
- **Payment**: the online payment, if there is one, and any
  [payment taken outside Wolds Record](#record-a-payment-taken-outside-wolds-record).
- **Activity**: the booking history, such as when it was booked, paid or
  cancelled, and the emails sent to the owner.

The drawer opens on **Session**, or on **Payment** when a refund is due.

On the calendar, appointments are marked **Notes written** or, once the
appointment has started, **Notes due**.

### Write session notes for an appointment

1. Select the appointment on the calendar.
2. On the **Session** tab, select **Write session notes**. The notes are added
   as the next session in the dog's current treatment record.
3. Write the notes and save. The session date comes from the appointment.

If the dog has no current treatment record, select **Start treatment record**
first. Once the notes are written, the tab shows **View session notes**.

If you move the appointment, its linked notes move to the new date. To change
the date of linked notes, move the appointment in the calendar.

Owners, admins and practitioners can write notes from an appointment.

### Record a payment taken outside Wolds Record

If a client pays by cash, bank transfer or a card machine that isn't part of
Wolds Record, you can record it on the appointment. You don't need online
payments set up to do this.

1. Select the appointment on the calendar and open the **Payment** tab.
2. Under **Payment taken separately**, select **Mark as paid**.
3. Enter the **Amount received (£)**, from £0.01 to £10,000.
4. Choose the **Payment method**: **Cash**, **Bank transfer** or **Card taken
   separately**.
5. Select **Save payment**.

The tab then shows **Paid manually** with the amount and method. To change
it, select **Edit payment**. To delete the record, select **Remove payment**,
then **Confirm removal**. Removing a record doesn't refund the client.
Wolds Record keeps a private history of each change, with who made it and
when.

You can't record a payment once an online payment for the appointment has
gone through or is processing. If an online payment is still due, the tab
warns **Online payment is still due**: recording a payment leaves the online
payment link active, so the client can still pay it.

Owners, admins and practitioners can record payments.

If the tab shows **Online payment not checked**, select **Try again**. You can
record a payment once the online payment has been checked.

## Booking requests

When dog owners request an appointment through your public booking page, their
request appears under **Requests**. Pending requests also appear in the
header **Notifications** tray, and selecting one opens it for review.

**Requests** has two tabs, which filter both the list and the calendar:

- **Pending**: requests waiting for you to confirm or decline.
- **Reviewed**: requests you have confirmed or declined. A reviewed request
  shows its appointment's payment status.

On a phone, each request is a compact row that opens in a sheet.

### Review a booking request

1. Open **Requests** from the Calendar tabs, or select the request in the
   **Notifications** tray.
2. Select a request to open the review panel.
3. Review the requested service, date, time and owner details.
4. Link the request to an existing record, or allow the system to create the
   client and dog:
    - **Search existing**: enter the client or dog name in **Search client or
      dog** and select the match. If the owner's email matches an existing
      client, the request opens already linked to that client, marked
      **Matched by email**. If several clients share the email, you choose
      between them.
    - **New client and dog**: check the details prefilled from the owner's
      request.
5. If payment is enabled, decide whether to request online payment when
   confirming.
6. Select **Confirm and book** to accept the request, or **Decline request**
   if you cannot accommodate it. Before declining, you are asked to confirm,
   with the dog's name and requested time shown.

### Expired requests

If the requested time passes before you review a request, the request is
marked **Expired** and leaves the **Pending** tab. The dog owner is not
emailed. If the request was to move an existing appointment, that appointment
stays as it was.

### Correct an owner's email address

If an owner entered a wrong email address during booking:

1. Open the request or appointment review panel.
2. Update the email under **Email**.
3. Save the change. The old management links are invalidated, and booking
   confirmation emails are resent to the corrected address.

## Calendar settings

Configure your booking experience under **Settings** in Calendar:

### Booking page

Configure your public booking page under **Settings → Booking page**:

- **Booking page state**: choose **On** (dog owners can request appointments), **Paused** (shows your paused message instead of the form), or **Off**.
- **Booking page address**: customise your organisation's booking link slug.
- **QR code**: download a QR code PNG for print materials or client sharing.
- **Preview**: select **Preview booking page** to test the booking flow as dog owners see it.

### Services

Define the services clients can book under **Settings → Services**:

1. Select **Add service**.
2. Enter the **Name** and optional **Description**.
3. Set **Duration (minutes)**.
4. Set optional **Price (£)**.
5. Set **Buffer time after appointment** (in minutes) for notes, cleaning or travel between appointments.
6. Select **Save service**.

### Hours & time off

Set your regular working hours and availability exceptions under **Settings → Hours & time off**:

- **Weekly hours**: set start and end times for each day of the week you accept bookings.
- **Time off & exceptions**: add specific dates where hours differ or where you are unavailable (e.g. holidays).

### Booking rules

Control booking constraints under **Settings → Booking rules**:

- **Minimum notice**: how many hours in advance an owner must book (e.g. 24 hours).
- **Booking window**: how far into the future appointments can be scheduled (e.g. 60 days).
- **Slot interval**: the spacing of start times offered to clients (e.g. every 15 or 30 minutes).
- **Self-cancel cut-off**: the cut-off time before an appointment after which owners can no longer cancel online and must contact the practice directly.
- **Cancellation policy**: terms shown to owners before they submit a booking request.

### Payments

Online payments are available to selected practices in the Calendar beta.
If you don't see **Payments** in Calendar settings, contact
[support@woldsrecord.com](mailto:support@woldsrecord.com) to ask about access.

Clients can pay the full price online after you accept their booking request.
You can still take cash or bank transfer as usual. This feature doesn't take
in-person card payments. To note a payment you took another way, see
[Record a payment taken outside Wolds Record](#record-a-payment-taken-outside-wolds-record).

#### Set up Stripe

1. As a practice owner or admin, open **Calendar → Settings → Payments**.
2. Select **Set up payments with Stripe**. Start from Wolds Record: Stripe
   creates a separate account for your practice's Wolds Record payments. If
   you already use Stripe, you can sign in during setup to reuse your details.
3. Complete Stripe's onboarding. It has several screens, and the exact steps
   depend on how your practice is set up:
    - Enter your business type and practice details. Stripe may ask a
      registered company for additional information about its owners or directors.
    - Enter your personal details so Stripe can verify your identity. If it
      can't verify you automatically, it may ask for a photo of a valid
      government-issued ID or other documents.
    - Add the bank account where you want payouts to go. Stripe may also ask
      you to prove you own that account.
    - Review and submit your details in Stripe. Upload any documents there;
      don't email them to Wolds Record.
4. Return to Wolds Record and check that the status is **Connected** before
   asking a client to pay. If Stripe needs more information, select
   **Continue setup** and follow its prompts.

See [Stripe's account verification guide](https://support.stripe.com/questions/what-do-i-need-to-do-to-verify-my-stripe-account?locale=en-GB)
and [Stripe's bank account verification guide](https://support.stripe.com/questions/verify-your-bank-account-ownership?locale=en-GB)
for more on what you may be asked to provide. Before asking a client to pay,
update your practice's privacy notice to say you use Stripe for online payments.

#### Take your first online payment

1. Under **Calendar → Settings → Services**, set a price of at least £0.30
   for the service you want to try.
2. In **Payments**, turn on **Require full payment for services with a price**.
   This makes online payment the default when you accept eligible requests
   for priced services. You can turn it off for each request before accepting.
3. Ask a client who's happy to pay in advance to request the service through
   your public booking page. In **Calendar → Requests**, review the request,
   leave **Ask [client name] to pay [amount] online** ticked, then accept it.
   Untick it for clients paying another way.
4. The client opens the link in their booking confirmation email and selects
   **Pay** to pay through Stripe. Check the appointment in **Schedule**.
   **Payment due** means the client still needs to pay. **Payment processing**
   means a payment is still clearing. **Paid** means payment has gone through.

If you're only trying one booking, you can turn the setting off again after
accepting that request. This doesn't remove the payment already requested.

#### Check payouts or issue a refund

Use **Open Stripe Dashboard** in **Payments** to check payouts. **Paid** in
Wolds Record doesn't mean the money has reached your bank yet. See
[Stripe's first payout guide](https://support.stripe.com/questions/waiting-on-your-first-stripe-payout-what-you-need-to-know?locale=en-GB).

If Wolds Record shows **Refund due**, issue the refund in the connected
account's Stripe Dashboard. Wolds Record shows **Refunded** once Stripe reports
it. An appointment that doesn't need online payment shows **Not required**.
