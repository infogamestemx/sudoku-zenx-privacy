# Privacy Policy for Sudoku ZenX

**Developer:** GameSTEMx
**Last updated:** December 3, 2026

This Privacy Policy describes how Sudoku ZenX ("the app", "we", "us") collects, uses, and shares information when you use our mobile application (package name `com.zenx.sudoku`).

## 1. Information We Collect

### 1.1 Information you provide

We do not require you to create an account to play Sudoku ZenX. The app may collect information when you choose to:

- **Sign in with Google Play Games Services** (optional, for cloud sync and leaderboard). This shares your Play Games player ID, account display name, and avatar with the app, used only to sync your progress and show you on the leaderboard.
- **Set a public leaderboard nickname** (letters, digits, and underscore only, 3–20 characters). This nickname is separate from your Google account display name — you choose it yourself, and it is what other players see on the leaderboard, not your real name or Google account name. It can be changed once every 60 days.
- **Make an in-app purchase.** Purchases are processed entirely by Google Play Billing. We do not receive or store your payment details.

We do not collect your real name, email address, phone number, physical location, photos, contacts, or any other personal information beyond what is described above.

### 1.2 Information collected automatically

- **Game progress** (points, streaks, achievements, selected theme) — stored locally on your device, and optionally synced to Google Play Games Saved Games and to our Firebase Firestore database if you sign in.
- **Advertising identifiers**, collected by Google AdMob to serve ads. AdMob may share this with third-party advertising partners — see Section 3 below.
- **Gameplay analytics events** (e.g. games completed, screens viewed) via Firebase Analytics, used in aggregate to understand how the app is used.
- **Crash and diagnostic logs** via Google Play services, used to fix bugs. These are not linked to your identity.

## 2. How We Use Information

We use the information described above to:

- Sync your game progress and leaderboard standing across your devices
- Show ads through Google AdMob
- Process in-app purchases through Google Play Billing
- Diagnose crashes and improve app stability
- Comply with legal obligations

## 3. Third-Party Services

| Service | Purpose | Privacy Policy |
|---|---|---|
| Google Play services | App distribution, core functionality | https://policies.google.com/privacy |
| Google Play Games Services | Sign-in, cloud save, leaderboards | https://policies.google.com/privacy |
| Firebase Authentication | Links your Play Games sign-in to an internal account identifier | https://firebase.google.com/support/privacy |
| Firebase Firestore | Stores your synced progress and leaderboard entry | https://firebase.google.com/support/privacy |
| Firebase Analytics | Aggregate gameplay analytics | https://firebase.google.com/support/privacy |
| Google AdMob | Shows ads | https://policies.google.com/technologies/ads |
| Google Play Billing | Processes in-app purchases | https://policies.google.com/privacy |

When you sign in, Firebase Authentication creates an internal identifier (Firebase UID) tied to your Google Play Games account. Your progress, chosen nickname, points, and nickname-change timestamp are stored in Firestore under this identifier. Your real name, email address, phone number, or device location are never sent to Firestore — only the nickname you chose yourself (Section 1.1) and your game data.

### Advertising partners

AdMob runs an auction in which multiple third-party advertising companies may bid to show you an ad. Depending on which company wins, they may receive your IP address, device identifiers, ad-interaction data, and, for some partners, approximate or precise location. We do not select these partners individually — the current list is shown in the app's own consent form under "List of partners."

If you are in the EEA, UK, or Switzerland, you will see a consent form before ads are shown, and you can change your choice at any time from the app's privacy settings. Outside those regions, you can limit ad personalization from your device's own settings (e.g. Settings → Google → Ads on Android).

## 4. Data Storage and Retention

- **Local data** is removed when you uninstall the app or clear its data.
- **Play Games cloud saves** are managed through your Google account and can be removed from your Google Account settings.
- **Firestore data** is kept while your account is active. You can delete it at any time from **Menu → Settings → Reset all progress**, or by emailing a deletion request to the address in Section 9 — this removes your `users/{uid}` document, your `leaderboard/{uid}` entry, and your reserved nickname.
- **Analytics data** is retained for up to 14 months, Google's default retention period for Firebase Analytics.
- **Advertising data** collected via AdMob is retained according to Google's own policies, linked above.

## 5. Children's Privacy

Sudoku ZenX is not directed at children under 13, and we do not knowingly collect personal information from children under 13. If the app is used by a child, we rely on Google Play's Families Policy and standard COPPA (Children's Online Privacy Protection Act) safeguards — in particular, AdMob is configured to serve only non-personalized ads where required by those policies. If you believe a child has provided us with personal information, contact us using the details in Section 9 and we will delete it.

## 6. Your Rights

Depending on your jurisdiction, you may have the right to:

- Access or request a copy of the data we hold about you
- Request deletion of your data
- Opt out of personalized advertising
- Withdraw consent you previously gave (e.g. ad personalization in the EEA/UK/Switzerland)

We do not sell your personal information, and we do not share it with third parties for their own marketing purposes.

To exercise any of these rights, email us at the address in Section 9. Data we hold in Firestore can be deleted on request; data managed directly by Google (Play Games saves, your advertising ID) is managed through your Google Account at https://myaccount.google.com.

## 7. Security

We rely on Google's infrastructure for authentication, storage, and hosting. Data sent to Firestore is encrypted in transit (TLS) and stored in Google's us-central1 (Iowa) region. We take reasonable steps to protect your information, but no method of transmission or storage over the internet is 100% secure.

## 8. Google API Services User Data Policy

Sudoku ZenX's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 9. Changes to This Policy

We may update this Privacy Policy from time to time. Material changes will be announced through an app update or a notice on this page. The "Last updated" date above reflects the latest revision.

## 10. Contact Us

If you have questions about this Privacy Policy or your data, contact us at:

- **Email:** info.gamestemx@gmail.com
- **App:** Sudoku ZenX (`com.zenx.sudoku`)
