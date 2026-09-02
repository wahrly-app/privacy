---
title: Privacy Policy – Wahrly
---

# Privacy Policy – Wahrly

[Terms of Use](terms.md) · [Impressum / Legal Notice](impressum.md) · [Deutsch](datenschutz.md)

Last updated: September 2, 2026

This privacy policy applies to the Android app **Wahrly**
(package ID: `com.wahrly.policies`).

## 1. Data Controller

Robert Peringer  
Ittlinger Hauptstraße 17  
94315 Straubing  
Germany  

Email: FsNaviVfr@gmail.com

## 2. Summary

Wahrly is a record-keeping app for insurance policies. The policy data you
enter (insurer and description, premium, payment interval, main due date,
line of insurance and — if you enter them — the policy number, the notice
period and the expiry date) is stored in a local database on your device.
A document you attach to a policy or to a logged premium — a photo or PDF
of the policy or an invoice, optionally taken with the camera on the spot —
is stored as a file in the app's private storage on the same device (see
Section 3.2). There is no user account, no registration, and no
server/backend of our own. The app itself never transmits your policy data,
or the documents you attach, to the developer or any third party.

**Some of this data can be sensitive.** The line of insurance you pick for
an entry, the name of the insurer and the description you give it can allow
inferences about your health — a health policy, or a policy against
occupational disability, says something about you that a streaming
subscription does not. Under Art. 9 GDPR, data concerning health is a
special category. Wahrly is built so that this data never leaves your
device by any route the app controls: it is recorded because you chose to
record it, it is used only to show your entries and to schedule local
reminders, and there is no account and no server it could be sent to.

Some functions involve third-party services: Google Play Billing is
used to process premium purchases, and the Frankfurter API may be
contacted directly from your device to fetch exchange rates when you
use the currency conversion feature. Neither receives your policy data.
No advertising, analytics, or tracking services are used.

If Android's Auto Backup feature is enabled on your device, the app's
local database and any documents you have attached may be included in a
backup associated with your Google Account. The developer has no access
to such backups (see Section 5).

## 3. What Data Is Processed?

### 3.1 Policy Data You Enter

Insurer and description, premium, currency, payment interval, main due date,
line of insurance and — if you enter them — the policy number, the notice
period in months and the expiry date are stored, for each policy you add, in
the app's local database on your device. This data is used to display your
policies and to schedule local reminder notifications before a main due date,
before a notice period you entered runs out, or before a policy expires. It is
never uploaded to a server operated by the developer.

The policy number and the line of insurance are the two fields to be aware of.
A policy number identifies you to your insurer, and the line of insurance can
reveal something about your health (see Section 2). Both are optional in the
sense that the app works without them; both stay on your device either way.

If you pick one of the symbols that ship with the app for an entry, that choice
is stored there as well. The symbols are part of the app; no image is uploaded
and none is fetched from the internet.

When you tick off a premium, or add a payment yourself, an entry is stored in the
payment history: name, amount, currency and date. That data stays in the local
database on your device as well.

If you turn on the setting that records elapsed premiums automatically, the app
creates such entries itself, without you ticking anything off. When a
policy's main due date lies in the past, it writes one entry per elapsed
payment interval, dated to the day that premium fell due. The values come solely
from what you already entered for that policy; nothing is fetched and no
other source is consulted. The setting is off by default and can be turned off
again at any time, at most 24 entries are added per policy in one run, and
an entry created this way can be edited and deleted like any other.

### 3.2 Documents You Attach

For any payment you log you can attach up to ten documents — typically the invoice or
the payment confirmation. There are three ways to do so: an existing photo
from your gallery, an existing file from your device storage (a photo or a
PDF), or a photo you take with your device camera then and there. The app
then makes its own copy in its private storage on your device; photos are scaled down and re-encoded in the process. The metadata embedded
in the original does not survive that — including the place the photo was
taken and the camera model, where your device had written them. Only the
orientation is carried over, so that a document photographed upright is not
shown lying on its side. Only the file name of that copy is
written to the local database, and an original you picked is left untouched.

