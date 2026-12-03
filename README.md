# f5-toolkit-guard

Weekly documentation guard for the [George-F5-toolkit](https://george-f5-toolkit.pages.dev) site.

The site cites public F5 documentation pages as evidence for its commands and
runbooks. If F5 edits one of those pages, the citation may no longer match what
the site says. This repository watches those pages (plus the BIG-IP release
matrix K9412 and the hotfix/point-release matrix K9502, so a new F5 version or
hotfix shows up as a page change) and opens one GitHub issue per confirmed
change. It never touches the site, the registry, or anything else.

## How it works

- `watchlist.json` - the watched URLs and the last-seen hash of each page's
  normalized visible text. Baselines are recorded by the first Actions run
  (never seeded from another network, to avoid cross-network false positives).
- `scripts/guard.py` - reads each URL read-only, twice, seconds apart. Server-rendered
  pages use a plain HTTP fetch. my.f5.com K-articles (marked `"render": true`) use
  headless Chromium through Playwright, because a plain fetch only gets their
  JavaScript shell. If a rendered page is still near-empty, that entry is marked
  unwatchable with the reason instead of reporting noise.
  A page that disagrees with itself in one run is volatile and is skipped.
  A change is reported only when the same new hash appears on two consecutive
  runs. Two consecutive fetch failures are reported as a moved page.
- `.github/workflows/guard.yml` - manual runs from the Actions tab first; the
  weekly schedule (Mondays 04:17 UTC) is switched on in a one-line commit after
  two quiet proof runs.
- `scripts/cleanup.py` - one-off, closes false-positive issues if a proof run
  ever creates them.

## What a [guard] issue means

A cited page changed or could not be fetched. Someone should re-read the page
and decide whether the site's commands or version notes need an update.
Nothing is changed automatically.

## Pages that need a real browser (phase 2)

The 16 my.f5.com K-articles, including the BIG-IP release matrix K9412 and the
hotfix matrix K9502, return a JavaScript app shell to a plain fetch. They are
watched by rendering the page in headless Chromium instead. The weekly job
installs Playwright and Chromium before it runs; that adds about a minute per run.

Cost: $0. Public repository, so GitHub Actions minutes are free, and the
Playwright install adds no paid service.
