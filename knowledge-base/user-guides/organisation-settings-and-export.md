# Organisation settings and data export

## Organisation settings

**Organisation settings** is grouped into areas. On a wider screen, choose an
area from the menu at the side. On a phone, select an area from the list.

| Area | What it holds |
| --- | --- |
| **Practice** | **Organisation details** (name and contact details) and **Defaults** (timezone) |
| **Consent forms** | **Consent form wording** and **Terms and privacy** |
| **Vet reports** | **Vet report branding**, the logo on vet reports (Pro) |
| **Plan and billing** | Your plan, usage and subscription |
| **Data export** | A download of your organisation's records (Pro) |
| **Beta access** | Whether your organisation uses beta features |

Each section is shown read-only first. Only owners and admins can change
settings. They select the section's edit button, for example **Edit
details**, which opens that section on its own page. Change the fields, then
select **Save changes**, or **Discard** to leave without saving. Saving
returns you to the area.

The fields can't be edited until the settings have loaded. If they don't
load, the page shows **Organisation settings not loaded**. Select **Try
again**.

Other members see a **Read only** badge on each section. If a member opens an
edit link, they see the section read-only with **Only owners and admins can
change this**.

### Services covered by consent forms

**Services covered by consent forms** describes your services, for example
physiotherapy, hydrotherapy or canine massage. New owner and veterinary consent
forms use this wording. Leave it blank to keep the standard wording.

1. Open the **Consent forms** area.
2. On **Consent form wording**, select **Edit consent form wording**.
3. Enter your services in **Services covered by consent forms**.
4. Select **Save changes**.

### Consent form wording

The **Consent form wording** section shows your services and the wording of
each declaration: **Owner declaration**, **Vet declaration** and **Referral
statement**. Each is marked **Standard wording**, **Your own wording** or,
for the referral statement, **Not shown**.

Owners and admins can replace the standard wording:

1. Open the **Consent forms** area.
2. On **Consent form wording**, select **Edit consent form wording**.
3. Under **Declaration wording**, choose an option for each entry:
    - **Standard wording**: the wording Wolds Record provides. Open **Show
      standard owner declaration**, or the matching link for the other
      entries, to read it.
    - **Your own wording**: the box starts with the standard wording for you
      to edit. Write plain text and leave a blank line between paragraphs.
    - **Don't show**: for the **Referral statement** only. The owner form
      still offers the option to contact their vet practice.
4. Select **Save changes**.

To go back to the standard text, select **Reset owner declaration to
standard** (or the matching button for the other entries), then save.

You are responsible for wording you write. Each declaration must be a
statement the owner or vet agrees to, not a question or a yes or no choice.
The form title, typed signature and confirmation tick can't be changed. Your
own wording is used exactly as written, so it does not pick up later changes
to your services or your information and terms.

New owner and vet forms use the wording saved when their link is created.
Links you have already created keep their wording.

If you open the wording settings from the owner form preview on a dog's
record, saving or discarding returns you to that preview.

### Terms and privacy

The **Terms and privacy** section, in the **Consent forms** area, holds two
optional entries:

- **Information and terms**: appointment information and terms of service,
  shown on booking pages and owner consent forms.
- **Privacy notice**: your organisation's privacy information, shown on booking
  pages, owner consent forms and vet declaration forms.

To change them:

1. Open the **Consent forms** area.
2. Select **Edit terms and privacy**.
3. For each entry, choose **Not provided**, **Enter text** or **Provide a
   link**.
4. For **Enter text**, write the text. The toolbar offers headings, bold,
   italic, bulleted and numbered lists, and links.
5. For **Provide a link**, enter a complete web address starting with
   `https://` or `http://`.
6. Select **Save changes**.

Changes apply to current booking pages and to consent forms issued after you
save. A consent form keeps the terms and privacy notice that applied when its
link was issued, and a signed form keeps the wording the signer saw.

## Beta access

Owners and admins can switch beta access on or off in the **Beta access** area. The change saves straight away and applies to everyone in the organisation. Beta includes Calendar and the session note templates in testing. Turning it off asks for confirmation first, because Calendar and public booking links stop working until it is turned back on, and beta session note templates no longer appear when choosing a session form. Booking data, saved notes and drafts are kept. See [Calendar (beta)](calendar.md) for full diary and booking guidance.

## Billing

The **Billing** card, in the **Plan and billing** area, shows your organisation's current plan, billing status and monthly session usage.

Only owners and admins can start or manage subscriptions. Members see the plan details and are asked to contact an owner or admin to change the plan.

### Plans and upgrades

- **Free**: includes standard session limits. Owners and admins can select **Upgrade to Starter** (or **Start first month free** if eligible) or **Choose Pro monthly**.
- **Starter**: includes unlimited sessions. Owners and admins can switch plan or billing interval, or select **Manage billing**.
- **Pro**: includes unlimited sessions and premium features. Owners and admins can switch plan or billing interval, or select **Manage billing**.

Each plan shows its price and renewal terms before you go to checkout.
Subscriptions renew automatically each month or year until cancelled. Eligible
organisations get the first month of a monthly Starter plan free, after which
the monthly price applies.

#### Change your plan or billing interval

Owners and admins with an active subscription can switch plan, or between
monthly and yearly billing, from the **Billing** card:

1. Select **Switch to** next to the plan and interval you want.
2. Read the price preview. It shows what Stripe will charge now, or credit to
   your next invoices, for the rest of the billing period.
3. Select **Confirm switch**, or **Keep current plan** to cancel.

The change applies straight away. Switching to yearly or monthly billing moves
your renewal date to today. Switching from Pro to Starter stops branded vet
reports and organisation export, but your saved logo and records are kept. If
the payment fails, your plan stays as it is.

### Manage or cancel a subscription

To update payment details or cancel a subscription, select **Manage billing** on the **Billing** card to open the Stripe customer portal. Cancel before your next billing date to avoid renewal.

## Export organisation data

Export is in the **Data export** area of Organisation settings and needs the
Pro plan.

### Export formats

- **JSON (.json)**
- **CSV bundle (.zip)**

### Export flow

1. Choose your **Export format**.
2. Select **Generate export**.
3. Select **Download export**. The download link is short-lived and works
   once.

### Export contents

Exports include:

- Clients
- Dogs
- Cases
- Sessions

If the export can't be prepared, the page shows **Unable to prepare export**
and you can select **Retry export**. Wolds Record never gives you an export
with records missing: if it can't read every record, the export fails
instead.
