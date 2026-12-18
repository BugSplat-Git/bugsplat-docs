# Avoid Collecting Personally Identifiable Information (PII)

For all plans except Free (Starter plan or higher is required to upgrade), BugSplat account holders have the option to prevent the collection of personally identifiable information from your users.

**Steps to mask and obfuscate personally identifiable information:**

1. Sign in to your account
2. Navigate to the '[Settings-Database-Privacy](https://app.bugsplat.com/v2/database/privacy)' page.
3. Enable all the checkboxes under ‘Obfuscate Personally Identifiable Information’

Once these option boxes are checked, new crash reports will not contain any personally identifiable information.

{% hint style="warning" %}
**Replay and Breadcrumbs can add personal data to a crash report.** With either one turned on in your app, a new crash report can contain personal data even when these boxes are checked. Replay takes screenshots of whatever your app shows on screen. Breadcrumbs carry your app's log warnings and errors, and the text and data your code adds.

Both are experimental and off by default. If you turn one on, pause replay while a screen shows personal data and resume it afterwards, and use your SDK's before-add filter to change or drop breadcrumbs before they are kept. [Replay and Breadcrumbs](../../development/replay-and-breadcrumbs.md#personal-data) lists the pause and resume calls and the filter for each SDK.
{% endhint %}
