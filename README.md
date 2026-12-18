# xwiki-scripts

Groovy scripts for [XWiki](https://www.xwiki.org/) instances operated in the
CTAO (Cherenkov Telescope Array Observatory) context.

CTAO uses XWiki as its internal collaboration and documentation platform.
Account hygiene is part of identity management: dormant accounts should be
reviewed regularly. The scripts in this repository support that by querying
XWiki's data model directly (HQL / XWiki API) from script pages.

## Contents

| Script | Purpose |
|---|---|
| `scripts/inactive-users.groovy` | Proposes a list of users with no document event in the last *N* days |

## Usage

1. In XWiki, create a page and set its content type to **Groovy** (or wrap the
   script in `{{groovy}}...{{/groovy}}` in wiki syntax).
2. Adjust the parameters at the top of the script (e.g. number of days).
3. View the page with the required rights (typically programming rights for HQL).

## Notes

- Scripts run with the rights of the executing user unless the page has
  programming rights; handle user lists confidentially.
- "Event" is approximated by document modification (`XWikiDocument.date`).
