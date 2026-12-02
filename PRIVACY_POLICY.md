# TweetSaver Privacy Policy

TweetSaver (Android package `com.twittersaver`) saves videos and screenshots from public X posts. This policy describes what the app actually does with data. It is written from the app's source code, and the same wording is shown inside the app under **About → Privacy Policy**.

TweetSaver is an independent application and is not affiliated with, endorsed by, or officially connected to X Corp. or Twitter. All trademarks belong to their respective owners.

> **Before public release.** The developer must supply one remaining piece of information, marked `[PLACEHOLDER]` below: a publicly accessible URL where this policy is hosted. This document and the in-app screen are not a publicly hosted policy. Stores and users need a public URL, which does not exist yet.

## 1. No account registration

TweetSaver has no sign-up, no sign-in and no user profiles. The app does not create an account on any server and does not ask for a name, password or phone number.

## 2. No advertising, analytics or crash reporting

The app contains no advertising SDK, no analytics SDK, no advertising identifier use and no crash-reporting SDK. It does not build a usage profile and does not upload usage statistics or diagnostics.

## 3. Post lookups through fxTwitter and vxTwitter

When you submit a post link, the app asks the fxTwitter API (`api.fxtwitter.com`) for the post's details. If that request fails, it tries the vxTwitter API (`api.vxtwitter.com`). Those requests contain the post's numeric ID and a User-Agent string that identifies the app. The original link you paste is not sent directly. Like any network request, they also disclose your IP address to the service contacted, which may log it.

## 4. Media downloaded from X's content delivery network

Video and image files are not served by TweetSaver. The app downloads them directly from X's content delivery network (`pbs.twimg.com` and `video.twimg.com`), using the links returned by fxTwitter or vxTwitter. Those requests also disclose your IP address to X's CDN.

## 5. Download history stored on your device

The app keeps a local list of what it has saved, in a private file inside the app's own storage (`downloads.json`). Each entry records: whether it was a video or a screenshot, the post ID, the author's display name and handle, the post text, the chosen video quality, a thumbnail URL, the saved file's URI or DownloadManager ID, and when it was saved. The list keeps at most the 60 most recent entries and is never uploaded anywhere.

You can remove the list at any time with **Clear History** on the main screen, after a confirmation dialog. Clearing the history deletes only the list; it does not delete any downloaded video or screenshot.

## 6. Saved media on your device

Downloaded videos are saved to `Movies/TweetSaver` and screenshots to `Pictures/TweetSaver` in shared device storage. They stay there until you delete them with your gallery app or file manager. Clearing the download history does not remove these files.

## 7. Donations: Supabase and Paystack

Donations are optional. To start one you enter an email address and an amount. The app sends the email address and the amount in naira to functions hosted on Supabase (project `bsgdhtlxlaqzimjwmnaq.supabase.co`), which returns a Paystack checkout link. After you return from checkout, the app sends the transaction reference to the same Supabase functions to check the payment status.

Checkout itself takes place outside the app, in your browser or in the Paystack app. Card numbers, bank details and card security codes are entered on Paystack's page, and TweetSaver never receives or stores them.

## 8. Pending donations on your device

While a donation is waiting to be confirmed, the app stores the transaction reference, the email address, the amount and the time the checkout was created, in the app's private preferences (`tweetsaver_donations`). The app checks the record's age whenever it checks for a pending donation. If it is older than 24 hours, the app removes it.

Cancelling a pending donation removes this local record only. It does not reverse a payment that has already gone through, and it does not delete transaction records held by the backend or by Paystack.

A verified donation may be recorded on the backend (for example in a Supabase table) so the developer can account for it.

## 9. Android backups

The pending-donation record (`tweetsaver_donations`) is excluded from Android cloud backups and from device-to-device transfers by the app's backup rules, so it is not copied to Google's backup service or to another device. The download history file remains eligible for Android backup when backup is enabled on your device.

## 10. What you can delete

- **Download history:** Clear History on the main screen.
- **Pending donation record:** Cancel pending donation in the donation section.
- **Saved videos and screenshots:** your gallery app or file manager.
- **Everything the app stores locally:** Android Settings → Apps → TweetSaver → Storage → Clear data, or uninstall the app.

Deleting local data does not delete records held by fxTwitter, vxTwitter, X, Supabase or Paystack.

## 11. Third-party services

TweetSaver relies on fxTwitter, vxTwitter, X's CDN, Supabase and Paystack. Each of these services has its own privacy policy and its own data-retention practices, which TweetSaver does not control. This policy cannot state how long those services keep requests, logs or payment records; please check their policies for that.

## 12. Changes to this policy

This policy ships with the app and is updated when the app's data handling changes. The copy displayed in the app matches the wording of this document.

## 13. Contact

Developer contact: `hyembeeugene@gmail.com`

Public privacy-policy URL: `[PLACEHOLDER — not yet published; must be supplied before public release]`
