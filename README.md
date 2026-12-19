# xwiki-scripts

[ctao-xwiki-reviewinactiveusers.vm](./ctao-xwiki-reviewinactiveusers.vm) is a
Velocity script for CTAO wiki administrators. It lists accounts with no
recorded event in the review period and lets an administrator disable selected
XWiki accounts after reviewing them together.

**A missing event does not prove inactivity.** Someone who only reads pages
may still need access. Check each account before confirming.

## Installation and settings

1. Create a dedicated page using XWiki 2.1 syntax. Restrict both viewing and
   editing to trusted wiki administrators before adding the script.
2. In **Source** mode, paste the entire file, including the outer Velocity
   macro and the HTML macro immediately inside it. When updating an existing
   page, replace the previous script in full. Keeping the scan inside the
   HTML macro prevents blank lines from pushing the report out of view.
   Use an author with the rights required to run the script. The page checks
   that the current user is signed in and has wiki administration rights.
3. For an initial read-only review, set `$allowDisable = false` before saving.
   Open the page in view mode and check the report and scan limits. To enable
   the selection controls after this check, set `$allowDisable = true` and save.

| Setting | Default | Effect |
|---|---:|---|
| `$scanLimit` | `100` | Examine the first N eligible profiles in alphabetical order. Set to `0` to scan all eligible profiles. |
| `$reviewDays` | `100` | Look back this many calendar days from the time of each request. Minimum 1. |
| `$maxResults` | `50` | Maximum rows shown and maximum selection size. Range 1–50. |
| `$allowDisable` | `true` | Allow live changes in view mode. Set to `false` for a read-only report. |

**The default permits live changes.** A small scan limit does not simulate
disabling an account.

## How to read the report

The XWQL query selects profiles with an active XWiki user object
(`active = 1`) and a creation date strictly before the cutoff. It excludes
profiles containing any `XWiki.OIDC.ConsentClass` object, regardless of its
state. This filter alone does not identify every OIDC login.

For each profile in the scan, the script requests the latest event associated
with the user's full reference. It requests one event from
`EventStream.searchEvents` without filtering by event type. The report lists
the following groups in order.

1. **No retained event** when the search returns no events.
2. Profiles whose latest event is strictly older than the cutoff, oldest
   first. Profiles sharing a timestamp are kept together before truncation.

**Matches** counts candidates within the scan. **Shown** applies the display
limit, including protected rows. **Skipped** counts profiles the script could
not evaluate. Investigate an incomplete scan before relying on its results.

There is no pagination. Reloading with the same eligible accounts and settings
returns the same alphabetical subset. Even with an unlimited scan, candidates
beyond the display limit may remain hidden. An unlimited scan can be slow
because each eligible account requires a separate event lookup.

The script uses the [legacy EventStream API](https://extensions.xwiki.org/xwiki/bin/view/Extension/Event%20Stream%20Module).
Check compatibility when upgrading XWiki.

## Disable selected accounts

1. Tick one or more profiles and click **Disable selected…** above the table.
   The current user, wiki administrators, built-in protected accounts and
   profiles that fail the protection checks cannot be selected.
2. Review the full profile names and latest events. Only rows marked
   **Ready to disable** count towards **Confirm disable (N)**. Choose
   **Cancel** to return to the report without changing any accounts.
3. Confirm once. The script rechecks eligibility, permissions, profile version
   and latest event timestamp for each submitted account. Changed or
   unavailable accounts are skipped. The other accounts can still be disabled.
4. Read each result. If the script cannot verify a change, check the profile
   directly. Changes are independent and there is no automatic rollback.
5. Click **Return to the report** when ready to run a fresh scan.

Both review and confirmation use CSRF-protected POST requests. Each repeats
the eligible-profile query but looks up events only for submitted profiles
still in the scan. Neither step automatically reruns the full report.
