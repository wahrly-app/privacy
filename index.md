---
title: Privacy Policy – Wahrly
---

# Privacy Policy – Wahrly

[Terms of Use](terms.md) · [Impressum / Legal Notice](impressum.md) · [Deutsch](datenschutz.md)

Last updated: December 8, 2026

This privacy policy applies to the Android app **Wahrly**
(package ID: `com.wahrly.policies`).

## 1. Data Controller

Robert Peringer  
Ittlinger Hauptstraße 17  
94315 Straubing  
Germany

Email: FsNaviVfr@gmail.com

## 2. Summary

Wahrly is a record-keeping app for insurance policies. What you enter is stored
in a local database on your device. Documents you attach to a logged premium
payment are stored as files in the app's private storage on the same device.
There is no user account, no registration and no server of the developer. The
app does not transmit your policy data or attached documents to the developer.
It includes no advertising, analytics or tracking services.

**Some of this data can be sensitive.** The line of insurance, the insurer, the
description of an entry or an attached document can allow inferences about your
health, for example with health or occupational disability insurance.

Connections to the outside occur in these cases: purchases through Google Play
Billing (3.3), fetching exchange rates when a foreign currency is involved
(3.4), messages you send to the developer yourself (3.5) and opening the legal
texts in a browser (3.6). In addition, Android's automatic backup can back up
the database and documents to your Google Account (Section 5).

## 3. What data is processed?

### 3.1 Data you enter

For each policy the app stores in its local database: insurer and description,
premium, currency, payment interval, main due date, line of insurance, reminder
setting and, if you provide them, policy number, notice period in months, expiry
date, payment method, colour and symbol. You name payment methods in free text;
please do not enter full account or card numbers there.

The data is used to display your entries, calculate summaries and remind you
before a premium falls due, a notice period runs out or a policy expires.

When you tick off a premium payment or add one yourself, the app stores name,
amount, currency and date. If you turn on automatic logging of elapsed premiums
in the settings (off by default), the app creates such entries itself for
elapsed payment intervals, at most 24 per policy and run.

**What is visible on screen:** notifications show descriptions and dates of your
policies, the widget also shows amounts. Anyone who sees your home
screen or lock screen can read them. You can remove the widget and restrict
notification display in the Android settings.

**Deleting:** deleting a policy also deletes its premium payments and the
documents attached to them from your device. You can also delete single payments
and documents. Payments you recorded under a free name, not linked to a policy,
are deleted individually.

### 3.2 Documents you attach

You can attach up to ten documents to each logged premium payment: a photo from
your gallery, a file (photo or PDF) from your device storage or a new picture.
The app keeps its own copy in its storage; your original stays unchanged.

Photos are scaled down and re-encoded; embedded metadata such as location or
camera model is not carried over, only the orientation is applied. PDF files are
copied unchanged, including their metadata.

To take a picture, the app hands the task to the camera app on your device. That
app writes the image into a temporary file, which is deleted after import or on
cancelling; if an interruption leaves it behind, the app removes it at a later
start. Whether the camera app keeps its own copy is up to that app.

A document can contain more than the input fields, such as name, address,
contract number or health information. Please bear that in mind. The app does
not analyse the content.

Removing a document, a payment or a policy also deletes the stored copy. The same
applies if you uninstall the app or clear its data. For automatic backup see
Section 5.

### 3.3 Google Play Billing

