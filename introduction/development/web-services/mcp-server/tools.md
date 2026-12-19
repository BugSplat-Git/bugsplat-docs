---
description: >-
  The tools of BugSplat's hosted MCP server, their arguments,
  and the filter syntax the list tools share.
---

# MCP Tools

BugSplat's [MCP server](README.md) has tools that read crash data, create a database, ask BugSplat to process a crash report again, file defects in your connected issue tracker, and set a crash group's status. Four more tools open an [interactive view](#views) in assistants that support it. Your assistant picks a tool and fills in its arguments from your question, so you rarely type these yourself. This page shows what each tool can answer and how to check the arguments your assistant chose.

Every tool except `list-databases` and `create-database` takes a `database` argument. Leave it out and the tool reads your default database. Every tool except the four `show-` tools also takes a `format` argument, described under [Output format](#output-format).

## Views

In an assistant that supports [MCP Apps](https://modelcontextprotocol.io/extensions/client-matrix), such as Claude or ChatGPT, four tools open an interactive view in the conversation:

| Tool | View | Try asking |
| ---- | ---- | ---------- |
| [`show-dashboard`](#show-dashboard) | Crash volume, top crash groups, crash statuses, and recent crashes, like the Dashboard page | "Show me the dashboard for the last 30 days" |
| [`show-summary`](#show-summary) | A table of crash groups with a volume chart, like the Summary page | "Show me the open crash groups in MyGame 2.1" |
| [`show-report`](#show-report) | One crash report with its replay, breadcrumbs, and call stack, like the Crash page | "Show me crash 1234" |
| [`show-stack-explorer`](#show-stack-explorer) | Every call path in a crash group, like the Stack Explorer page | "Show me the Stack Explorer for group 1232" |

The other tools return data for your assistant to read and don't open a view. Your assistant can look up several crashes to answer a question, and the conversation stays text until you ask to see something. If you expected a view and got text, ask your assistant to show it to you.

Each view has a link that opens the same page in BugSplat, and buttons that ask your assistant about what you are looking at. Changing the date range, a filter, or the sort order in a view changes nothing in BugSplat. Two controls do change data: the status menu in the Summary view sets a crash group's status, and **Reprocess** in the report view asks BugSplat to process the report again.

An assistant without MCP Apps support can still call a `show-` tool. It gets a short summary and a link to the page in BugSplat.

## Example questions

**"Which crash groups in MyGame 2.1 affected five or more users since November 1?"**

`list-groups`, sorted by affected users:

```json
{
  "application": "MyGame",
  "version": "2.1.*",
  "users": { "gte": 5 },
  "startDate": "2026-11-01",
  "sortBy": "users"
}
```

**"Show me this week's crashes from players with GeForce cards, except on version 1.0."**

`list-reports`, matching the `GPU` custom attribute:

```json
{
  "attributes": { "GPU": { "startsWith": "GeForce" } },
  "version": { "ne": "1.0" },
  "startDate": "2026-11-16"
}
```

**"Which open or regressed crash groups don't have a defect yet?"**

`list-groups`, with an array that matches either status:

```json
{
  "status": ["open", "regression"],
  "linkedDefect": false
}
```

## list-databases

Lists the databases you can open, in alphabetical order. Each line shows the company, whether you have full or restricted access, and which database is your default.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| name | string | Text the database name contains (not case-sensitive) |
| company | string | Text the company name contains (not case-sensitive) |

## create-database

Creates a database, as the **Databases** page does. The new database joins the company of the `from` database and copies its users and settings, so you need full access to `from`. Leave `from` out and your default database is used. If your access to that database is restricted, the tool refuses; pass `from` with a database you have full access to.

BugSplat changes the name you ask for: characters other than letters, digits, and hyphens become hyphens. The result gives the final name; pass it as `database` to the other tools.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database<mark style="color:red;">\*</mark> | string | Name for the new database, at least 3 characters |
| from | string | Database to copy users, settings, and company from. Defaults to your default database. |

## list-reports

Lists crash reports, newest first. Each report shows its id, crash time, application, version, the user's description, user, email, crash group, linked defects, and custom attributes.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database | string | Database to read |
| application | [text filter](#filters), pattern | Application name |
| version | [text filter](#filters), pattern | Application version |
| stackGroup | [text filter](#filters), pattern | Stack key of the crash group |
| stackKeyId | [integer filter](#filters) | Crash group id (see `list-groups`). `-1` lists reports that are not grouped yet. |
| user | [text filter](#filters), pattern | User value reported with the crash |
| email | [text filter](#filters), pattern | Email value reported with the crash |
| description | [text filter](#filters), contains | The user's description of the crash |
| exceptionCode | [text filter](#filters), exact | Exception code, for example `c0000005` |
| exceptionMessage | [text filter](#filters), contains | Exception message |
| attributes | object | [Custom attributes](#custom-attributes) to match |
| startDate | string | Only reports after this date |
| endDate | string | Only reports before this date |
| pageSize | integer | Reports per page, 1 to 100. Defaults to 10. |
| page | integer | Page to return, starting at 1 |
| sortBy | string | `date`: newest crash time first (default). `id`: highest crash id first. |
| sortOrder | string | `asc` or `desc`, to reverse the direction `sortBy` implies |

## get-dashboard

Returns how a database is doing over a period, as the Dashboard page shows it: the reports received and the change from the previous period of the same length, the trend, the average per day, the reports rejected by rate limits, the time since the last crash, the number of crashes by status, the six crash groups with the most crashes, and the five newest crashes.

Without dates, the period is the last 7 days, including today. A period can be at most 366 days. Report counts cover whole UTC days, or whole hours when the period is a day or less. With `"format": "json"`, the result also has the number of reports for each day or hour.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database | string | Database to read |
| application | string | Count only this application. Use its exact name. |
| version | string | Count only this version. Use the exact version. |
| startDate | string | Start of the period. Defaults to 7 days ending with `endDate`. |
| endDate | string | End of the period. Defaults to now. |

`application` and `version` limit everything except the time since the last crash, which is always for the whole database.

## show-dashboard

Opens the Dashboard [view](#views): the numbers `get-dashboard` returns, with a chart of reports per day or hour, the top crash groups, and the recent crashes. A menu changes the date range.

`show-dashboard` takes the same arguments as [`get-dashboard`](#get-dashboard), except `format`.

## get-report

Returns one crash report in full: its metadata, platform, exception, crash group and the group's status, linked defects, comments, custom attributes, the stack frames of the crashing thread (up to 100), and the report's event history.

The **Crash Archive** line is a download link to the zip your app uploaded for the report, which holds the minidump and any files you attached, such as logs. The link expires 15 minutes after the call, so your assistant should download it right away or call `get-report` again for a new link. Your assistant downloads and opens the zip itself; `get-report` doesn't list the files inside it.

The **Processing** line says how far the report has been processed: still processing, processed for the crashing thread only, or fully processed. If the report is still processing, your assistant calls `get-report` again shortly. If the report was processed for the crashing thread only, [`reprocess-report`](#reprocess-report) requests full processing.

The **Modules** section appears once the report is fully processed. It gives the number of modules in the report and how many have missing symbols, then lists the modules that have missing symbols and at least one stack frame in a thread. Each module is listed with its debug id, which identifies the exact build of the symbol file it needs. Upload those symbol files, then call [`reprocess-report`](#reprocess-report). Set `modules` to `all` to list every module with its symbol status: loaded, missing, or unknown.

The **Replay** line appears when the app attached a [replay](../../replay-and-breadcrumbs.md), the last seconds on screen before the crash as screenshot frames. The line gives the number of frames, the time they cover, and a link to the Crash page, where the replay plays. The frames are in the crash archive as `replay.bsr`, and [`get-report-replay`](#get-report-replay) returns them as images.

The **Breadcrumbs** section appears when the app attached [breadcrumbs](../../replay-and-breadcrumbs.md). Its first line gives the number of breadcrumbs in `breadcrumbs.bsb`. The latest breadcrumbs follow, oldest first: 50 at most, and fewer when they are long. Each breadcrumb has its seconds before the end of the session, level, category, message, and data. A message copied from the app's log has the category `log`. `(x3)` after a breadcrumb means the breadcrumb was recorded three times in a row, and `(truncated)` means the breadcrumb was shortened to fit.

The Replay line and the Breadcrumbs section are experimental and may change. Breadcrumbs can contain personal data, because log messages are copied as they are.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| id<mark style="color:red;">\*</mark> | integer | Crash id, from `list-reports` or `get-group` |
| database | string | Database to read |
| modules | string | `missing`, the default, lists the modules that have missing symbols and stack frames. `all` lists every module. |

## show-report

Opens the report [view](#views): the report's details, the modules with missing symbols, the stack frames of the crashing thread, and the replay and breadcrumbs when the report has them. **Ask about this moment** sends your assistant the point where you paused the replay and the breadcrumbs up to it.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| id<mark style="color:red;">\*</mark> | integer | Crash id, from `list-reports` or `get-group` |
| database | string | Database to read |

## get-report-replay

Returns the screenshot frames of a crash report's [replay](../../replay-and-breadcrumbs.md) as JPEG images, oldest first, so your assistant can look at what was on screen before the crash. The Replay line of [`get-report`](#get-report) says whether a report has a replay.

The result lists the frames, each with its index (0 is the oldest), the time it was captured, and its size. The images follow in the same order. Frames come a page at a time, and the last line says which `start` to ask for next. When the tool can't read any frames from a report, the result is one line of text, `no frames` and the cause, with no images.

This tool is experimental and may change. The frames are screenshots of the app, so they can contain personal data.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| id<mark style="color:red;">\*</mark> | integer | Crash id, from `list-reports` or `get-group` |
| database | string | Database to read |
| start | integer | Index of the first frame to return. Defaults to `0`, the oldest frame. |

## reprocess-report

Asks BugSplat to process one crash report again. Use it after you upload symbols for a report whose stack frames have no function names, or when the Processing line of `get-report` says the report isn't fully processed. The request is queued, so your assistant calls `get-report` again shortly afterward to see the new stack. A reprocessed report can move to a different crash group.

The report keeps its current stack and crash group until the new result replaces them. With `force`, the stack and crash group are cleared first, as the **Reprocess** button on the Crash page does, and `get-report` shows the report as still processing until the new result is ready.

A report whose version's symbols were deleted is reprocessed only with `force`. Its new stack has no function names and the old stack can't be recovered, so your assistant should ask you before it sets `force`.

A database can queue 60 reports in 30 minutes.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| id<mark style="color:red;">\*</mark> | integer | Crash id, from `list-reports` or `get-group` |
| force | boolean | Clear the report's stack and crash group before processing. Defaults to `false`. |
| database | string | Database the report is in |

## list-groups

Lists crash groups with their crash and user counts, first and last report times, status, support response, comments, and linked defects. The groups with the most crashes come first.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database | string | Database to read |
| application | [text filter](#filters), pattern | Application name |
| version | [text filter](#filters), pattern | Application version |
| status | [status filter](#filters) | `open`, `fixed`, `ignored`, or `regression` |
| stackKey | [text filter](#filters), contains | Text the stack key contains, such as a function or module name |
| crashes | [integer filter](#filters) | Number of crashes in the group, for example `{"gte": 10}` |
| users | [integer filter](#filters) | Number of affected users, for example `{"gte": 5}` |
| startDate | string | Count only reports after this date |
| endDate | string | Count only reports before this date |
| linkedDefect | boolean | `true`: only groups linked to a defect. `false`: only groups without one. |
| pageSize | integer | Groups per page, 1 to 100. Defaults to 10. |
| page | integer | Page to return, starting at 1 |
| sortBy | string | `crashes`: most crashes first (default). `users`: most affected users first. `newest`: most recent last report first. `oldest`: earliest first report first. |
| sortOrder | string | `asc` or `desc`, to reverse the direction `sortBy` implies |

## show-summary

Opens the Summary [view](#views): a table of crash groups with each group's status, crashes, affected users, first and last report, linked defect, and notes, and a chart of reports per day for the groups you select. You can filter, sort, and page through the table, and set a group's status from it.

`show-summary` takes the same arguments as [`list-groups`](#list-groups), except `format`.

## get-group

Returns one crash group: its crash and user counts, first and last report times, status, support response, comments, linked defects, most recent reports, and event history.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId<mark style="color:red;">\*</mark> | integer | Crash group id, from `list-groups` |
| database | string | Database to read |
| pageSize | integer | Number of recent reports to include, 1 to 100. Defaults to 5. |

## explore-stacks

Returns every call path in a crash group, as the [Stack Explorer](../../stack-explorer.md) page shows them. The group's call stacks are merged into one tree from the top frame down, so you can see which callers are behind most of its crashes. The result gives each call path's crashes, its share of the group, and its distinct stacks, then ranks the heaviest call paths.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId<mark style="color:red;">\*</mark> | integer | Crash group id, from `list-groups` |
| database | string | Database to read |
| startDate | string | Count only crashes reported after this date |
| endDate | string | Count only crashes reported before this date |
| search | string | List the frames whose function name contains this text (not case-sensitive), with the path to each |

With `"format": "json"`, the result has only the group's counts, dates, and links, without the call paths.

## show-stack-explorer

Opens the Stack Explorer [view](#views): the crash group's call paths as a treemap and a tree, with search, a depth control, and a date range menu. Select a frame to open its crashes in BugSplat or to ask your assistant about them.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId<mark style="color:red;">\*</mark> | integer | Crash group id, from `list-groups` |
| database | string | Database to read |
| startDate | string | Count only crashes reported after this date |
| endDate | string | Count only crashes reported before this date |
| search | string | Mark the frames whose function name contains this text (not case-sensitive) |

## list-versions

Lists the application versions in a database, most recently reported first. Each version shows its total crashes, reports per day, first and last report times, symbol storage size, and when symbols were last uploaded.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database | string | Database to read |
| application | [text filter](#filters), pattern | Application name |
| version | [text filter](#filters), pattern | Application version |
| includeRetired | boolean | Include retired versions, whose new crashes are rejected. Defaults to `false`. |
| startDate | string | Only versions whose last report is after this date |
| endDate | string | Only versions whose first report is before this date. With both dates, a version matches when the time between its first and last report overlaps the range. |
| pageSize | integer | Versions per page, 1 to 100. Defaults to 25. |
| page | integer | Page to return, starting at 1 |
| sortBy | string | `lastReport` (default), `firstReport`, `crashes`, `reportsPerDay`, `symbolSize`, or `symbolsUpdated` |
| sortOrder | string | `asc` or `desc`, to reverse the direction `sortBy` implies |

## list-symbols

Lists the symbol files uploaded to a database, most recently modified first. Each file shows its application and version, type, debug id, size, upload and modified times, when it was last used, and a download link.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| database | string | Database to read |
| application | [text filter](#filters), pattern | Application name |
| version | [text filter](#filters), pattern | Application version |
| name | [text filter](#filters), contains | File name, for example `myapp.pdb` |
| debugId | [text filter](#filters), exact | Debug id (GUID and age) of the file |
| pageSize | integer | Files per page, 1 to 100. Defaults to 25. |
| page | integer | Page to return, starting at 1 |
| sortBy | string | `modified`: most recently modified first (default). `uploaded`: most recently uploaded first. `lastUsed`: most recently used first. `size`: largest first. `name`: file name A to Z. |
| sortOrder | string | `asc` or `desc`, to reverse the direction `sortBy` implies |

## create-defect

Files a crash group as a new defect in the issue tracker connected to its database, such as Jira, GitHub, or Azure DevOps, and links the group to the defect. The defect gets the crash group's details, an example call stack, links back to BugSplat, and your notes. The tool returns the defect's id and URL. Your assistant should ask you before it files a defect, because BugSplat can't delete the defect from your tracker afterwards. A crash group that already has a linked defect is refused.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId | integer, required | Crash group to file |
| notes | string | Text to add to the defect's description |
| database | string | Database the crash group is in |

## add-defect-link

Links a crash group to a defect that already exists in the connected issue tracker. Most trackers also add the group's details and your notes to the defect. A crash group that already has a linked defect is refused.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId | integer, required | Crash group to link |
| defectId | string, required | The defect's id or key as your tracker shows it, for example `PROJ-123` or `45` |
| notes | string | Text to add to the defect along with the group's details |
| database | string | Database the crash group is in |

## remove-defect-link

Removes the link between a crash group and its defect. The defect stays in your tracker unchanged, and `add-defect-link` can link it again.

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId | integer, required | Crash group to unlink |
| database | string | Database the crash group is in |

If no issue tracker is connected to the database, `create-defect` and `add-defect-link` return an error that points to the Integrations page, where you connect one.

## set-group-status

Sets a crash group's status: `open`, `fixed`, `regression`, or `ignored`. The web app shows a fixed crash group as Closed. Ask your assistant to mark a crash group fixed once the fix is merged or shipped. If the crash group is linked to a Jira issue, the issue moves to the matching Jira status too, except when the new status is `ignored`. If a fixed crash group crashes again in a newer version, BugSplat marks it Regression; see [Regression Alerts](https://docs.bugsplat.com/guides/production/regression-alerts).

| Argument | Type | Description |
| -------- | ---- | ----------- |
| stackKeyId | integer, required | Crash group to update |
| status | string, required | `open`, `fixed`, `regression`, or `ignored` |
| database | string | Database the crash group is in |

## Filters

Every filter argument takes one of three forms:

| Form | Example | Matches |
| ---- | ------- | ------- |
| Plain value | `"2.1.*"` | The filter's usual match (see below) |
| Array | `["open", "regression"]` | Any of the values |
| Object of operators | `{"gte": 10, "lt": 100}` | Only when every operator holds |

When you combine filters, a result has to match every filter.

### Plain text values

What a plain value matches depends on the filter, as the tables above show:

* **pattern**: an exact match, unless `*` starts or ends the value. `1.2.*` matches versions that start with `1.2.`, `*-beta` matches values that end with `-beta`, and `*steam*` matches values that contain `steam`. A `*` anywhere else is not allowed.
* **contains**: matches when the field contains the text.
* **exact**: an exact match. A `*` is treated as an ordinary character.

### Operators

Which operators a filter accepts depends on its type.

| Operator | Text | Integer | Status | Matches |
| -------- | ---- | ------- | ------ | ------- |
| `eq` | ✓ | ✓ | ✓ | Exactly this value |
| `ne` | ✓ | ✓ | ✓ | Anything but this value |
| `in` | ✓ | ✓ | ✓ | Any value in the array |
| `notIn` | ✓ | ✓ | ✓ | No value in the array |
| `contains` | ✓ | | | Text that contains the value |
| `notContains` | ✓ | | | Text that doesn't contain the value |
| `startsWith` | ✓ | | | Text that starts with the value |
| `endsWith` | ✓ | | | Text that ends with the value |
| `exists` | ✓ | | | `true`: any value. `false`: no value, or an empty one. |
| `gt` | | ✓ | | Greater than the value |
| `gte` | | ✓ | | Greater than or equal to the value |
| `lt` | | ✓ | | Less than the value |
| `lte` | | ✓ | | Less than or equal to the value |

For text filters:

* Operator values are literal text, so `{"startsWith": "1.2"}` and the plain value `"1.2*"` match the same versions.
* `ne`, `notIn`, and `notContains` also match reports that have no value at all.
* An empty string isn't accepted. To find reports with no value, use `{"exists": false}`.

### Custom attributes

`list-reports` filters on [custom attributes](../../../../education/how-tos/using-the-crash-attribute-feature.md) with the `attributes` argument, an object that maps each attribute name to a text filter:

```json
{
  "attributes": {
    "GPU": { "startsWith": "GeForce" },
    "platform": ["steam", "epic"]
  }
}
```

* A plain value follows the pattern rule above.
* Values compare as case-sensitive text, so only the text operators apply. `gt` and `lt` aren't available for attributes.
* Attribute names can contain letters, digits, spaces, `.`, `_`, and `-`.
* A name that belongs to a report field, such as the application name, is refused. Use the tool's own filter for that field.

## Paging, sorting, and dates

The list tools return one page at a time. Set the page length with `pageSize` (1 to 100) and the page with `page`, starting at 1. The last line of each page says whether there may be another page.

Each list tool has its own `sortBy` values, listed in its table. Every `sortBy` value implies a direction, such as newest first, and `sortOrder` (`asc` or `desc`) overrides it.

`startDate` and `endDate` take an ISO 8601 date such as `2026-11-01`, or a date and time such as `2026-11-01T12:00:00Z`. A time without a UTC offset is read as UTC.

## Output format

Every tool except the four `show-` tools takes an optional `format` argument: `text`, the default, or `json`. With `json`, a tool returns the same data as one JSON document that a script can parse. [`explore-stacks`](#explore-stacks) and [`get-dashboard`](#get-dashboard) are the exceptions: their JSON differs from the text as their sections describe. `reprocess-report` called with `"format": "json"` returns:

```json
{"database":"fred","id":5,"queued":true,"force":false}
```

* Field names follow the tools' argument names, such as `stackKeyId`, `application`, and `version`, and a crash group's `status` is the word `set-group-status` takes.
* `list-reports`, `list-groups`, `list-versions`, and `list-symbols` return `database`, an array named for what they list (`reports`, `groups`, `versions`, or `symbols`), `page`, `pageSize`, and `hasMore`, which is `true` when there may be another page.
* A value the text leaves out is `null`.
* An error is the same text in either format.