When you take a photo, the app does not open the camera itself; it hands the
capture to the camera app on your device. That app writes the image into a
temporary file in Wahrly's cache, from which the app produces the scaled
copy; the temporary file is then deleted. Cancelling the capture deletes it
too. Whether the camera app additionally keeps its own copy in your gallery is
decided by the camera app alone; Wahrly has no influence over that.

A document is free-form content and can therefore contain more than the fields
you type elsewhere in the app — a customer or contract number, your name and
address, the last digits of a payment card, a provider's details, or anything
else printed on the document. Please bear that in mind when deciding what to
attach.

The app does not read, analyse, or interpret what a document contains, and does
not upload it to the developer or to any third party. None of the three routes
requires an additional Android permission for the app: an existing file is
chosen in the Android system's own photo picker or document picker, which
grants the app access to that single file only, and for a capture the camera
app asks for whatever permissions it needs itself (see Section 4).

Removing a document from an entry, or deleting the entry itself, also deletes
the stored copy from your device. Uninstalling the app or clearing its data
removes all stored documents.

Unlike the rest of your data, a document is a file rather than a database row,
and it is included in Android's Auto Backup alongside the database. If Auto
Backup is enabled on your device, attached documents can therefore form part of
a backup associated with your Google Account (see Sections 5 and 6).

### 3.3 Google Play Billing

Paid premium features are purchased through Google Play Billing.
Payment details (card numbers, billing address, etc.) are processed
entirely by Google, which acts as an independent data controller for
that processing — Wahrly never sees or receives your payment
details.

