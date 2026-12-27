# FS Notifier Privacy Policy

**Effective date:** December 27, 2026  
**Last updated:** December 27, 2026

FS Notifier ("FS Notifier", "the app", "we", "us", "our") is an Android application developed by Fenil. It watches notifications from apps you choose and alerts you when one matches a rule you created — for example, a message from a particular sender, even while you are using another app or the screen is locked.

This policy explains what the app accesses, what stays on your device, what leaves it, and the choices you have. It applies to FS Notifier for Android, package name `com.fsnotifier.app`.

**In short**

- **No account.** FS Notifier does not require an account, sign-in, email address or phone number.
- **Your rules and notification matches stay on your device.** We do not operate a server that collects them, and notification content is never sent to us.
- **Notification access is used on-device only**, to check notifications against your rules and present alerts you configured.
- **Pro purchases** are processed by Google Play and managed with RevenueCat. We never receive your card or bank details.
- **No ads, no analytics, no tracking, no selling of personal data.**
- **One network request** fetches a static coupon list over HTTPS without sending personal data; the hosting provider sees standard request metadata such as your IP address.

---

## 1. Information the app accesses on your device

### 1.1 Notification access

FS Notifier uses Android's Notification Listener access to read notifications posted by other apps, such as messaging and email apps. For each notification this normally includes the posting app, notification title, text or messages, sender or conversation name, and timestamp.

This information is processed **only on your device** to:

- compare notifications against the alert rules you created;
- show the alert you chose (full-screen alert, large card, notification, sound, vibration);
- save the alert's content in the app's private local storage when needed to display, snooze, recover or repeat an alert you configured.

Notification content is **not transmitted** to FS Notifier's developer, RevenueCat, Google or any other party. The app never posts your notification content in its own notifications: FS Notifier's own notifications on the lock screen show generic text only.

You can turn notification access off at any time in Android Settings → Notification access. Without it, FS Notifier cannot see notifications and its alerts will not fire.

### 1.2 Display over other apps (overlay permission)

FS Notifier asks for the "Display over other apps" permission so it can show a full-screen or large-card alert **on top of the app you are using** when Android's full-screen intent route is unavailable. Before sending you to that setting, the app shows an in-app disclosure explaining this.

The overlay is used **only** to present the alert UI you configured. FS Notifier does **not** read, capture or record your screen content, does **not** inspect what you type or tap in other apps, and does **not** draw over other apps except while an alert you configured is being shown.

### 1.3 Other permissions and why they are used

| Permission / access | Purpose |
|---|---|
| Notifications (`POST_NOTIFICATIONS`) | Show FS Notifier's own alert and status notifications. |
| Full-screen intent | Show an alert over the lock screen when the screen is locked or off. |
| Exact alarms | Schedule snoozes and "remind later" alerts at the time you chose. |
| Battery optimization exemption | Keep alerts reliable when the phone is idle. The app never runs in the background for any other purpose. |
| Foreground service, wake lock, media playback | Keep an active alert and its alarm tone running until it ends, with a visible ongoing notification. |
| Receive boot completed | Restore pending scheduled alerts after the phone restarts. |
| Vibrate | Vibrate for alerts when you enabled vibration. |
| Internet | Fetch the static coupon catalogue and support Pro purchase and entitlement checks. |
| Contacts (system picker only) | FS Notifier does **not** request the Android contacts permission. When you tap "Pick sender", Android's system contact picker lets you choose one person; only that contact's display name is returned to the app and saved locally as the rule's sender filter. The app cannot read your contacts list. |

The app does **not** request access to your location, camera, microphone, photos, files, SMS, call logs, contacts list, accessibility services or notification policy (Do Not Disturb). It does not use accessibility services and does not query all installed apps.

---

## 2. Data stored locally on your device

FS Notifier stores the following in its private app storage, which other apps cannot read:

- **Alert rules you create:** chosen app package and label, match type, match pattern, sender filter (if set), alert mode, notification time setting, tone, stream, volume/repeat/cooldown/quiet-hours/snooze settings, enabled state, timestamps.
- **Observed apps list:** package names and last-seen time of apps that posted notifications, used to help you pick an app in the rule builder.
- **Alert snapshots and session state:** the notification content that matched a rule, kept only while an alert is active, pending, snoozed or awaiting retry so the alert survives app restarts; and the alert session's state, timers and priority.
- **Coupon catalogue cache:** the downloaded static coupon list, cached to avoid refetching it on every screen open.
- **Settings and preferences:** your app settings, onboarding state, and similar UI preferences.

**Retention and deletion.** Local data stays on your device until you delete it or the app no longer needs it:

- A rule remains until you delete it in the app.
- Temporary alert snapshots and session rows are removed when an alert ends, and stale rows are purged automatically (including any row older than 7 days on app start).
- The coupon cache is replaced when a newer list is fetched.
- You can remove all local data at any time by clearing FS Notifier's storage in Android Settings → Apps → FS Notifier → Storage, or by uninstalling the app.

Android backup and device-to-device transfer are disabled for FS Notifier, so this local data is not copied to Google's cloud backup or another device. We do not hold a copy of it and cannot access or recover it for you.

---

## 3. Data processed off your device

The current version of FS Notifier works entirely on-device except for Pro purchases (via Google Play and RevenueCat) and the coupon catalogue request described below.

### 3.1 Google Play Billing and RevenueCat (FS Notifier Pro)

