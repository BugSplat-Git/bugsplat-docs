# Stack Explorer

A crash group tells you which function was at the top of the stack. The Stack Explorer shows you every call path that led there, sized by how many crashes took each one. With it you can spot the one caller behind most of a group's crashes and open exactly those crash reports.

## Opening the Stack Explorer

Open a crash group from the [Summary](https://app.bugsplat.com/v2/summary) page, then click **Call Stack Explorer** on the Crash Group page. The Stack Explorer covers the date range in the date picker at the top of the page.

The summary at the top shows the group's ID, the function at the top of the stack, how many crashes the group has, and how many distinct stacks those crashes have. Click **View all crashes** to open the [Crashes](https://app.bugsplat.com/v2/crashes) page filtered to the group.

<figure><img src="../../.gitbook/assets/stack-explorer.png" alt="Stack Explorer with the treemap and legend at the top, the bar for the selected frame under them, and the call tree with its toolbar below"><figcaption><p>The Stack Explorer</p></figcaption></figure>

## Treemap

The treemap at the top gives each distinct call stack in the group a box, sized by its crash count, so the biggest boxes are the stacks that crash most often. Stacks that share callers sit next to each other in the same color. The legend beside the treemap lists those callers and their crash counts. Hover over a caller in the legend to see its full name and file.

Each box is labeled with the frame where its stack branches off from the others in the group, along with its file and crash count when the box has room. Hover over a box to see its full call path.

On a wide screen, the treemap, the bar under it and the tree's toolbar stay at the top of the page while you scroll through the tree, so they're in view however deep the stacks go. On a short window or a phone, only the tree's toolbar stays at the top.

## Tree

The tree below the treemap starts at the function at the top of the stack and lists its callers below it, one frame per row. A row shows the function, its file and line, how many crashes passed through that frame, and that frame's share of the group's crashes, drawn as a bar. Hover over the file name to see the full path.

A frame with only one caller is listed at the same indent as that caller, joined to it by a thin line that ends in a short tail at the last frame, so a stretch of the stack with no branches reads like an ordinary call stack. The tree indents only where a stack branches into two or more callers. Those branch points have an arrow that opens or closes the callers below them.

Below a path's last branch point, the tree shows only the first frame and folds the rest of the stack into a row such as **4 more frames**. Click that row to see those frames, and **Show fewer** to fold them again.

The toolbar at the top of the tree holds its controls. Use **Depth** to choose how many branch points to open along each path: click **−** or **+**, or type a number. The number after **of** is the most branch points on any path in the group. **All** opens every branch point. Click **Expand busiest path** to open the path with the most crashes all the way to the bottom of the stack and select its last frame.

## Finding a function

Type in **Search functions**, in the tree's toolbar, to highlight every frame whose function matches. The number of matching frames appears next to the box. The tree opens to show each match, and the treemap fades the boxes for stacks that don't pass through one.

## Viewing the crashes for a call path

Click a box in the treemap, a caller in the legend, or a row in the tree to select that frame. The treemap outlines the boxes for the stacks that pass through the selected frame, and the tree opens to its row. The bar under the treemap shows the selected frame's function, file and line, crash count, share of the group, and how many distinct stacks pass through it.

Click **View crashes** in that bar to open the Crashes page filtered to the crashes whose call stack passed through that frame, for the same date range. For the frame at the top of the stack, **View crashes** opens every crash in the group.

{% hint style="info" %}
The Crashes page also applies any application and version selections you've made there, so its count can be lower than the count in the Stack Explorer.
{% endhint %}

## Large crash groups

A group with many different call paths may have more frames than the Stack Explorer can show at once. When that happens, a banner says so and the Stack Explorer shows the call paths with the most crashes. Choose a shorter date range to see every call path.

Some crash reports arrive without a call stack, so they can't appear in the tree or the treemap. When a group has crashes like these in the selected date range, a note under the tree's toolbar says how many there are. The crash count at the top of the page counts only crashes with a call stack, and **View all crashes** opens every crash in the group.