To determine whether premium features should be unlocked, the app
queries your purchase status directly from Google Play each time it
starts. This purchase information is not transmitted to the developer
— there is no developer-operated server to receive it — and is not
stored on your device either; it is only held in memory for the
current app session. See
[Google's Privacy Policy](https://policies.google.com/privacy).

### 3.4 Currency Conversion (Exchange Rates)

If you use the Insights screen to display totals in a currency other
than the one a policy was entered in, the app fetches current
exchange rates from the free, keyless Frankfurter API
(`api.frankfurter.app`, based on European Central Bank reference
rates) over the internet. The purpose of this request is solely to
convert amounts between currencies for display; no policy data
or other personal data is included in or derived from this request,
only the currency codes needed to look up a rate. The request is sent
directly from your device to the Frankfurter API; the developer does
not operate or route this request through its own server, does not
receive this request, and the app does not store your IP address. As
with any network request, your device's IP address is technically
visible to the Frankfurter service and any technical infrastructure
providers (for example hosting or content-delivery services) it
relies on to operate that API. How long that connection data is
retained is determined by those services' own policies, not by the
developer, who has no control over it. Fetched rates are cached
locally on your device for 24 hours to minimize how often this
request is made.

## 4. Permissions and Network Access

The app declares and uses the following Android permissions:

| Permission | Purpose |
|---|---|
| **Notifications** (`android.permission.POST_NOTIFICATIONS`) | Used to remind you before a premium falls due or a notice period runs out. Reminders are scheduled entirely on your device. On Android 13+, this requires your explicit consent, which the OS will ask for. |
| **Internet** (`android.permission.INTERNET`) | Used for Google Play Billing and fetching exchange rates for currency conversion (see 3.3–3.4). This is a standard permission automatically granted at install time, not something you are separately prompted to approve. |

The app does not request access to your contacts, location, camera,
microphone, photos, or other sensitive device data.

This includes attaching a document. An existing file is chosen in the Android
system's own photo picker or document picker, which hands the app a read grant
for the single file you selected and nothing else. The app therefore does not
declare `READ_MEDIA_IMAGES` or any comparable storage permission.

Taking a document photo does not require a camera permission for the app
either. The picture is taken by the camera app on your device, using its own
permissions; Wahrly merely provides a temporary file for it to write into,
and does not declare `android.permission.CAMERA`.

## 5. Third-Party Services

The app uses **Google Play Billing** to process premium purchases,
and the **Frankfurter API** to fetch exchange rates for currency
conversion in the Insights screen (see 3.4). No advertising,
tracking, or analytics/statistics SDKs are used (e.g. no Google
Analytics, Firebase Analytics, or similar).

The app also supports Android's built-in Auto Backup, which — if
enabled on your device — automatically backs up the app's local
database and the document files you have attached, as part of the standard
Android OS backup service. The
backup is handled by Android and associated with your Google Account;
the developer does not operate this backup service and has no access
to its contents. See Google's documentation on
[Android Auto Backup](https://developer.android.com/identity/data/autobackup)
for details, and Android's device backup settings to control it.

## 6. Storage and Disclosure

Policy data you enter is stored in the app's local database on
your device, and documents you attach are stored as files in the app's private
storage on the same device. Both remain there until you edit or delete them,
or delete the app's local data. The developer does not operate its own server
and does not receive or disclose this data to third parties.

If Android Auto Backup is enabled for Wahrly, this local database and the
attached document files may also be included in a backup associated with your
Google Account, as described in Section 5.

## 7. Rights of Data Subjects

Under the GDPR, you generally have the right to access (Art. 15),
rectification (Art. 16), erasure (Art. 17), and restriction of
processing (Art. 18). Where the respective legal requirements are
met, you may also have the right to data portability (Art. 20 GDPR)
and the right to object to processing based on legitimate interests
(Art. 21 GDPR).

Since Wahrly does not store or transmit your policy data, or the
documents you attach, on the developer's side, most of these rights are already effectively in
your own hands: you can view, edit, or delete your policy data
directly in the app at any time. This is not the same as formally
exercising a right under the GDPR, however. To formally invoke any of
the above rights — for example regarding the limited technical data
described in Sections 3.3–3.4 — please contact the developer using
the details in Section 10.

Deleting the app or its local data removes this data from your
device. If Android Auto Backup is enabled, a backup may remain
associated with your Google Account until it is managed or deleted
through Android's backup settings or your Google Account — the
developer cannot delete this on your behalf, as it has no access to
it (see Section 5).

You also have the right to lodge a complaint with a data protection
supervisory authority.

## 8. Legal Basis

Where the GDPR applies, different processing activities described in
this policy rely on different legal bases:

- Processing of the policy data you enter and of any document you
  attach (Sections 3.1 and 3.2) is based on Art. 6(1)(b) GDPR, insofar as it
  is necessary to provide the record-keeping, documentation and
  reminder functionality you requested, or otherwise on
  Art. 6(1)(f) GDPR (legitimate interest in operating the app's core
  functionality).
- Insofar as an entry allows inferences about your health and therefore
  falls under Art. 9(1) GDPR — a health policy, a policy against
  occupational disability, or a document you attach that names a diagnosis
  or a treatment — the processing is based on your explicit consent under
  Art. 9(2)(a) GDPR. You give that consent by choosing to enter the data;
  it covers only local storage and local display on your own device, since
  there is no other processing to consent to. You can withdraw it at any
  time by deleting the entry or the document, which removes the data from
  your device.
- Currency-conversion requests to the Frankfurter API (Section 3.4)
  are based on Art. 6(1)(f) GDPR — the developer's legitimate
  interest in providing exchange-rate conversion without operating a
  currency-rate server of its own.
- Processing related to Google Play Billing (Section 3.3) is carried
  out by Google as an independent controller under its own legal
  basis; see [Google's Privacy Policy](https://policies.google.com/privacy)
  for details.

## 9. Changes to This Privacy Policy

This privacy policy may be updated as needed, for example due to
changes in the app's functionality or legal requirements. The
current version is always available via the link provided in the
app and in the Play Store listing.

## 10. Contact

For privacy-related questions, please contact:
FsNaviVfr@gmail.com

## 11. Trademarks

Wahrly names no insurers. The quick-fill entries the app offers when you
create a policy name lines of insurance — personal liability, household
contents, motor and so on — and never a company. You type the insurer's
name yourself, into a free-text field; whatever you enter there is your
own text and stays on your device.

Any trademarks that may appear in a document you attach are the property of
their respective owners. The app does not read, analyse or interpret what a
document contains.