FS Notifier Pro is an optional one-time purchase. Paid features are "unlocked" purchases, not subscriptions.

- **Google Play** processes your payment. Google receives your payment details; we never see or receive your card, bank or other payment details. Google Play provides the app with purchase information such as the product ID (`pro_unlock` or `pro_unlock_50`), purchase token and order details so the purchase can be completed and restored.
- **RevenueCat, Inc.** (United States) is our purchase-management provider. The app sends purchase and entitlement information to RevenueCat so that Pro can be validated, restored after reinstalling or switching devices, and supported across updates. RevenueCat receives or generates:
  - an anonymous RevenueCat app user ID (not your name or email, because FS Notifier has no account);
  - which products you purchased, purchase dates and entitlement status;
  - app, device and operating-system information (such as app version, OS version, device model, country and IP address);
  - diagnostic and network data related to the purchase request.
- We see purchase and entitlement information in RevenueCat's dashboard (for example, that a Pro entitlement was purchased, which product was bought and when, and in which country). We use it only to provide, troubleshoot and improve Pro and to prevent fraud. We do not use it for advertising.
- RevenueCat's privacy policy: <https://www.revenuecat.com/privacy>
- Google's privacy policy: <https://policies.google.com/privacy>

If you do not buy Pro, no purchase data is sent to RevenueCat (the RevenueCat SDK may still initialise with the app so it can offer and restore purchases; it does not receive your notification content or rules).

### 3.2 Coupon catalogue

When you open the Pro screen and the cached coupon list is older than 24 hours, FS Notifier makes a plain HTTPS `GET` request to fetch a static JSON coupon list from GitHub Pages (or another static host we configure). The request contains **no** user identifiers, tracking parameters, notification content, rules, contact information or purchase data. The hosting provider (GitHub, Inc.) necessarily sees standard request metadata such as your IP address, the time of the request, your user agent and the requested file; GitHub handles this under its own privacy statement: <https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement>.

Coupon codes you type are checked **on your device** against the downloaded list and are not sent to us or to the catalogue host. If the request fails, the app uses its cached copy or a built-in fallback list.

### 3.3 No other off-device processing

We do not operate a backend server, and FS Notifier does not include advertising, analytics, crash-reporting or social-login SDKs. The app does not collect or send your name, email address, phone number, contacts, location, photos, files, notification content or screen content to us or to any third party.

---

## 4. What we never collect

We do not collect or request:

- your name, email address, postal address or phone number;
- your contacts list (only the one display name you pick through Android's system picker is stored locally);
- your location;
- your photos, videos, files or documents;
- your microphone, camera or screen content;
- your SMS or call logs;
- your health or biometric data;
- your notification content (it is processed on-device only).

---

## 5. Legal bases and your rights

Where data protection laws such as the EU/UK GDPR apply, the controller is Fenil, reachable at **learnerfvs@gmail.com**. We rely on:

- **performance of a contract** — to provide Pro features you purchase and to restore them;
- **legitimate interests** — to keep purchases secure and prevent fraud, and to maintain the app;
- **legal obligations** — where tax, accounting or consumer law requires us to retain purchase records.

Depending on where you live, you may have the right to:

- access the personal data we hold about you;
- request correction, deletion or restriction of it;
- object to processing or request portability;
- withdraw consent where processing is based on consent;
- lodge a complaint with your local data protection authority.

We do not sell your personal information and do not share it for cross-context behavioural advertising (as those terms are used under the California Consumer Privacy Act, as amended). We do not discriminate against you for exercising your privacy rights. FS Notifier does not knowingly collect the personal information of children under 16 for sale or sharing.

Because FS Notifier has no accounts and we hold no notification content or rules, most requests concern purchase records. To exercise your rights, email **learnerfvs@gmail.com** with the subject "Privacy Request". Please include the Google Play order number and the approximate purchase date so we can locate the record. We may need to verify your request; we will respond within the time required by law (normally 30 days). You can also contact Google Play and RevenueCat directly for data they hold.

**International transfers.** Google, RevenueCat and GitHub may process data in the United States and other countries. Where required, they rely on safeguards such as the European Commission's Standard Contractual Clauses. See their privacy policies linked above for details.

---

## 6. Security

We take reasonable measures designed to protect information:

- rules, snapshots and settings are kept in the app's private storage on your device;
- network requests made by the app use HTTPS;
- we do not store your notification content on our servers because we do not operate any.

No method of electronic storage or transmission is completely secure. You are responsible for the security of your device, including using a screen lock and keeping your Google Play account secure. You can revoke notification access, overlay and other permissions at any time in Android Settings.

---

## 7. Children's privacy

FS Notifier is a general-purpose utility not directed to children under 13 (or the minimum age required in your country). We do not knowingly collect personal data from children. If you believe a child has provided personal data to us, contact **learnerfvs@gmail.com** and we will delete it.

---

## 8. Changes to this policy

We may update this policy as the app changes. When we do, we will revise the "Last updated" date at the top of this page. For material changes, we will provide additional notice, such as an in-app notice or an update to the Play Store listing, before the change takes effect. Where required by law, we will ask for your consent. The current version is always available at the URL linked from the Play Store listing and from the app.

---

## 9. Contact us

**Developer:** Fenil  
**Email:** learnerfvs@gmail.com  
**App:** FS Notifier (`com.fsnotifier.app`)

If you have questions about this policy or FS Notifier's privacy practices, email us with "Privacy" in the subject line. We aim to respond within 30 days.
