---
title: Changelog
description: Recent free and Pro releases — what changed, what to test, and the safe upgrade path.
prev:
  text: Troubleshooting
  link: /troubleshooting
next:
  text: Support
  link: /support
---

# Changelog

This is the operator-facing release log for Yatra Free and Yatra Pro. The canonical changelogs ship inside each plugin's `readme.txt` (free: [WordPress.org](https://wordpress.org/plugins/yatra/#developers); Pro: bundled in the plugin ZIP). Use this page for context — what changed, why it matters, and what to test before deploying to production.

## How to read these notes

- **Safe to update from X** means the patch is non-breaking. You can update and keep working.
- **Major version** (3.x → 4.x) means breaking changes; back up first.
- **Pro depends on free** — always update the free plugin first, then Pro.

## Yatra Free

### 3.3.1 — 29 November 2026

Fix release after a full review of 3.3.0. Safe to update; update Yatra Pro to 3.3.1 too (either order).

- **A payment could be recorded twice** when the customer's return from an online gateway and the gateway's notification arrived at the same moment. Payments for a booking are now recorded one at a time.
- **Price by group size during a sale**: when the trip or a departure is on sale (or a departure is priced higher), the group prices move by the same proportion against the regular price, so a group never pays more per person than one traveller during a sale. See [Price by group size](/trip-creation#price-by-group-size). It is also kept when Pro Dynamic Pricing calculates from the regular price.
- **Cheque and Bank Transfer**: the confirmation page no longer asks for the payment again once it is recorded; with Cheque the button says *Complete Booking*; a multi-line postal address keeps its line breaks in the email.
- The **booking fee** is now the last line of the summary; long line names no longer run into the price on phones.
- **Email brand colour** accepts `#fff` and `0d9488`; with a very light colour, links in emails are dark grey so they stay readable.
- **Itinerary altitude**: adding activities to an existing day no longer clears its altitude; out-of-range values show an error.
- **SliceWP**: deleting a booking rejects its pending commission.
- Sites migrated from **Yatra 2.x**: a dismissible notice lists trips whose Book Now goes to a booking link kept from 2.x.

### 3.3.0 — 28 November 2026

Feature release. Safe to update from 3.1.x and 3.2.x; no database changes for existing data. **New features are off until you set them up.** Three things change on their own: the checkout shows a progress bar, a trip's minimum and maximum age are checked against travellers' dates of birth, and trips migrated from Yatra 2.x with an external booking URL send customers to it again. Update Yatra and Yatra Pro in either order — the four new Pro modules need both on 3.3. Summary with screen paths: [New in Yatra 3.3](/whats-new-3-3).

**New — trip pages**

- **Pickup points** — places a customer can be picked up from (name, time, directions), optionally required; chosen at checkout and kept on the booking as booked. See [Create a trip → Pickup points](/trip-creation#pickup-points).
- **Accommodation options** — hotel categories or room types with an extra price per person or per booking; the first is preselected. See [Accommodation options](/trip-creation#accommodation-options).
- **Price by group size** — a per-person price for group-size ranges on trips priced per person. See [Price by group size](/trip-creation#price-by-group-size).
- **Custom booking link** (book on another site) and a **trip code** (`{{trip_code}}`). Trips migrated from Yatra 2.x with an external booking URL use it again. See [Custom booking link](/trip-creation#custom-booking-link).
- **Altitude profile** — a highest altitude per itinerary day; with two or more, an altitude chart above the itinerary and in the itinerary PDF.
- **Weather forecast** (7 days, trip start location, Open-Meteo) and **recently viewed trips** (`[yatra_recently_viewed]`, kept in the visitor's browser) — both off by default. See [Settings → General](/settings#weather-forecast).

**New — checkout**

- **Travel insurance** (Settings → Payment → Travel Insurance): per traveller, a percentage or per booking; the customer says yes or no, a "no" is recorded too, a trip can opt out. See [Payments → Travel insurance](/payment-settings#travel-insurance).
- **Booking fee** (Settings → Payment → Booking Fee): fixed or a percentage, its own line; coupons, tax and deposits include it. See [Payments → Booking fee](/payment-settings#booking-fee).
- **Age limits checked** against travellers' dates of birth (`yatra_enforce_trip_age_limits` turns it off). See [Age limits](/trip-creation#age-limits).
- **Checkout progress bar** (Trip & date → Your details → Payment → Confirmation).
- **Enquiry form questions** (Settings → Booking → Enquiry Form): your own questions, answers added to the enquiry message. See [Bookings → enquiry questions](/booking-settings#add-your-own-questions-to-the-enquiry-form-3-3).

**New — payments**

- **Cheque** at checkout, with payee and postal address on the confirmation page, invoice and booking email. Unpaid cheque bookings are not cancelled by the booking expiry. See [Payments → Cheque](/payment-settings#cheque).
- **Bank Transfer: several accounts, each for a currency**; a booking shows the accounts for its currency.
- Settings → Payment lists Yatra Pro 3.3's regional gateways.

**New — emails**: your **logo and brand colour** in Yatra's emails (Yatra → Email → Delivery), and the merge tags `{{pickup_point}}`, `{{pickup_time}}`, `{{pickup_point_details}}`, `{{accommodation}}`, `{{travel_insurance}}`, `{{trip_code}}` (plus `{{departure_guides}}` with Pro's Guides & Resources). See [Email → Email branding](/email-settings#email-branding-logo-and-brand-colour). The booking confirmation email also lists the customer's pickup point, accommodation and travel insurance answer when the trip uses them.

**New — integrations**

- **Settings → API Access**: API keys (WordPress application passwords for a user you choose, shown once, revocable; need HTTPS) and an embed snippet to show your trips on other websites. See [REST API → API keys](/api-reference#api-keys).
- **SliceWP affiliates**: a pending commission for bookings an affiliate referred, approved when paid, rejected when cancelled or refunded. See [SliceWP affiliates](/slicewp).

**Fixes** — the checkout summary dropped the booking fee and other added lines when it refreshed (the total was right); gateway settings lost line breaks in multi-line fields; `{{booking_custom_fields_html}}` printed Yatra's internal availability snapshot as JSON.

**Developers** — new hooks listed in [Hooks & filters → Yatra 3.3 additions](/hooks-filters#yatra-3-3-additions).

### 3.2.0 — 23 November 2026

Feature release. Safe to update. If you use Yatra Pro, update it to 3.2 as well — several Pro 3.2 features need Yatra 3.2 and switch on once both plugins are on 3.2. Three behaviour changes to know about: coupon limits are now enforced, Pay Later bookings are no longer auto-cancelled, and Yatra's CSS/JS no longer load on every page.

**New — booking workspace** ([Manage a booking](/booking-workspace))

- **Record payment** (bank transfer, cash, card terminal, cheque): the balance and payment status update, and the receipt email goes out if it is on. It refuses more than the balance due — use **Adjust price** first if the customer owes more. A payment that pays a pending booking in full confirms it, under the same Auto-Confirm setting as online payments.
- **Adjust price**: a discount or surcharge with a reason.
- **Refund** on each payment, recorded in the booking's ledger. For **PayPal** (Advanced mode) it can also send the money back through PayPal in one step (Stripe too, with Yatra Pro 3.2). If the provider refuses, nothing is recorded. PayPal refunds now use the payment's currency (they were always requested in US dollars).
- **Payment link**: ask the customer to pay any part of the balance. Works once, expires after 14 days, can be cancelled or emailed straight away, no login needed. Needs an online payment method; open links can't ask for more than the balance together.
- **History & notes**: every payment, refund, status change, email, price change, edit and automatic cancellation, plus internal notes.

**New — CSV exports**: the bookings list (with its filters), the customer list, and a **departure manifest** (Departures → a departure → Download manifest). Formula-like cells are neutralised.

**New — Settings → Labels**: rename customer-facing texts ("Book Now" → "Reserve") on the site, booking pages and emails, including Yatra Pro's texts. See [Settings → Labels](/settings#labels).

**New — Tools → WP Travel Engine**: import WP Travel Engine trips, itineraries, FAQs, prices, images and taxonomies, with a dry-run scan, batches and resume. Bookings aren't imported. See [Import from WP Travel Engine](/import-wp-travel-engine).

**New — 12 more blocks, 3 block patterns and 13 Elementor widgets** (16 blocks in total). See [Blocks and Elementor widgets](/blocks).

**New — WPML and Polylang support**: trip pages, listings, booking flow and My Account in every language; trip texts, terms, customised customer emails and payment method names translated on the string-translation screen; customer emails in the booking's language. See [Multilingual sites](/multilingual).

**New — Bank Transfer is free** (it was a Yatra Pro gateway). Bank details now also appear in the booking email. Existing bank details are kept.

**New — My Account**: customers can complete or correct traveller details after booking (until the travel date), and can **ask** to change or cancel a booking — nothing is cancelled until you do it. Settings → Booking → Changes & Cancellations. See [What customers can do in My Account](/booking-settings#what-customers-can-do-in-my-account).

**New — Booking Cutoff per departure date**: once a date is inside its cutoff it is no longer offered on the trip page. See [Availability → Booking cutoff per date](/availability#booking-cutoff-per-date).

**Fix — coupon limits weren't enforced.** *Usage limit* now counts the bookings that used the code (cancelled ones don't count); *Uses per customer* and *First-time customers only* are checked when the booking is submitted.

**Fix — Pay Later bookings were cancelled after 24 hours** for being unpaid. They never are now, and *Auto-confirm Pay Later bookings* (on by default) is honoured under the default Auto-Confirm mode.

**Performance — assets only on Yatra pages.** Yatra's CSS and JavaScript (about 850 KB) load only on Yatra pages and pages showing a Yatra shortcode, block or widget. `add_filter('yatra_load_frontend_assets', '__return_true');` restores the old behaviour. See [FAQs](/faqs#why-don-t-yatra-s-styles-load-on-a-page).

**SEO** — trip pages describe the price (Product + Offer) even before reviews, and the trip itself (TouristTrip with duration and itinerary).

**Other fixes** — admin-created bookings saved in USD on non-USD stores (existing ones corrected once); My Account counts and totals; "Pay Remaining Balance" hidden when only offline methods are on; the booking calendar offering dates past their cutoff; reports missing bookings; Mollie and Paystack (Pro) payments not recorded on return; mobile layout fixes on the booking bar, confirmation page and Booking Card block; clearer customer and admin wording. Full list in the plugin's `readme.txt`.

**Developers** — new hooks for prices, multi-booking checkout, emails and multilingual sites; the bookings endpoint accepts `created_from` / `created_to`. See [Hooks & filters → Yatra 3.2 additions](/hooks-filters#yatra-3-2-additions).

### 3.0.16 – 3.1.3 — selected changes

The notes below were written as "next release" items and shipped across 3.0.16 – 3.1.3. The complete per-version notes are in the plugin's `readme.txt`.

**Change — booking-form answers in emails read like the booking page**

- Merge tags for booking-form answers — the `contact_…`, `emergency_…` and `lead_traveler_…` tags and `traveler_custom_fields_html` — printed the stored value: a dropdown's internal value (*spouse*, *gluten_free*) and country codes (*DE*). They now print what the booking page shows: the option's label (*Spouse/Partner*, *Gluten Free*, translated like on the booking form) and the country name (*Germany*). `traveler_custom_fields_html` also uses each field's own label (*Dietary Requirements* instead of *Dietary*). Free-text answers are unchanged.

**New — notes on excluded dates and periods**

- In a recurring availability rule, each excluded date or period now has an optional note — *Easter break*, *guide on leave* — so the team can see why it's closed. Notes are admin-only (never shown to customers), plain text, up to 200 characters. Existing exclusions are unchanged and simply have no note.

**Fix — admin calendars always started the week on Sunday**

- The availability calendar and the admin date pickers ignored *Settings → General → Week Starts On*; the frontend already honoured it. They now start on the configured day, with translatable weekday names.

**Fix — late bookings never got the trip reminder**

- The daily reminder only picked bookings travelling *exactly* the configured number of days out, so a booking made or confirmed inside that window — booked 1 day before a 3-day reminder, say — never got one, and neither did a booking whose reminder day WP-Cron missed. The sweep now reminds every eligible booking travelling between today and the reminder day that hasn't had its reminder yet, once each. A late reminder states the real number of days left.
- **Resend email → Trip reminder** now sends the same email as the automatic one (including the outstanding-balance block), and reports an error instead of "sent" when the Trip reminder email is switched off.

**Change — Google Calendar settings no longer show "Sync Departures"**

- The switch never created anything: departures reach the calendar through **One event per departure**, which is built from bookings. The Sync Bookings description now says so. See [Google Calendar](/modules/google-calendar).

**Fix — empty `ItemList` in the archive pages' structured data**

- The trip archive and the destination, activity and trip-category listings printed `CollectionPage` JSON-LD with a hardcoded empty `ItemList` (`"numberOfItems": 0`), even when the page showed cards. The list now holds the cards actually shown — each with its URL, name and position — following filters, sorting and pagination (page 2 continues from position 11). A page with no results leaves `mainEntity` out instead of printing it empty. SEO titles, meta descriptions, canonical URLs, robots directives, prev/next links and sitemaps are unchanged. New filter [`yatra_seo_collection_page_schema( $schema, $page_type, $items )`](/hooks-filters#seo-structured-data) to change or remove the item list.

**New — download a booking's invoice from the admin**

- The booking **Actions** menu and the booking detail page gain **Download invoice**. Yatra already generated booking invoices as PDFs (and still brands them through White Label <span class="pro-pill">PRO</span>) — only the payment invoice was reachable from the admin, so a booking with no recorded payment (bank transfer, pay later) had no route at all. Its invoice renders as a pro-forma with the gateway's payment instructions. Both invoice endpoints now also accept Yatra's `yatra_view_bookings` capability, so Team <span class="pro-pill">PRO</span> staff can use it without `manage_options`.

**Fix — invoices named the payment gateway by its slug**

- Invoices, the payment-received emails and the booking confirmation page showed a prettified gateway id — *Bank Transfer* — instead of the **Gateway Title** the operator set in *Settings → Payment* and the customer saw at checkout (*Bank Transfer (IBAN, 3 working days)*). A Stripe capture even emailed the customer the literal slug *stripe*. All of them now use the same title, via the new `yatra_payment_gateway_label()` helper; a payment recorded by hand keeps whatever method was typed, and a gateway that is no longer registered still falls back to the prettified id.

**Fix — adding an availability date asked for the same values every time**

- *Trips → Availability → Add date* required a **departure and arrival time** for every single-day trip, even though times are only meaningful for day tours that run **multiple time slots** (where the time says which slot the date overrides). They are now required only when the trip has that setting on — and the arrival time is optional throughout — matching what the booking, capacity and display layers already do with a date that has no time.
- **Max capacity** is now pre-filled from the trip's *max travellers* on a new date instead of being left empty, so it doesn't have to be retyped for every date (still editable per date, and still stored explicitly — an empty seat count means *sold out* to the availability layer, so it is deliberately not left blank).
- Tip: a day tour running on a regular pattern is better served by *Availability → Recurring Rules*, where the departure time and capacity are set once for every generated date.

**Fix — "per person" shown next to a per-group price**

- A traveller category priced **per group** (a flat price for 1–N people) was labelled *per person* next to the trip's headline price (sidebar), in the availability card header, and on the destination / activity trip cards — while the traveller row on the same card correctly said *per group (1-2 pax)*. Customers read a €1,100 group price as €1,100 per person. The unit now follows the category the displayed amount comes from (`TripPricingService::resolveDisplayPricing()` / `resolveCardPricing()` return `price_unit` and `price_unit_label`), so a per-group price reads *per group (1-2 pax)* everywhere; per-person and regular-priced trips render exactly as before. The card header also stops dividing a group price by the number of travellers when travellers are changed (it showed "€550 per group" for two people). New filter `yatra_price_unit_label( $label, $unit, $priceType )` for custom wording such as *per tour*.

### 3.0.15 — 15 September 2026

Backward-compatible feature + fix release. Safe to update — **no existing site changes behaviour on upgrade.**

**Auto-Confirm Bookings is now a 3-way choice**

- The old on/off *Auto-Confirm Bookings* toggle becomes a three-way setting (`auto_confirm_mode`): **Don't auto-confirm** (`none`), **Auto-confirm online payments only** (`online`, the new default for fresh installs), and **Auto-confirm all** (`all`). See [Settings → Auto-Confirm modes](/settings#auto-confirm-modes).
- **What existing sites get.** A site that had the toggle **on** maps to `all` — identical behaviour. A site that had it **off** maps to `online` — identical for PayPal, the synchronous gateways and every *full* payment (3.0.14 already confirmed a payment that settled the balance in full). The **one** change is for sites with it off that take a **deposit / partial payment through Stripe, Razorpay or T-Bank**: those Pro gateways used to confirm the booking regardless of the setting, and a deposit now leaves it *Pending* until the balance is paid — which is the bug this release fixes. Choose **Auto-confirm all** to keep deposits confirming, or **Don't auto-confirm** to hold every booking for manual review (previously impossible, because *off* still confirmed full online payments).
- Because a deposit booking may now sit as *Pending* until the balance is paid, the **pre-trip reminder** now also goes to pending bookings that have paid a deposit (it already includes the outstanding-balance note); previously only confirmed bookings were reminded. Unpaid pending bookings are still not reminded. A pending deposit booking keeps its seat and is never expired by the unpaid-booking cleanup (that only touches bookings with no payment at all).
- Under `online`, only a payment that settles the balance **in full** confirms the booking; deposits / partial payments and offline methods (bank transfer, pay-later) stay *Pending*.
- Developers can override the decision per booking with the [`yatra_confirm_booking_on_payment`](/hooks-filters#payments) filter.

**Fix — payment gateways ignored the Auto-Confirm setting**

- Several gateways (Stripe, Razorpay, Mollie, Paystack, TBank in Pro; and the client-side *complete payment* endpoint used by Square) force-confirmed a booking on a successful payment **regardless** of the Auto-Confirm setting. They now honour the mode consistently, matching PayPal and the synchronous-gateway path.

**Fix — confirmation email missing when an online payment auto-confirms**

- When a booking was auto-confirmed by a gateway payment (Stripe, PayPal, …), the customer received no **"Booking confirmed"** email — that email was only sent when an admin confirmed the booking manually. Gateway auto-confirmations now send it (and fire the `yatra_booking_status_changed` action, so Pro Email Automation `booking.confirmed` sequences run too).
- **Existing sites, please read:** this is a *new* customer email for every auto-confirmed online booking, and any `booking.confirmed` automation sequence, webhook or WhatsApp template you already have will now run for those bookings as well. If you had worked around the missing email with a *Booking Created* email or sequence worded as a confirmation, customers may now receive both — review those templates before updating. On Pro sites the email is the **Booking Confirmed** template under Email → Templates and can be switched off on its own. On free-only sites it renders through the **Booking Confirmation** template, whose on/off setting is shared with the "booking received" email — turning that off silences both.

**Fix — "Resend confirmation email" used the wrong template**

- The admin **Resend → Booking confirmation** action always resent the initial "booking received" email. For an already-confirmed booking it now resends the **"Booking confirmed"** email (matching the automated one); pending bookings still resend the "received" email.

**Fix — pre-trip reminder emails were not being sent at all**

- Two separate faults stopped it. The booking query referenced a `currency` column on the trips table that does not exist, so the database rejected it and the cron found zero bookings to remind. Underneath that, **the reminder cron was never scheduled and had no handler at all** — the code that wires it up was never called — so even a working query would have sent nothing. Both are fixed: the query no longer references the phantom column, and the event is scheduled (daily) and handled. **Existing sites:** customers will start receiving the pre-trip reminder again — check the *Trip Reminder* template under Settings → Emails is worded the way you want before updating. Set **Booking Reminder (days)** to `0` to keep it off.

**Fix — cancelling a booking notified nothing**

- `yatra_booking_cancelled` is the action Google Calendar, the Pro `booking.cancelled` webhook and the WhatsApp cancellation template all listen to — but nothing in Yatra ever fired it. Only a cancellation arriving from an OTA (Channel Manager) did, so cancelling a booking in the admin removed no calendar event, sent no WhatsApp message and delivered no webhook. It now fires on every transition to *cancelled*, from the admin, the customer's own cancellation and the unpaid-booking sweep alike. The OTA path is untouched, so it cannot fire twice.
- A separate `yatra_booking_expired` action distinguishes "the customer never paid" from an ordinary cancellation.
- **Existing sites, please read:** cancellations will now reach these integrations for the first time. If you use Google Calendar sync, cancelled bookings start being removed from the calendar; if you have a WhatsApp cancellation template or a `booking.cancelled` webhook, they start firing. Review those templates before updating.

**Fix — "Booking Expiry (hours)" never expired anything**

- <span class="screen-path">Settings → Booking → Booking Expiry (hours)</span> (default 24) is documented to auto-cancel unpaid bookings, but the sweep was **never scheduled and had no handler** — the same missing wiring as the reminder above — so unpaid bookings sat in the list indefinitely and had to be cancelled by hand. The sweep now runs hourly and honours the setting (`0` disables it; developers can also disable it with the new `yatra_auto_expire_bookings` filter).
- **Existing sites are protected from a mass cancellation.** The first run only records an activation date; bookings created before that moment are never expired, however old they are. Only unpaid bookings taken from that point on are cancelled once they pass the expiry window. Deposit-paid, confirmed and unverified-guest bookings are never touched.
- Both sweeps now read the **site's own clock**. The expiry threshold and the reminder's target day were derived from PHP's clock (UTC in WordPress) while booking dates are stored in site-local time — so a site at UTC-5 expired unpaid bookings five hours early, and reminders could target the wrong day near midnight. Sites running on UTC are unaffected.
- The hourly sweep is **batched** (200 bookings a run, oldest first). It emails each customer, so an unbounded run could have tried to send hundreds of emails in a single cron request; a backlog now drains over successive runs instead.
- Deactivating the plugin clears its booking cron events instead of leaving them orphaned in WP-Cron; they are re-scheduled automatically when it is active again, and the expiry activation date survives.
- Expiring a booking now also **releases its departure seat**. The sweep wrote the cancellation directly instead of going through the normal cancel path, so the seat stayed reserved — a departure could slowly "sell out" to bookings nobody ever paid for. It now unlinks the departure and decrements the booked count exactly as an admin cancellation does.

**Fix — the Duration (Hours) field could not be saved**

- The trip form showed *Duration (Hours)* for single-day tours, but its save request never included the field, so whatever was typed was dropped on the client and the field reloaded empty — which meant the new "8 hours" display could not actually be used. The request now carries it. Switching a trip back to multi-day clears any stored hours (the form sends `0`, not nothing) so a week-long trip can never inherit an old hour value.

**Fix — Departures "Upcoming" filter hid full departures**

- The **Upcoming** filter on the Departures page only showed future departures that still had a seat free — a departure that had sold out silently dropped out of Upcoming (its stored status flips from `upcoming` to `full`). **Upcoming now lists every future departure** regardless of capacity: available, partially booked, or full.
- Capacity is now its own **Availability** filter — **Available**, **Partially Booked**, or **Full** — which combines with the status filter instead of replacing it. It is computed from the live booked count against capacity, so it stays correct even if the daily status cron has not run yet. See [Departures → Filters](/departures#status-filter-pills).
- API: `GET /departures` and `GET /trips/{id}/departures` accept a new optional `availability` query parameter (`available` \| `partial` \| `full`); `status=upcoming` now includes full departures, while `status=full` is unchanged for existing integrations.
- The Departures list is now genuinely paginated. `page` / `per_page` were previously ignored — every matching row came back on every "page" and `meta.total` was just the size of that response. They are now honoured server-side (only when `per_page` is sent, so integrations that never paginated still receive every row), and `meta` reports the true `total` plus `page`, `per_page` and `total_pages`. **Integration note:** a client that *sent* `per_page` but relied on getting every row back now receives exactly the page it asked for — drop the parameter or page through `total_pages`. Likewise `status=upcoming` now includes full departures, and a `search` term is now applied instead of ignored.
- The Departures **search box now works**. The term was sent to the server but never applied, so typing anything returned the unfiltered list. It now matches the departure date (start or end) or the notes, and combines with every other filter, the tab counts and pagination. Also available to integrations as the `search` query parameter on both departures endpoints.

**Fix — account email-change events missing from the email registry**

- The merge-tag registry now defines `account.email_change_request` (sent to the *new* address with the confirmation link) and `account.email_changed` (security notice to the *previous* address), alongside the existing `account.email_verification`. Both were already sent, but the registry didn't know them — which is why Yatra Pro's template editor rejected their templates with **"Invalid event key"** (see the Pro notes below).
- New `{{new_email}}` merge tag for those two events; `{{verification_link}}`, `{{intro_paragraph}}` and `{{footer_note}}` are now offered on the account events that actually supply them.

**Fix — "Payment not completed" notice could not be translated**

- The notice shown after a cancelled gateway payment (*"Payment not completed. Your payment was cancelled and no charge was made…"*) was written translatably but never made it into the plugin's translation catalog (`yatra.pot`), which had not been regenerated since before the notice was added — so Loco Translate, Poedit and translate.wordpress.org never offered it. The catalog is regenerated with this release and now includes it, along with every other string added since.

**Fix — admin screens can now be translated**

- The React admin (Bookings, Departures, Settings, …) already went through WordPress's `wp.i18n`, and its strings were already in the catalog, but the bundle was never registered with `wp_set_script_translations()` — so a translation you made in Loco Translate or received from translate.wordpress.org never reached the admin UI. It is registered now; WordPress loads `yatra-{locale}-{hash}.json` from the plugin's `i18n/languages/` or `wp-content/languages/plugins/` (Loco generates that file automatically when you save a translation).

**New — Configurable booking horizon**

- The storefront previously offered dates no more than **12 months ahead**, hard-coded — a trip with an *Available To* date further out was silently cut off in both the date picker and the month list. **Settings → Booking → Booking horizon (months)** now controls it (1–36; default **12**, so nothing changes until you raise it). A trip's own *Available To* still wins when it is earlier. Long horizons make flexible-booking trips (no dates or rules configured) generate more dates per page, so raise it only as far as you sell. REST clients that pass their own `to_date`, admin previews and the Pro OTA inventory sync are unaffected. Developers: `yatra_availability_horizon_months` filter.

**Fix — Day trips with an hour duration showed "1 Day"**

- A trip set up as a **single-day tour with a duration in hours** (e.g. 8 hours) already showed *8 hours* on the trip card, the quick facts and the checkout summary, but several places still printed **"1 Day"**: the single-trip hero badge, the availability date cards, the *Similar Adventures* cards, the booking-confirmation page, the confirmation email, the saved-trips list, and the travel voucher / itinerary PDF. All of them now show the hour duration instead. Trips without an hour duration — every existing trip — keep their exact day / night wording.
- Only a **positive** hours value changes anything: `duration_hours` is empty on every trip created before 3.0.14 and on every multi-day trip, so day-based trips are untouched. Sites whose upgrade has not yet added the `duration_hours` column keep working — the queries that read it check for the column first.
- Saving a trip also clears the hours value whenever the trip is multi-day. Previously that was enforced only when the request carried the trip type (as the trip form always does); a partial API update that changed just the duration could leave an hour value stranded on a multi-day trip, which would now read as *8 hours* on the storefront. A duration of more than one day clears it too.

**New — Listing Card Layout (compact trip cards)**

- A new **Settings → Design → Listing Card Layout** option renders trip cards in a compact, Booking.com-style layout so mobile listings show more trips per screen. Choose **Standard**, **Compact (mobile only)**, or **Compact (everywhere)** from an illustrated selector.
- Applies to archive / taxonomy pages, the `[yatra_trip]` / `[yatra_tour]` shortcode, and the **Trip** block, and respects the visitor's Grid / List toggle. Any single shortcode or block can override the site default with its own `card_layout` attribute / **Card layout** control. Opt-in and additive — existing sites keep the Standard card.

**New — Quick status changes for enquiries**

- The Enquiries list's ⋮ menu gains **Mark as Completed**, **Mark as Closed** and **Mark as Spam**, so an enquiry can be handled from the list instead of being opened in edit mode. Each is hidden when the enquiry already has that status, needs the same *respond to enquiries* capability as **Edit**, and changes only the status — message, notes and response history are untouched. Not offered in the Trash view. See [Enquiries → Row actions](/booking-settings#row-actions).
- **Mark as Closed** is also available as a bulk action, and `PUT /enquiries/bulk` accepts the matching `mark_closed` action. Existing bulk actions are unchanged.

**Fix — "Mark as Completed" bulk action did nothing**

- Choosing **Mark as Completed** in the Enquiries bulk dropdown and confirming it closed the dialog and cleared the selection without sending anything to the server — the confirm handler only submitted delete / spam / trash. It now applies whichever action was chosen and reports success or failure.
- The enquiry status tab counts also refresh after bulk actions, quick status changes, responding and deleting; they previously kept showing pre-action numbers until the page was reloaded.
- The bulk confirmation dialog now names the action in a translatable sentence ("Are you sure you want to apply *Mark as Completed*…") instead of an untranslatable string showing the raw `mark_completed` slug.

**Fix — every Enquiries status tab showed 0**

- The counts on the **All / New / Pending / Responded / Completed / Converted / Closed / Spam / Trash** tabs were always **0**, however many enquiries existed. The screen read the counts from the wrong level of the stats response, so each one resolved to nothing. The tabs now show the real totals (and update as you change statuses).
- Enquiries whose status is *Read* or *Archived* — reachable through the REST bulk endpoint — now show a translated badge instead of the raw status slug.

**Fix — an enquiry submission containing a "subject" field returned a server error**

- The enquiry writer mapped a `subject` field onto a column the enquiries table has never had, so the database rejected the whole insert. Any submission to the public `POST /enquiries` endpoint that included `subject` — a custom form, a third-party integration, a tweaked theme template — failed with a **500** that echoed the raw database error back to the visitor, and an admin update carrying the same field failed with "Failed to update enquiry." `subject` is now ignored (as it always was when reading), and a rejected insert returns the normal friendly error instead of a server error with database details. Yatra's own enquiry forms never sent the field and are unaffected.

**New — booking form read per trip (groundwork for Pro form conditions)**

- `yatra_get_booking_form_config( $trip_id )`, `SettingsService::getBookingFormConfig( $trip_id )` and the `yatra_booking_form_config` filter (now `($config, $tripId)`) let the checkout, the AJAX date-pricing re-render, server-side required-field validation, the booking detail screen and the admin booking form read the form **as the booked trip uses it**. Without Pro nothing changes — the same global form comes back. The Pro **Dynamic Form Field** module uses this for per-trip form versions; see [Settings → Conditions](/settings#conditions-—-per-trip-versions-of-a-form-pro).
- New endpoint `GET /yatra/v1/settings/booking-form[?trip_id=N]` (readable by anyone who can view or edit bookings) returns the form a trip uses; the booking detail and admin booking form now label fields from it.
- The Settings → Booking Form editor gains the **Conditions** button and popup, rendered only while the Pro module is enabled. Email merge tags now cover fields that only exist inside a condition.

**New — `trip_id` in booking email variables**

- Every booking email's merge variables now include `trip_id` (the booked trip's id, `"0"` when none). Pro Email Automation uses it to pick a trip-specific override template; it is also usable as `{{trip_id}}`. Nothing changes for sites without overrides.

**Fix — Booking Form settings were saved without sanitising**

- `SettingsController::sanitize_setting()` routed `booking_form_config` through the generic array branch before its structured sanitiser could run, so the sanitiser was unreachable: an unknown field type, width or any extra key was stored verbatim. Saves now go through `sanitize_booking_form_config()`. Existing configurations round-trip unchanged (the only clean-up is stale dropdown `options` left on fields that were later changed to a non-dropdown type).

**Fix — partial payments sent the "Payment Received" email instead of "Partial Payment Received" on Pro sites**

- The customer payment email chooser only used the part-payment template when the free plugin's own "Partial Payment Received" toggle was on. On a Pro site that toggle is never touched — the Email → Templates switch enables the Pro template row — so every deposit or instalment went out as the full "Payment Received" email (event `payment.received`) even with the Pro "Partial Payment Received" template switched on. The chooser now also treats an active Pro "Partial Payment Received" template as enabled (via the existing `yatra_pro_email_automation_owns_transactional_type` filter, Pro ≥ 3.0.10), so a payment that leaves a balance sends `partial_payment_received` / `payment.partial_received`; a payment that settles the balance still sends "Payment Received"; switching the Pro partial template off falls back to "Payment Received" as before. Applies to gateway payments, admin-recorded payments and *Resend → Payment confirmation*. Free-only sites are unaffected (the part-payment template there depends on Pro Flexible Payments anyway). Sequences, webhooks and WhatsApp already split the two events correctly.

**Fix — "Resend → Booking confirmation" on a completed booking sent the pending-wording email**

- A completed booking was necessarily confirmed before it travelled, so the resend now sends the "Booking confirmed" email for `completed` as well as `confirmed`; pending / processing / on-hold bookings still get the "booking received" email.

**Fix — language metadata on trip pages was always English**

- Trip pages printed `og:locale="en_US"`, `<link rel="alternate" hreflang="en-US">` and `"inLanguage": "en-US"` (JSON-LD) as fixed strings, so a German site sent `<html lang="de-DE">` together with English signals to Google and social previews. All three are now derived from WordPress's own locale at render time (`get_locale()`, read through the `locale` filter, so WPML / Polylang per-page languages are honoured too), reduced to language + region: a site set to *Deutsch (Sie)* (`de_DE_formal`) gets `de_DE` / `de-DE`, not `de_DE_formal`, which Facebook and Google would reject. English sites see no change.

**Fix — empty 360° tour / video modals injected into every page**

- `tour-viewer.js` and `video-player.js` built their modal markup (`#yatra-tour-viewer-modal` with an empty `h3.yatra-tour-viewer-title`, and `#yatra-video-player-modal`) into `<body>` the moment the script loaded — on every front-end page, including ones with no trip content — so themes had to strip them with custom code. Both modals are now created on first use (`view()` / `play()`); the public `window.YatraTourViewer` / `window.YatraVideoPlayer` API is unchanged and `close()` before any open is a safe no-op. Also: YouTube *Shorts* URLs now embed correctly in the video player.

**Fix — a manually recorded payment was not applied to its booking**

- *Payments → Add New Payment* defaulted to **Pending** and offered a **Partial** status that the payments table does not have (it was stored empty, or rejected on MySQL strict mode). Only *Completed* payments count, so a deposit recorded by hand left the booking's paid amount and balance untouched and triggered nothing. The form now defaults to **Completed** (money received), the bogus *Partial* option is gone, each status explains what it does, and the API refuses unknown statuses instead of storing them silently. `POST /payments` also now answers `400` (not `201`) when the service reports a failure such as an unknown booking.
- When a manual payment **becomes** completed — recorded as Completed, edited to Completed, or *Mark as Completed* on the list — Yatra now fires `yatra_payment_completed` with the same array payload the gateways use, so the same things happen as after an online capture: the customer/admin "payment received" emails (partial or full depending on the remaining balance), Pro Email Automation's `payment.partial_received` / `payment.received`, webhooks, WhatsApp, and Scheduled Payments retiring pending charges when the balance is settled. It fires once per transition, never on a re-save of an already completed payment. The existing `yatra_send_manual_payment_emails` filter still suppresses the emails (the event is passed `send_emails => false`); the event itself always fires.
- The booking detail page gains a **Payments** card listing every payment recorded against the booking (amount, method, date, reference, status).

**Fix — storefront date-pricing request returned HTTP 500**

- `GET /trips/{id}/date-pricing` called a repository method removed in an earlier refactor (`TripRepository::countDeparturesByDate()`), a fatal error on trips with date-specific departures. It now uses the availability repository's `countAvailableDeparturesByDate()`.

### 3.0.5

Routing, FSE compatibility, and bug-fix release. **Strongly recommended** for any site running a block theme. Backward compatible with 3.0.4.

**Full Site Editing (FSE) compatibility**

- **No more 404 chrome on plugin pages.** Block themes were resolving Yatra URLs to `404.html` (with its 404 header template part) because `WP::handle_404()` saw no matching post. Yatra now hooks `pre_handle_404` to opt its routes out of WordPress's 404 logic, so the resolved template is `index.html` / the singular / archive variant — not 404. The visible symptom (404-flavoured header bar on trip / listing / booking / account pages) is gone.
- **Proper template-include flow.** Page handlers no longer `include + exit` inside `template_redirect`. They configure `$wp_query` (virtual `WP_Post`, correct conditional tags) and stash the chosen PHP template in a per-request `PageContext`; a `template_include` filter at priority 99 swaps it in. WordPress's full template-loader pipeline runs, so SEO plugins, caching layers, `wp_head` / `wp_footer` extensions, and theme overrides all work.
- **Site Editor visibility.** Yatra registers virtual block templates (*Yatra: Single Trip*, *Yatra: Trip Listing*, *Destination*, *Activity*, *Booking*, *Booking Confirmation*, *My Account*). Admins can find and edit them under <span class="screen-path">Appearance → Editor → Templates</span>. Saved customisations override the bundled PHP template. The embedded `yatra/page-content` server block renders Yatra's content inside whatever chrome the admin designs.
- **Theme overrides without the editor.** Drop a copy of any Yatra template at `wp-content/themes/{your-theme}/yatra/{template}.php` and `locate_template()` picks it up first — works for classic themes and block themes.

**Per-trip Deposit fields now actually save**

- `TripValidator::sanitize()` previously had an explicit allowlist that included `payment_terms` but **silently dropped** `deposit_amount` and `deposit_percentage`. The fields appeared to save (no error), the DB columns just never received the values. Validator now sanitises all three plus does range validation (amount ≥ 0, percentage 0–100).
- Empty values clear the column (NULL) rather than coercing to 0, so the Pro Flexible Payments filter can correctly distinguish *no per-trip override* from *intentional $0 deposit*.

**Deposit option now appears for per-trip values**

- `templates/partials/booking-form-fields.php` now passes `trip_id` to the `yatra_payment_method_options` filter context. Pro's Flexible Payments module can read it and show the *Pay X% Deposit* radio whenever a trip has per-trip deposit values, even when the site-wide deposit flag is off. Previously the radio only appeared if you globally enabled deposits.

**Filter signatures (additive, backward compatible)**

`$context` is now passed to:
- `yatra_deposit_percentage(int $default, array $context = [])`
- `yatra_partial_payment_percentage(int $default, array $context = [])`
- `yatra_calculate_amount_due(float $amount_due, float $total_amount, string $method, array $context = [])`
- `yatra_payment_method_options(array $options, array $booking_data)` — `$booking_data` gains `trip_id`.

Old callbacks that ignore the new arg continue to work; they just won't see per-trip overrides. See [Hooks & filters → Flexible / Scheduled Payments](/hooks-filters#pro-flexible-scheduled-payments).

**UI polish**

- Booking-page tax line item now uses a proper Feather *percent* icon (the previous SVG had two overlapping paths that rendered as a broken wallet shape).
- The **Deposit & Payment Terms** section on the Trip Edit form is now visible in the free plugin — fields are disabled with a **PRO** badge and an *Upgrade to Pro* / *Activate module* CTA. Operators on the free plugin can now discover the feature instead of finding nothing.

**Internal cleanup**

- Removed unused `app/Core/Template/TemplateRenderer.php` (zero external consumers in Free or Pro).
- Replaced two hardcoded table names in Pro (`{$wpdb->prefix}yatra_trips`, `{$wpdb->prefix}yatra_departures`) with `TripsTable::getTableName()` / `DeparturesTable::getTableName()` — the hardcoded names referenced tables that no longer exist after the `_new_` rename and would surface as *Table doesn't exist* warnings.

**Upgrade safety:** safe to update from 3.0.4.

### 3.0.4

Security and correctness release. **Strongly recommended** if you accept payments. No UI changes — all fixes are server-side and backward compatible.

**Payment-flow security**

- **Server-authoritative amounts.** `POST /yatra/v1/payment/create-intent` now ignores the `amount` and `currency` in the request body when a `booking_id` is supplied — both values are recomputed from the stored booking row. A tampered front-end can no longer pay $1 for a $1000 trip. Mismatches fire a new `yatra_payment_amount_mismatch` action so you can wire fraud monitoring.
- **Booking ownership enforcement.** `POST /payment/confirm` and `GET /payment/status/{booking_id}` now verify the requester is the booking owner, an admin, or a guest with a matching short-lived `booking_token`. Anonymous reads of arbitrary booking IDs return `401`.
- **Idempotent payment recording.** `PaymentRepository::create()` and `handle_successful_payment()` now skip insertion if a payment with the same `transaction_id` already exists for the booking. Reloads, parallel return-to-site + webhook races, and double-clicked confirmations all collapse to a single payment row and a single confirmation email.
- **Cross-booking transaction reuse blocked.** Submitting a successful `transaction_id` against a different booking now returns `409 transaction_mismatch`.

**PDF generation hardening**

- dompdf is now `chroot`'d to `ABSPATH` so a crafted template can no longer read `/etc/passwd` via `file://`.
- Remote fetches restricted to `http://` / `https://` only, with a 5-second timeout, peer-verified TLS, and a `YatraPDF/<version>` user-agent so dompdf-originated traffic is greppable in upstream logs.
- New `yatra_pdf_remote_enabled` filter — return `false` to disable remote loading entirely if your PDFs never reference external images.
- `Content-Disposition` filename now CR/LF-stripped and emits an RFC 5987 `filename*=UTF-8''…` form alongside the ASCII fallback. Closes a header-injection / cache-poisoning vector for PDFs whose filename derives from booking metadata.
- Template renderer no longer uses `extract($data, EXTR_OVERWRITE)` — switched to identifier-validated keys with `EXTR_SKIP` so a malicious data array cannot inject arbitrary local variables into the template scope.

**Migration safety**

- `ItineraryMigration::parseItineraryData()` now passes `['allowed_classes' => false]` to `unserialize()`, blocking PHP object-injection / `__destruct` gadget chains via crafted legacy post meta. Stopped silently swallowing `json_decode` errors.

**Upgrade safety:** safe to update from 3.0.3.x. PHP 7.4+ continues to be supported.

### 3.0.3

The most recent free release. Significant content for both authors and operators.

**Trip catalog and listings**

- New `[yatra_trip_category]` shortcode and **Trip categories** block — list trip categories in the same card layout as destinations, with optional filters and pagination (`trip_category_page`).
- **Featured Priority** filter is now a first-class attribute on `[yatra_trip]` and the Trip block (`featured_priority="featured|new|limited"`). It mirrors the trip form's *Categorization → Featured Priority* value.
- **Difficulty / fitness-level** filter (`difficulty="3,5"`) now works on both shortcode and block.
- The legacy `featured="1"` shortcode attribute is preserved as a back-compat alias for `featured_priority="featured"`. If both are set, `featured_priority` wins.
- Filter rules are centralized in `TripListingFilterBuilder` so the same logic applies to shortcode and block inputs.

**Trip block**

- The legacy "Show only featured trips" toggle was retired. Its behavior is now expressed by setting **Featured Priority = Featured**.
- Existing block instances saved with `featured: true` are auto-migrated to `featured_priority: "featured"` when reopened in the editor.
- Inserter title and labels read **Trip** (registered block name `yatra/tour` is preserved for back-compat with saved posts).

**Card UX (Destination / Activity / Trip Category)**

- The whole card is now a click target instead of just the title text. Implemented via the WAI-ARIA "stretched link" pattern (CSS pseudo-element on the existing title `<a>`) so a single canonical link is exposed to screen readers and crawlers; keyboard focus shows a card-wide outline.

**Enquiry emails**

- <span v-pre><code>{{trip_name}}</code></span> (and other trip merge tags) now resolve correctly when an enquiry is submitted from a single-trip page. The modal posts `trip_id` / `trip_slug` reliably; backend normalizes `tripId` casing and derives `trip_id` from slug or `HTTP_REFERER` when missing.
- `EnquiryService` now eager-loads joined trip data before firing `yatra_enquiry_created` so admin templates and Pro automation receive a complete object.
- Merge-tag regex now tolerates surrounding whitespace (<span v-pre><code>{{ trip_name }}</code></span>).

**Payments admin**

- The *Add / Edit Payment* form's **Booking ID** text field is replaced with a searchable **booking picker** that queries `GET /yatra/v1/bookings?search=…` and matches against booking code (reference), customer name, and email — debounced server-side search with rich rows.
- The *Payment Date* field now uses the shared admin **DatePicker** for visual parity with every other date field in the admin and prevents future-dated payments by default.

**Single trip**

- Group discount discoverability in the sidebar.
- **Similar trips** links respect plain permalinks via `yatra_get_trip_permalink()`.
- Enquiry modal **Send Enquiry** uses `yatra-booking-button` so primary color matches **Check Availability** and global `--yatra-primary` tokens.

**Discounts**

- REST and repository hardening — writable column whitelist, safer updates.

**Upgrades**

- Version-gated free upgrade runner.
- Legacy payment tokens table dropped when applicable (see `Upgrade_3_0_3`).

**Admin / i18n**

- Trip Builder meal plan strings use shared labels.
- Attribute icon picker preserves Font Awesome `provider` after save.
- Front-end Important Info shows translated meal plan labels (`yatra_meal_plan_label()`).

**Upgrade safety:** safe to update from 3.0.2.x.

### 3.0.2.9

- **Mobile booking bar:** Improved sticky booking UI on small screens (date + travelers layout, full-width travelers dropdown opening upward, and reliable click targets).
- **Admin caching:** Fixed service cache invalidation so updates (including SEO fields) reflect immediately when cache is enabled.

Safe to update from 3.0.2.8.

### 3.0.2.8

- **Booking UI:** Added Advanced settings to select **Terms & Conditions** and **Privacy Policy** pages; booking form now links to these pages (Privacy falls back to WordPress Settings → Privacy when unset).
- **Fix (Usage Tracking):** Moved `StatsUsage` into `app/Services` and updated references to avoid case-sensitive autoload issues on Linux hosts.
- **Fix (Gallery Modal):** Hardened gallery modal image URL resolution against LiteSpeed Cache lazy-load placeholders.

Safe to update from 3.0.2.7.

### 3.0.2.7

- **Fix (Gallery Modal):** Improved compatibility with LiteSpeed Cache lazy-load placeholders (base64 `src`) so the modal always opens the real image URLs.
- **Compat (LiteSpeed Cache):** Excluded Yatra hero/gallery selectors from LiteSpeed lazy-load and excluded Yatra trip assets from optimisation where needed.

Safe to update from 3.0.2.6.

### 3.0.2.6

- **Fix:** Composer autoload path was declared as `includes/Admin/` (uppercase) but the directory on disk is `includes/admin/` (lowercase); caused fatal `include` warnings on Linux/cPanel servers (case-sensitive filesystems).
- **License:** Removed stub `LicenseController` from the free plugin — all `/yatra/v1/license/*` routes are now registered exclusively by Yatra Pro's own controller, eliminating any route conflicts.
- **Admin UI (Additional Services):** Added missing **Add New Service** button via the `PageHeader` component on the Additional Services screen.

Safe to update from 3.0.2.5.

### 3.0.2.5

- Admin: add Review + Upgrade notices (React UI + WordPress notices) with smart dismiss scheduling.
- Setup wizard: save step settings when navigating between steps.

### 3.0.2.4

- **REST:** implemented `TripService::permanentDelete()` so `DELETE /yatra/v1/trips/{id}/permanent-delete` no longer fatals (fixes permanent delete from trash and bulk actions).
- **Admin (React):** bulk trip actions rely on `BulkActionToolbar` confirmation only (removed duplicate `window.confirm`); improved bulk dialog copy for `mark_*` actions.

Safe to update from 3.0.2.3.

### 3.0.2.3

- **Admin (React):** moved fullscreen shell CSS into the document head to reduce wp-admin chrome flicker; added HTML/CSS boot splash and `modulepreload` for the admin bundle; primary sidebar navigation uses client-side URL updates so the PHP loading state does not repeat on every screen change.
- **REST:** registered License routes in the API registry so `GET /yatra/v1/license` works on the free plugin (License screen and scripts that probe it).
- **Admin UI:** hardened Departures and Availability trip dropdowns against TanStack Query cache shapes and `/trips` list payloads (fixes `map` / `find` errors when navigating without a full reload).

Safe to update from 3.0.2.2.

### 3.0.2.2

Maintenance / patch release. Safe to update from 3.0.2.1.

### 3.0.2.1

- **Readme:** linked Pro gateways, modules, traveler features, and related mentions to wpyatra.com/pricing throughout the long description, FAQ, and quick links.

Patch release; safe to update from 3.0.2.

### 3.0.2

- **Readme:** reorganized the long description — the **Yatra Pro** section now appears **before** **Blocks and shortcodes** for a clearer Free → Pro → integration flow.

Documentation-only release for the plugin directory listing; no code changes required for existing 3.0.x sites.

### 3.0.1

- Maintenance release: updated WordPress.org banner and directory assets (including screenshots) for the 3.x listing.
- Shortened the plugin short description to meet WordPress.org's 150-character limit so imports are no longer truncated.

### 3.0.0

- **Major release:** redesigned admin experience, streamlined booking and traveler account flows, expanded gateway and module architecture for Pro, and ongoing hardening for production travel sites.
- See [wpyatra.com/yatra-3-0/](https://wpyatra.com/yatra-3-0/?utm_source=docs&utm_medium=referral&utm_campaign=yatra-docs) for the release writeup.
- **Always back up** before upgrading from 2.x; follow migration guidance in [Installation](/installation).

### Earlier versions (2.x)

For 2.x changelog entries, see the plugin's [GitHub releases](https://github.com/MantraBrain/yatra/releases).

## Yatra Pro

### 3.3.1 — 29 November 2026

- **Private Trips**: an unpaid private booking keeps the departure private for the unpaid-booking expiry time (24 hours when that is off), and for good once a payment is received — an unpaid Pay Later or cheque booking no longer closes a departure for ever. Not offered in a Multi-Trip Cart checkout; two checkouts of the same departure at once can't both get through. See [Private Trips](/modules/private-trips).
- **Midtrans**: a total with cents is recorded as paid in full (it stayed "partly paid" by less than one rupiah).
- **PayFast**: a notification for less than the amount asked is not credited. Set a passphrase — see [PayFast](/payment-settings).
- **Countdown & Social Proof**: the popup shows only the first word of the first name.
- **Guides & Resources**: inactive or hidden guides no longer appear in `{{departure_guides}}`.

### 3.3.0 — 28 November 2026

Feature release. The four new modules are on **every Pro plan**, need **Yatra 3.3.0** and stay off until you turn them on. Update Yatra and Yatra Pro in either order.

**New — five regional payment gateways** (needs Yatra 3.2+): Himalayan Bank (Nepal), PayU (India), PayFast (South Africa), Midtrans (Indonesia) and PayHere (Sri Lanka). The customer pays on the gateway's page; a payment is recorded only when the gateway confirms it. Refunds go back through PayU and Midtrans from the booking screen. All five can pay a Multi-Trip Cart. See [Payments → Regional gateways](/payment-settings#regional-gateways-pro-3-3).

**New — [Private Trips](/modules/private-trips)**: the customer can make a departure private at checkout for your per-trip fee; nobody else can then book it.

**New — [Itinerary Downloader](/modules/itinerary-downloader)**: a *Download itinerary (PDF)* button; the PDF goes by email and the visitor is saved in Enquiries with their marketing consent. Rate-limited (3 an hour per email, 10 per IP) with a bot trap.

**New — [Countdown & Social Proof](/modules/social-proof)**: a countdown on the booking card, a "booked N times" badge and a recent-booking popup, from confirmed bookings only.

**New — [Guides & Resources](/modules/guides-resources)**: guide profiles on trip pages; vehicles, rooms and equipment; a schedule that warns before double-booking; `{{departure_guides}}`.

**Fixed — Paystack webhook URL.** Settings → Payments → Paystack showed a URL that doesn't exist; it now shows `/wp-json/yatra/v1/payment/webhook/paystack`. If you pasted the old one into Paystack, replace it.

### 3.2.0 — 23 November 2026

Feature release. Needs **Yatra 3.2** for Currency Switcher, Multi-Trip Cart, Stripe refunds from the booking screen and translated email templates; with an older Yatra those stay off and everything else works as before.

**Changed — Bank Transfer moved to the free plugin.** With Yatra 3.2+, Yatra Pro no longer registers its own copy; your saved bank details are used as before.

**New — [Multi-Trip Cart](/modules/multi-trip-cart)** (Growth and Scale): *Add to cart* beside a departure's Book Now, a Cart page (`[yatra_cart]`), one checkout and one payment for several trips, one booking per trip. Deposits work with Flexible Payments.

**New — [Currency Switcher](/modules/currency-switcher)** (Growth and Scale): visitors see trip prices converted while browsing (`[yatra_currency_switcher]` or the floating switcher, `?currency=EUR` links); checkout, payments, emails, invoices, My Account and the admin stay in your store currency. Rates under Settings → Currency, optionally updated daily.

**New — GetYourGuide on the Supplier API** ([Channel Manager](/modules/channel-manager#getyourguide-supplier-api), Scale): GetYourGuide asks your site for availability and sends reservations (held 60 minutes) and bookings in real time, sharing one inventory with direct bookings. The previous GetYourGuide connector was never usable. Not yet certified by GetYourGuide — run their self-tests in the Integrator Portal when connecting.

**New — MCP server** ([AI Assistant](/modules/ai-assistant#connect-ai-assistants-mcp-server), Growth and Scale): connect Claude Code, Claude Desktop, Cursor and other MCP clients with a WordPress Application Password (needs HTTPS).

**New — Stripe refunds from the booking screen** (with Yatra 3.2), in the payment's own currency.

**Fixed — [Mailchimp](/modules/mailchimp) respects the newsletter checkbox.** Only customers who tick *Subscribe to our newsletter* are added; a new setting adds everyone if you have another lawful basis.

**Fixed — [Abandoned Booking Recovery](/modules/abandoned-booking-recovery)** stops reminding customers who have booked the trip by any route.

**Fixed — [Scheduled Payments](/modules/scheduled-payments) are retried** after a failed charge (24 hours later, up to the attempt limit), as the failure email says.

**Fixed — [Facebook Pixel](/modules/facebook-pixel)**: the browser and Conversions API Purchase events share an event ID, so Meta counts each sale once.

**New — email templates in the customer's language** with WPML / Polylang (with Yatra 3.2). Templates sent to you are not translated.

**Fix — your own "Payment Received" and "Partial Payment Received" templates are now sent.** An admin template on *Partial Payment Received* replaces the standard admin "Payment received" email for a deposit (needs Yatra 3.2). See [Email Automation](/modules/email-automation).

**Fix — Mollie and Paystack payments weren't recorded** (wrong webhook address; a signature check that could never pass). Now recorded from webhooks and, with Yatra 3.2, when the customer returns. Deposits are credited as deposits.

### 3.0.13 – 3.1.3 — selected changes

The notes below were written as "next release" items and shipped across 3.0.13 – 3.1.3. The complete per-version notes are in the plugin's `readme.txt`.

**New — your own text on Google Calendar events**

- *Google Calendar dashboard → Event text* sets the event title, the departure-event title and the booking details with variables, like an email template — the same variables as the booking emails, plus `guest_phone_digits` (the guest's number as digits with country code) for WhatsApp, Signal or Telegram links. Empty fields keep the standard text, so nothing changes until you write a template. See [Google Calendar](/modules/google-calendar).

**New — time zone for Google Calendar events**

- *Google Calendar dashboard → Calendar time zone* sets the time zone tour times are written in on calendar events, separately from the site — a German site selling Los Angeles tours can put events in `America/Los_Angeles`. Named zones only, so daylight saving time is handled. Left on *Site time zone (default)*, nothing changes. Run **Resync Everything** to update existing events.

**Fix — Google Calendar ignored a newly chosen calendar for existing events**

- After changing the Calendar ID, **Resync Everything** kept updating already-synced events on the old calendar, so nothing appeared on the new one. Resync now moves each event to the chosen calendar first (same event, no duplicate), and refuses to move anything when the new calendar can't be reached. Reconnecting the Google account no longer resets a chosen calendar back to the primary one. A **Choose a calendar** list now offers the calendars the connected account can write to.

**Fix — Google Calendar events kept 7/3/1-day reminders after all reminders were removed**

- Removing every reminder under **Event reminders** saved an empty list, but events were still created with reminders 7, 3 and 1 days before the tour. An empty list now means what the dashboard says: the event has no reminders of its own and only the calendar's default notifications apply. Sites that never changed the setting keep 7/3/1. Run **Resync Everything** once to remove the old reminders from existing events.

**Fix — Google Calendar sync buttons gave a misleading message**

- With **Sync Bookings** off, *Sync All Bookings* said "Sync not enabled" and *Resync Everything* "Booking sync is switched off", sending operators to the Sync Departures switch. Both now explain that Sync Bookings is required — and that **One event per departure** gives one event per departure instead of per booking.

**Fix — GA4 server-side events ignored cookie consent, and some were counted twice**

- With **Use Measurement Protocol** on, Yatra Pro sent server-side events whatever the visitor chose in the cookie banner. A banner can't block those, because they go from your server straight to Google. Server-side events are now sent only when the visitor has granted **statistics** consent through [WP Consent API](https://wordpress.org/plugins/wp-consent-api/), which WPConsent, Complianz, CookieYes and others support. Sites without WP Consent API behave as before. New filter [`yatra_ga4_send_server_event( $allowed, $event_name, $event_data )`](/hooks-filters#pro-google-analytics-4). WPConsent users: install WP Consent API alongside it.
- Purchases confirmed by a payment-gateway callback, which carries no visitor cookies, now follow the consent and Google Analytics IDs saved when the booking was created. They respect the visitor's choice and land in the visitor's own session instead of a new "direct" visitor.
- `view_item` and `add_to_cart` were sent by both the browser tag and the server and counted twice. They are now sent by the browser tag only, which also removes a request to Google (up to 15 seconds) that held up trip pages.
- The server purchase is sent once per booking, with the same booking total and transaction ID as the browser purchase, so GA4 merges the two. A deposit and its balance used to be reported as two purchases of each payment's amount; revenue reports now show the booking total once.
- The Google tag now loads after consent plugins have set Google Consent Mode defaults. It previously printed before them.
- [Cookie consent](/modules/google-analytics#cookie-consent-server-side-events) · [How duplicate events are avoided](/modules/google-analytics#how-duplicate-events-are-avoided)

### 3.0.12 — 15 September 2026

Pair with the matching Yatra Free release for the 3-way **Auto-Confirm mode**. Free and Pro update independently, so this Pro release is also safe on older Free versions: with Free 3.0.10–3.0.14 the gateways honour the old on/off toggle (confirm when it is on, or when the payment settles the balance in full); with Free older than 3.0.10 they keep confirming on every payment exactly as before — no fatal, no lost payment.

**Fix — webhooks delivered the wrong booking event**

- `booking.confirmed` and `booking.completed` both listen to Yatra's status-change action, which fires for *every* transition, and nothing checked which status was reached. An endpoint subscribed to **Booking Confirmed** therefore received a delivery when a booking was **cancelled** — and `booking.cancelled` / `booking.expired` never arrived at all. Each event is now delivered only for the transition it names.
- `booking.expired` moves to its own trigger (the free plugin's new `yatra_booking_expired`), so an automatic expiry can be told apart from a manual cancellation — previously impossible, since both land on the `cancelled` status.
- Requires the matching free release for `booking.cancelled` and `booking.expired` to fire; on an older free plugin they simply stay silent, exactly as before.

**New — Scheduled Payments are visible in the admin**

- A new <span class="screen-path">Yatra → Payments → Scheduled</span> screen lists every scheduled balance payment: booking, customer, amount, when it runs, whether it is an **auto-charge** or a **payment link**, and its status — with the last error and attempt count on failures. Filter by status, search by booking reference or customer, and cancel anything that has not run yet. The entry sits under **Payments** (as **Scheduled**) and appears only while the Scheduled Payments module is enabled. See [Payments → The Scheduled Payments screen](/payment-settings#the-scheduled-payments-screen-pro).
- An **Outstanding** tab on the same screen answers the question the schedule table cannot: every confirmed or pending booking that still owes money with *nothing* scheduled to collect it — with the amount due, the tour date, and why it isn't scheduled (no payment yet, balance anchored to the booking date, tour still far off, …). Its row menu can **Send balance payment link**, emailing the customer the same secure pay link the reminder cron uses without waiting for the daily window; the send is recorded as a schedule row, so it shows on the Scheduled tab and cannot be sent twice by accident.
- New endpoints for the same data: `GET /scheduled-payments`, `GET /scheduled-payments/stats`, `GET /scheduled-payments/outstanding`, `POST /scheduled-payments/{id}/cancel` and `POST /scheduled-payments/outstanding/{booking_id}/send-link` (reading requires *view bookings* or *view financial reports*; cancelling and sending require *edit bookings*). They exist only while the module is enabled.

**Fix — schedules outlived their booking**

- Cancelling, refunding or trashing a booking now cancels its scheduled balance payments immediately, and deleting a booking deletes them. Previously nothing cleaned them up: the rows sat at *Scheduled* forever, and a deleted booking left its schedules behind permanently.
- No money behaviour changes — a cancelled or deleted booking was never charged, because the balance is re-checked immediately before every charge and reminder emails already excluded cancelled bookings. What changes is that the new Scheduled Payments list reports the truth instead of showing pending rows that would never run. Rows that already ran (Paid / Failed) are kept as history.

**Gateway auto-confirm consistency**

- Stripe, Razorpay, Mollie, Paystack and TBank now honour the free **Auto-Confirm mode** on payment completion instead of always confirming the booking. Under `none` a paid booking stays *Pending*; under `online` it confirms only when the payment settles the balance in full; under `all` it confirms as before.
- **What existing sites get:** with auto-confirm **on** — identical. With it **off** — full payments still confirm; the one change is a **deposit / partial payment through Stripe, Razorpay or T-Bank**, which no longer confirms the booking until the balance is paid (those gateways used to confirm it regardless of the setting). Pick **Auto-confirm all** to keep the old behaviour for deposits.
- **Scheduled Payments:** a deposit booking paid off in installments now confirms automatically on the installment that clears the balance (under `online` / `all`), instead of remaining *Pending* forever.

**Email Automation — partial vs full payment events**

- A **deposit / partial payment** now fires the **Partial Payment Received** (`payment.partial_received`) automation event; only a payment that settles the balance **in full** fires **Payment Received** (`payment.received`). Previously every payment — including deposits — fired `payment.received`.
- **Upgrade note:** if you built a *Payment Received* automation **sequence** and want it to run for deposits too, add a matching **Partial Payment Received** sequence (the event is in the Trigger Event dropdown). This only affects custom automation sequences — the customer's transactional payment email is unchanged.
- To send a distinct deposit email to customers, enable **Settings → Emails → Partial Payment Received** (`email_template_partial_payment`); left off, deposits keep receiving the standard payment-received email.

**Confirmation email now sent when an online payment auto-confirms**

- When a booking is auto-confirmed by a gateway payment (Stripe, PayPal, Razorpay, …), the customer now receives the **"Booking confirmed"** email and Pro **Email Automation** `booking.confirmed` sequences now fire — previously these ran only for a manual (admin) confirmation, so gateway auto-confirmations sent no confirmation email.

**Fix — "Invalid event key" when editing the account email-change templates**

- Saving the **Account email change request** or **Account email changed** template failed with *Invalid event key*. Both templates are seeded and both emails were being sent, but their events (`account.email_change_request`, `account.email_changed`) were never registered in the event catalog, so the editor's validation rejected them. They now appear in the **Trigger Event** dropdown with their merge tags — including the new `{{new_email}}` — and the templates save normally. Requires the matching Yatra Free update (the events are defined in the free merge-tag registry); on an older free plugin they are simply not listed, as before.

**Stripe — payment-error fallbacks are now translatable**

- When Stripe reports an incomplete or failed payment without its own message, the fallback text shown to the customer (*"Payment not completed."*, *"Payment failed. Please try again with a different payment method."*, *"Additional action required to complete payment."*) was hard-coded in English. It now goes through the normal `yatra-pro` translation system like the other gateways.

**Fix — "Scheduled payment succeeded / failed" notifications never fired, or fired for the wrong booking**

- A successful scheduled (installment) charge fired no action at all, so the **Scheduled payment succeeded** event in Webhooks, WhatsApp and Email Automation could never trigger. A new `yatra_scheduled_payment_success` action now fires and all three consumers are bound to it.
- The existing `yatra_scheduled_payment_failed` action leads with the *scheduled-payment* id, and the Webhook / WhatsApp payload builders took that first integer as the *booking* id — resolving the wrong booking. The action now also carries a context array with the real `booking_id` (existing arguments unchanged), the builders prefer an explicit `booking_id` over a positional integer, and Email Automation now listens to it too.
- **Behaviour change:** endpoints, templates or sequences already configured for these events start firing. See [Hooks → Scheduled Payments](/hooks-filters#pro-flexible-scheduled-payments).
- Found while wiring this up: the **"Balance due now"** figure in the *Scheduled payment succeeded* customer email was understated by one installment (the balance was re-derived after the booking had already been updated, subtracting the charge twice). It now shows the correct remaining balance, and WhatsApp templates receive the same formatted amount / date / balance values as the email instead of blanks.

Requires the matching Free release for per-trip forms to take effect (an older Free plugin never passes a trip id, so every trip keeps the global form — nothing breaks).

**Fix — Additional Services popup markup and script on every page**

- The `#yatra-services-modal` markup and `services-popup.js` were output in the footer of every front-end page. The popup is only opened by the trip page's *Book Now* (via `window.yatraBeforeBooking`) and needs the trip data the free plugin localises there, so both are now output only on single trip pages (`yatra_is_single_trip()`; older free builds without that helper keep the previous behaviour). Other pages lose the dead markup and one script.

**New — Email Automation: Global & Override email templates**

- Email → Templates is split into **Global templates** (the list as before) and **Override templates**. An override is a trip-specific version of a global template — same event and merge tags, its own wording — applied only to bookings on the trips, categories (sub-categories included) or trip types it names. Most specific match wins (trip › category › trip type, then priority); no match → the global template, so nothing changes until an override is created. See [Email → Global & Override templates](/email-settings#global-override-templates-pro).
- Add an override from a global row's **Add override…** action (or **+ Add override**); the popup asks which trips first and starts from a copy. **View as a trip** shows exactly which template each event uses for a trip; the editor has a **Try it with a real trip** card (not saved) that also drives preview / test; Email logs show *Global · Override: name*.
- Covers every booking-bound customer and admin email incl. reminders and scheduled-payment mails. Overrides are stored as ordinary template rows with an empty `event_key`, so an older Pro build never sends them as extra emails. Pairs with Free 3.0.16+ for `trip_id` in variables; on older Free the trip is resolved from the booking id.
- Docs fix: the Email Automation page described sequence audience filters (destinations, customer country, trip type) that the sequence editor does not have; it now documents the real *All trips / Specific trips* filter.

**New — Dynamic Form Field: per-trip versions of each booking form (Conditions)**

- Each form tab in Settings → Booking Form gets a **Conditions** button. A condition is a complete alternative version of that form — its own title, description and field list, edited with the same builder controls — used on the trips it names (individual trips, categories with their sub-categories, or a trip type). Conditions are checked top to bottom, first match wins; trips matching none keep the global form. See [Modules → Dynamic Form Field](/modules/dynamic-form-field).
- At checkout the trip's version is rendered, validated and stored; the locked lead-traveller fields are kept in every version. Disabling the module stops conditions applying; they stay in the saved configuration.
- The resolver runs through `yatra_booking_form_config( $config, $tripId )` and reads the trip's type and categories (ancestors included) from Yatra's own tables; the trip context cache is cleared on `yatra_trip_updated`.

### 3.0.1

The most recent Pro release. Pair with Yatra Free 3.0.3 (or current 3.0.x).

**Dynamic Pricing — admin actions**

- The **Move to Trash** and **Delete Permanently** confirmations on a single rule now actually run (previously stub callbacks did nothing).
- Bulk **Move to Trash** is fixed end-to-end (the rules controller now accepts `status: trash` in both `PUT /rules/{id}` and `POST /bulk-status`).
- Bulk **Delete Permanently** is reachable from the Trash filter.
- Repository statistics expose `trash_rules`; default *Total* count and the *All* tab now exclude trashed rules per WordPress convention.
- Bulk runner uses `Promise.allSettled` and reports partial-success state instead of failing the entire batch on a single bad row.

**Email Automation (enquiry)**

- Defensive fallback in `EmailAutomationService::buildEnquiryVariables()` resolves `trip_name` / `trip_url` directly from `TripRepository` when an enquiry payload arrives without joined trip data (paired with the free plugin's eager-loading fix in `EnquiryService`).
- Prevents <span v-pre><code>{{trip_name}}</code></span> from rendering as *General Enquiry* on enquiry-created emails.

**Version**

- Yatra Pro **3.0.1** (release packaging). Use with Yatra free **3.0.3** or current supported 3.0.x.
- Safe to update from Pro **3.0.0.1** or **3.0.3**.

### 3.0.2

Security and correctness release. Pairs with Yatra free **3.0.4**. **Strongly recommended** if you have any Pro gateway enabled.

**Stripe**

- New webhook handler with proper `Stripe-Signature` HMAC-SHA256 verification (5-minute replay tolerance, key-rotation aware via multiple `v1=` signatures). Subscribe to `payment_intent.succeeded`, `payment_intent.payment_failed`, and `charge.refunded` in your Stripe dashboard. **Webhooks without a configured secret are now rejected** — set the *Webhook secret* field if you rely on Stripe's retry-driven delivery.
- `completePayment()` is now idempotent: a webhook arriving after the user already returned to your site is a no-op. Same `(booking_id, transaction_id)` pair can only ever produce one payment row.
- New actions `yatra_stripe_payment_succeeded`, `yatra_stripe_payment_failed`, `yatra_stripe_charge_refunded` for downstream automations.

**Razorpay**

- `completePayment()` is now idempotent on `(booking_id, transaction_id)` — webhook + return-handler races collapse to a single payment row.

**Partial / deposit payment correctness**

- Stripe and Razorpay no longer force-mark a booking as fully paid when only a deposit was collected. `amount_paid` now accumulates correctly; `payment_status` resolves to `partial` / `paid` based on the remaining balance.

**License & settings hardening**

- `GET /yatra/v1/license` no longer returns the raw license key or the full EDD `server_response` blob. Returns a masked key (last 4 visible) plus a whitelisted subset of expiry / activation fields.
- `POST /yatra/v1/settings` now writes only schema-approved keys via the new `yatra_pro_writable_settings_schema` filter. Unknown keys are reported in the response's `rejected_keys` array instead of silently overwriting arbitrary `yatra_pro_*` options. If you have a custom Pro module that wrote settings via this endpoint, register your keys with the filter.

**Upgrade safety:** update Yatra free to **3.0.4** *first*, then Yatra Pro to 3.0.2. Both are safe from their respective previous patch versions.

### 3.0.3

- **Scheduled payments:** migrate off legacy payment tokens to `gateway_payment_method_id`; Pro upgrade runner and `Upgrade_3_0_0_1` (runs when crossing from below 3.0.0.1).
- **Version:** aligned with Yatra Free 3.0.3 for release packaging.

Safe to update from 3.0.0.1.

### 3.0.0.1

- **Fix:** avoid database errors on sites missing the `zip` column on the customers table (Mailchimp + Facebook Pixel integrations).

### 3.0.0

- Initial release of Yatra Pro
- Added Google Calendar Integration module
- Enterprise-grade architecture with clean code structure
- PSR-4 autoloading and PSR-12 coding standards

## Upgrade strategy

### Patch updates

`3.0.x → 3.0.y`. Safe to update on the live site during a quiet window. The pre-upgrade check is:

1. Take a database backup (most managed hosts auto-backup; verify yours did).
2. Update on a staging or backup site first if you have one.
3. Update on production.
4. Visit **Yatra → Tools → Migration** to confirm any database upgrades ran cleanly.

### Minor updates (planned)

`3.0.x → 3.y.0`. Same as patch but read the changelog for any settings that need adjusting (e.g. a new module that's enabled by default).

### Major updates

`3.x → 4.x`. **Don't** run on production first. Migration steps:

1. Stage on a clone of production.
2. Run the migration tool, validate trips/bookings/customers visually.
3. Test a real booking end-to-end with a sandbox gateway.
4. Once confirmed, schedule a brief maintenance window on production.
5. Backup → update → verify → flush rewrites → unfreeze.

## Where else to track changes

- [WordPress.org Yatra plugin page](https://wordpress.org/plugins/yatra/) — official release dates and download counts.
- [GitHub releases](https://github.com/MantraBrain/yatra/releases) — release notes and downloadable ZIPs.
- [wpyatra.com/blog](https://wpyatra.com/?utm_source=docs&utm_medium=referral&utm_campaign=yatra-docs) — long-form release writeups for major versions.
