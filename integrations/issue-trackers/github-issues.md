# GitHub Issues

BugSplat's GitHub Issues integration allows your team to create defects from crash reports with only a few clicks. Pushing crash reports to GitHub Issues creates hyperlinks in BugSplat and allows for quick navigation from crash reports to your defect tracker and back again. Defects created from BugSplat automatically include symbolic call stack information and other crash-specific data.

<figure><img src="../../.gitbook/assets/github-issue-created-by-bugsplat.png" alt="A GitHub issue created by BugSplat, with links back to the crash report, the error, user comments and the call stack"><figcaption><p>A GitHub issue created by BugSplat</p></figcaption></figure>

### Integrating GitHub Issues with BugSplat

1. Generate a [Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) (PAT) in GitHub. You may use a [classic PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#personal-access-tokens-classic) or a [fine-grained PAT](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#fine-grained-personal-access-tokens), ensuring you set the correct **Resource Owner**, select the correct **Repository**, and add **Issues Read/Write** permissions.
2. [Login](https://app.bugsplat.com/cognito/login) to your BugSplat account.
3. Click the Gear icon (⚙️) in the top right of the page and navigate to the [Database Settings](https://app.bugsplat.com/v2/database/integrations) page and under **Database > Integrations >** **Defect Trackers > GitHub** from the options shown.
4. Enter your GitHub **Username**, **API Token,** and **Repo Owner** into the appropriate boxes and click **Update**.
5. Select your desired project.
6. Click **Update** once more to complete the integration.

<figure><img src="../../.gitbook/assets/github-issues-integration-settings.png" alt="BugSplat GitHub Issues Defect Tracker settings"><figcaption><p>A completed GitHub Issues Defect Tracker configuration on the Database Settings page</p></figcaption></figure>

### Creating a defect in GitHub Issues from a BugSplat crash report

1\. Create a new defect for a crash group by using the **Create Defect** button on the Crash page or a [Crash Group](../../introduction/development/using-the-app.md#crash-group-page) page.

2\. Enter relevant details and click the **Submit** button to create the defect. You can also enter an existing **Defect ID** if you'd like to associate the crash group with an existing issue from GitHub.

3\. Click the link to view the new GitHub issue created by BugSplat.

### Automated Defect Creation

Want to create issues in GitHub automatically for each new crash or crash group? Check out the document on auto-creating defects in your third-party defect tracker tool [here](automatic-issue-creation.md).
