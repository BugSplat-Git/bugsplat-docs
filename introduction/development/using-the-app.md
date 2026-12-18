# Using the App

The BugSplat web application consists of four main pages: [Dashboard](https://app.bugsplat.com/v2/dashboard), [Crashes](https://app.bugsplat.com/v2/crashes), [Summary](https://app.bugsplat.com/v2/summary), and [Versions](https://app.bugsplat.com/v2/versions). These pages sort and organize an application's crash data, helping users quickly and simply navigate to the information they need.

Each of the main pages has subpages that provide more detail on individual [crashes](../../education/bugsplat-terminology.md#crash-report), errors, [stack keys](../../education/bugsplat-terminology.md#stack-key), and other important data.

Want a quick run-through of the app? Watch this video here - > [BugSplat Walkthrough.](../../education/videos/bugsplat-product-walkthrough.md)

## Dashboard

The [Dashboard](https://app.bugsplat.com/v2/dashboard) page is the application’s home and where users land first inside the application. It provides users with an overview of their application's performance and lists the most recently submitted crashes.

Additionally, the Dashboard page provides a view of your top Crash Groups in a donut chart allowing you to visualize which defects are most critical to fix right now.

<figure><img src="../../.gitbook/assets/bugsplat-dashboard-may-9-2023.png" alt=""><figcaption><p>Dashboard Page</p></figcaption></figure>

## Navigating with the Path Bar <a href="#navigating-with-breadcrumbs" id="navigating-with-breadcrumbs"></a>

BugSplat provides a path bar so that users always know where they are in their data, what they're looking for, and how to get back to where they were.

The path bar is laid out as follows `Database / Applications / Versions / ID`

The database, application, and version controls contain searchable dropdowns that allow users to quickly find what they're looking for. Select a database to enable the applications dropdown. Next, select an application or multiple applications to reveal the versions dropdown. Select a version or multiple versions to filter the data further. Click the **ID** of a crash to see its details or click a crash's Stack Key to see information about the crash's group.

![](<../../.gitbook/assets/navigating-with-breadcrumbs (1).gif>)

## Crashes

The [Crashes](https://app.bugsplat.com/v2/crashes) page contains all an application's crashes organized with the most recent crashes at the top of the table by default.

![](<../../.gitbook/assets/Screen Shot 2021-07-16 at 1.03.48 PM.png>)

From here, users can manipulate the table in multiple ways to view specific sets of data.

First, users can filter the crashes using the [Searching](searching/search.md) and [Grouping](searching/grouping.md) tools to find specific crashes. The **Timeframe** filter on the top right can also choose a specific time period.

Second, users can select different data types using the **Column Visibility** dropdown to change what data is visible.

You can also resize and reorder the columns:

* Drag the divider between two column headers to change a column's width. Hold the pointer at the right edge of the table and the table scrolls, so the last column can grow wider than the screen.
* Drag a column's name in the header to move the column. With the keyboard, press Tab until a column's name is focused, then press **Alt+Shift+Left Arrow** or **Alt+Shift+Right Arrow**. The checkbox and expand columns stay at the left.
* After you move a column, a **Reset column order** button (the circular arrow) appears next to **Column Visibility**. Click it to put the columns back in their default order.

Each table keeps its column order, widths, and visibility in your browser, so they're the same the next time you open the page in that browser.

Third, users can sort by ascending or descending order in a column by clicking on the header text of that column.

Fourth, users can click the **>** on each individual row to expand that row and view more details about a specific crash. These details include crash metadata, the call stack of the crashing thread, and a list of files that were attached to the crash report.

![](../../.gitbook/assets/expando-row-crashes.gif)

Finally, if a specific crash seems important and worthy of further investigation, click on the numbered link in the ID column to navigate to the corresponding report.

## Crash

The **Crash** page allows users to get information critical for understanding and fixing the defect which originally caused the issue.

### Report Details

The **Report Details** panel contains information about the crash and the user who experienced it. It displays who crashed, where they crashed (IP address), and the description provided by the user in the crash dialog, as well as details such as the crashing function, line number where the crash occurred, information regarding what type of crash took place, when the crash happened, and what OS and SDK the crashing application was running on. This information is sometimes [obfuscated to protect users](../production/security-privacy-and-compliance/gdpr.md), like it is in the image below.

![](<../../.gitbook/assets/screen-shot-2021-07-16-at-3.08.42-pm (1) (1).png>)

![](../../.gitbook/assets/crash-details-modal.png)

### Active Thread

The **Method** column contains a list of functions in the stack trace of the thread that caused the program to crash. Depending on the [platform](../../sdks/) you may see methods that don't match your source code. This is because platforms such as [Windows Native](../../sdks/desktop/windows/), [.NET](../../sdks/desktop/bugsplat-for-dot-net.md), [Crashpad](../../sdks/desktop/crashpad), [Breakpad](../../sdks/desktop/breakpad.md), [macOS](../../sdks/desktop/macos.md), [Unity Native](../../sdks/game-development/unity.md), and [Unreal](../../sdks/game-development/unreal-engine.md) require you to upload [symbols](working-with-symbol-files/) for each version you release in order to calculate the correct method names. For more information on how to upload symbols please see the documentation for your [platform](../../sdks/).

![](../../.gitbook/assets/active-thread-july-21.png)

Clicking the **>** (greater than symbol) in the left-most column will expand the **Row Details** view.

The **Row Details** view will display the **Group Rules**, **Ignore Function**, and **Ignore File** buttons that will allow you to [modify the way your reports are grouped](grouping-crashes.md). Grouping at a different level of the call stack is called [subkeying](../../education/bugsplat-terminology.md#subkey) and is useful in cases such as a crash that occurs in a 3rd party library, or when additional stack frames are added by a crash reporter.

Additionally, for [Windows Native](../../sdks/desktop/windows/) crashes the **Row Details** view will show a table of [Local Variables and Function Arguments.](https://blog.bugsplat.com/local-variables-function-arguments/)

The Crash page includes valuable information like crash time, environment, corresponding function name and line number, containing [stack key](../../education/bugsplat-terminology.md#stack-key), and much more.

### Additional Information

All data covered to this point on the Crash page are found under the **Overview** tab. To access additional information about crashes like **Other Threads**, **Registers**, **Modules**, **Attributes**, **Debugger Output**, and **Attachments**, use the tabs found above the **Report Details** module.

![](<../../.gitbook/assets/viewing-tabs-crashreport (1).gif>)

#### Previewing Attached Files

To preview or download an attached file, simply navigate to the **Attachments** tab in a crash report and click on the right arrow next to the attachment name in order to load a preview of the attached text.

![](../../.gitbook/assets/log-viewer-bs.gif)

## Summary

The [Summary](https://app.bugsplat.com/v2/summary) page shows a view of an application's crash data which automatically groups crashes by the top line of the call stack, allowing users to see which defects are occurring most frequently.

You can group by other levels of the call stack as well to differentiate defects using [Crash Grouping](grouping-crashes.md).

The **Summary** page allows for similar table navigation as the [Crashes](using-the-app.md#crashes) page. Users can search, resize, reorder, and hide columns, and expand rows.

![](../../.gitbook/assets/summary-page.png)

The Summary page has a line chart at the top of the page which shows the top stack key by default, although you can select multiple stack keys to display on the chart.

![](<../../.gitbook/assets/charting-stack-keys (3) (3) (3) (3) (3) (3) (3) (2) (1).gif>)

## Crash Group Page

The **Crash Group** page shows a more in-depth view of all crashes found in a [stack key](../../education/bugsplat-terminology.md#stack-key) and allows users to explore individual crashes, leave comments for team members, create defects based on the crash group, and more.

Companies that are using BugSplat's [Windows C++ SDK](../../sdks/desktop/windows/) can create [Custom Support Responses](../production/setting-up-custom-support-responses.md) to alert their end-users to known issues identified with BugSplat. Support responses are a valuable tool for communicating with end-users about known fixes or pointing them toward specific helpful docs.