Paid premium features are purchased through Google Play Billing. Google processes
payment data as an independent controller; the developer does not receive it. To
unlock premium, the app queries your purchase status from Google Play. It is not
sent to any server of the developer. Google's billing library included in the app
may send technical data about operation and errors to Google; policy data is not
part of it. See [Google's Privacy Policy](https://policies.google.com/privacy).

### 3.4 Exchange rates

If at least one policy or payment uses a currency other than the selected display
currency, the app fetches European Central Bank exchange rates through the
Frankfurter API (`api.frankfurter.dev`) when the app is opened, when entries
change and when the widget updates, and after a successful request not again for 24
hours; a failed request is retried. Without a
foreign currency no request is made. The request contains none of your input. As
with any network request, the operator and its provider (Cloudflare) see your IP
address; they determine how long it is retained.

### 3.5 Feedback and contact by email

The "Feedback" screen opens your email app with a prepared message. Nothing is
sent until you press send yourself. The developer then receives your email
address, the displayed name and the content, and uses them only to handle your
request. The mailbox is hosted by Gmail (Google). Messages are deleted once your
request has been dealt with and no statutory retention duties apply. Please do
not send health data or insurance documents.

### 3.6 Opening the legal texts

Privacy policy, terms of use and legal notice are hosted on GitHub Pages. When
you open them, GitHub processes technical access data such as your IP address.
See [GitHub's Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## 4. Permissions and network access

| Permission | Purpose |
|---|---|
| Notifications (`POST_NOTIFICATIONS`) | Showing reminders. From Android 13 the system asks for your consent. |
| Internet (`INTERNET`) | Google Play Billing and exchange rates. |
| Network state (`ACCESS_NETWORK_STATE`) | Used by included Android and Google libraries. |
| Billing (`com.android.vending.BILLING`) | Purchases through Google Play. |
| Start after reboot (`RECEIVE_BOOT_COMPLETED`) | Restoring scheduled reminders after a restart. |
| Wake lock (`WAKE_LOCK`), foreground service (`FOREGROUND_SERVICE`) | Required by the Android library for background tasks. |

The app does not request access to contacts, location, camera, microphone or your
media collection. You choose files through the Android system picker, which
grants the app access to the selected file only.

## 5. Third-party services and automatic backup

Involved are Google (Play Billing, email mailbox, backup), the Frankfurter API
with Cloudflare (exchange rates) and GitHub (legal texts).

If Android's automatic backup is enabled, the operating system backs up the app's
database and attached documents to your Google Account; device-to-device transfer
includes them too. The developer has no access to this. Cloud backup is limited to about 25 MB per
app; above that, Android does not back the app up. You can turn backup off
in the Android settings. See the documentation on
[Auto Backup](https://developer.android.com/identity/data/autobackup).

**Transfers outside the EU:** with the services named above, data may reach the
United States. Google, Cloudflare and GitHub rely on the EU-US Data Privacy
Framework or on EU Standard Contractual Clauses for this.

## 6. Retention and disclosure

Policy data and documents stay on your device until you delete them, clear the
app data or uninstall the app. A backup in your Google Account may remain until
you delete it there. The developer does not receive this data and does not pass
it on.

## 7. Your rights

Under the GDPR you have the right of access (Art. 15), rectification (Art. 16),
erasure (Art. 17), restriction of processing (Art. 18), data portability
(Art. 20) and objection to processing based on legitimate interests (Art. 21),
each where the requirements are met.

**Right to object:** you may object at any time, on grounds relating to your
particular situation, to processing based on Art. 6(1)(f) GDPR.

You can view, change and delete your data
in the app yourself. For anything else, use the address in Section 10.

You may lodge a complaint with a data protection authority; the one responsible
for the developer is the Bavarian State Office for Data Protection Supervision
(BayLDA), Promenade 18, 91522 Ansbach, Germany.

## 8. Legal basis

- **Data in the app (3.1, 3.2):** stored solely on your device and under your
  control. The developer has no access to it and does not process it. This also
  applies to information that allows inferences about your health.
- **Exchange rates (3.4) and legal texts (3.6):** Art. 6(1)(f) GDPR, legitimate
  interest in offering currency conversion without an own server and in
  providing the required information.
- **Emails (3.5):** Art. 6(1)(b) GDPR where your contract is concerned,
  otherwise Art. 6(1)(f) GDPR (answering your request).
- **Purchases (3.3):** Art. 6(1)(b) GDPR; Google is responsible for payment
  processing itself.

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

