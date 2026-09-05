FocusList Release Notes
=======================

# Release 0.7.6 - Date: 2026-09-04

Summary
-------
This release introduces live editor tracking with ITrackingPoint while preserving backward compatibility with the previous AnchorText and BeforeText model. It also adds automatic persistence when saving code documents, tracking preservation during item reordering, and auto-save before creating new list files.

Features
--------
1) Live Code Link Tracking with ITrackingPoint
•	Linked items can now use Visual Studio editor tracking through ITrackingPoint when the linked document is open and the stored anchor still matches the linked line.
•	This allows linked items to follow line movement more reliably while editing open documents.

2) Backward-Compatible Anchor Fallback
•	The existing AnchorText and BeforeText relocation logic remains in place for items that do not have an active tracking point.
•	On initial load, a tracking point is only activated when the normalized text at the stored linked line matches the saved AnchorText.
•	If there is no active tracking point, double-click navigation uses the previous anchor-based search without making assumptions or creating a new tracking point automatically.

3) Tracking State Indicator
•	Linked items now show a visual status indicator next to the linked line number.
•	A green indicator means the item currently has an active ITrackingPoint.
•	A red indicator means the item is using the fallback anchor-based behavior.

4) Save-Time Synchronization
•	Line number and anchor data are no longer updated on every text edit.
•	Instead, items with an active tracking point synchronize their current line and anchor information only when the list is saved.
•	This applies to normal saves, solution-close saves, and saving the current list before creating a new list.

5) Automatic Save on Document Edit
•	The to-do list is now automatically synchronized and saved whenever a code document is saved in Visual Studio.
•	This helps preserve ITrackingPoint updates when switching branches or after long editing sessions.
•	The save is triggered only when there are active tracked items or pending changes.

6) Auto-Save Before Creating a New List
•	When creating a new to-do list file, the current list is automatically saved first.
•	This ensures that ITrackingPoint updates are persisted before switching to a different file.

7) Manual Rebind for External File Changes
•	The toolbar now includes a Rebind Code Links action to manually rebuild code-link tracking after external file changes such as branch switches, merges, or file reloads.
•	This action reuses the existing anchor-based relocation logic, opens the linked documents, refreshes active tracking where possible, and saves the updated list state.
•	When an anchor is found on a different line, the item line number is updated so the list stays aligned with the current code.
•	Because it opens all linked documents involved in the rebind, it can also be used as a practical way to restore a focused working set of files from the current to-do list.

8) Open Storage Folder with Active List Selected
•	Clicking the Open Storage Folder button now opens Windows Explorer with the active to-do list file pre-selected, making it easier to locate and manage your stored lists.

Notes for users
----------------
- Tracking points are runtime-only and are not serialized into the to-do list file.
- Live tracking is available only while the corresponding document buffer is open in the editor.
- If a link loses active tracking, navigation still falls back to the stored AnchorText and BeforeText data.
- The to-do list is automatically saved when you save code documents (if there are tracked items or pending changes).
- Creating a new list file automatically saves the current list first.
- If code files were changed externally and tracking looks stale, use the Rebind Code Links toolbar action to rebuild the links manually.
- Rebind Code Links also opens the linked documents that participate in the refresh, which can help you quickly reopen the files relevant to the current list.

# Release 0.7.5 - Date: 2026-07-07

Summary
-------
This release introduces support for item-level external URIs, allowing to-do items and notes to link to resources outside the codebase.

Features
--------
1)	External URI Support for Items
•	Items can now store an external URI such as an Azure DevOps work item, Jira ticket, web page, or Obsidian link.
•	Code links and external URIs can coexist on the same item.

2)	Quick Open External Links
•	Items with an external URI display a dedicated action in the list so the linked destination can be opened directly.
•	This makes it easier to connect development tasks with external documentation, issue trackers, and knowledge bases.

Notes for users
----------------
- Web URLs and custom URI schemes depend on the operating system having a registered handler.
- Double-click behavior remains unchanged and continues to navigate to linked code locations.

# Release 0.7.4 - Date: 2026-07-04

Summary
-------
This version introduces a major change in how file paths are managed, significantly improving the portability of your to-do lists across complex development environments.

Features
--------
1)	Relative Path Support (Git Worktree Compatibility)
•	FilePath now stores relative paths with respect to the solution directory (.sln).
•	This allows to-do lists to be easily shared and work correctly across different clones, folders, or Git worktrees without losing any code links.
2)	Automatic Path Migration
•	The extension includes an automatic migration engine: when opening an older list containing absolute paths, the extension detects them and automatically converts them to the relative format, ensuring all your existing links are preserved.


# Release 0.7.3 - Date: 2025-12-30

Summary
-------
This release includes two bug fixes that improve linking and breakpoint behavior when items are attached to specific lines of code.

Fixes
-----
1) Restore editor caret after "Link to current line of code"
- Problem: After linking an item to the current line, the editor caret moved to the previous line (selection side-effect) which interrupted the editing flow.
- Fix: The original caret position (line and column) is preserved before reading the anchor/previous lines and restored after the operation. This avoids leaving the cursor on the wrong line.

2) Accurate breakpoint placement for linked items
- Problem: Setting a breakpoint used the stored line number directly, so adding/removing lines before the target could move the code and place the breakpoint at the wrong location.
- Fix: Breakpoint placement now reuses the same anchor-location logic used by the Double-Click navigation (anchor text + context check). The code opens the target file, searches for the best matching line using the anchor and surrounding context, and places the breakpoint at the located line (falling back to the stored line when necessary). The item relocation message is updated if the anchor is found on another line.

Notes for users
----------------
- No configuration changes required.
- Behavior should be transparent; please report any cases where an anchor search fails to find the expected line.

Acknowledgements
----------------
Thanks for testing and reporting the issues.
