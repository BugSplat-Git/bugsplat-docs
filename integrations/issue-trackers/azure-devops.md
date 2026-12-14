# Azure DevOps

Visual Studio Team Services (Azure DevOps) integration with BugSplat allows your team to create defects with a few clicks. Hyperlinks allow quick navigation from defects to crash reports and back. Defects created from BugSplat automatically include symbolic call stack information and other crash-specific data.

<figure><img src="../../.gitbook/assets/azure-devops-work-item-created-by-bugsplat.png" alt="An Azure DevOps work item created by BugSplat, with a link back to the crash group, user comments, the exception and the call stack"><figcaption><p>An Azure DevOps work item created by BugSplat</p></figcaption></figure>

### Integrating Azure DevOps with BugSplat

1. Login to your BugSplat account.
2. Click the Gear icon (⚙️) in the top right of the page and navigate to the Database Settings page, and under **Database > Integrations >** **Defect Trackers**, select **Azure DevOps** from the options shown.
3. Enter your **Azure DevOps URL** and **Personal Access Token** into the appropriate fields.
4. Click **Update**.
5. If the connection is successful, you can select your desired project from the **Project** dropdown list.
6. Click **Update**.

### Creating an issue in Azure DevOps from a BugSplat crash report

1\. Create a new defect for a crash group by using the **Create Defect** button on the Crash page or a [Crash Group](../../introduction/development/using-the-app.md#crash-group-page) page.

2\. Enter relevant details and click the **Submit** button to create the defect. You can also enter an existing **Defect ID** if you'd like to associate the crash group with an existing issue from Azure DevOps.

3\. Click the link to view the new Azure DevOps defect created by BugSplat.

### Automated Defect Creation

Want to create issues in Azure DevOps automatically for each new crash or crash group? Check out the document on auto-creating defects in your third-party defect tracker tool [here](automatic-issue-creation.md).
