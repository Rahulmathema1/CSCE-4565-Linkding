# Bookmark visibility test results

Rahul Mathema tested bookmark visibility in a local linkding 1.47.0 instance.
The owner account (`owner_a`) saved two bookmarks. The reader account
(`reader_b`) had an empty personal collection. Visitor checks used a signed-out
browser session.

[Source baseline](source-baseline.txt)

| Test | Observed result | Evidence |
|---|---|---|
| Owner opens Bookmarks | Both bookmarks appeared. Only “CSCE4565 Shared Bookmark” had the Shared label. | ![01 – Owner view](01-owner-bookmarks.png) |
| Signed-in reader opens Shared bookmarks | The reader saw only “CSCE4565 Shared Bookmark,” attributed to `owner_a`. | ![02 – Reader view](02-reader-shared.png) |
| Owner removes sharing from that bookmark | The reader’s Shared bookmarks page became empty. Both bookmarks remained in the owner’s collection. | ![03 – After unsharing](03-reader-after-unshare.png) |
| Visitor opens Shared bookmarks after the owner shares the bookmark again | With public sharing off, the page was empty. Turning public sharing on made only the shared bookmark visible. Turning it off again returned the page to empty. | ![04 – Off](04-visitor-public-sharing-off.png) · ![05 – On](05-visitor-public-sharing-on.png) · ![06 – Off again](06-visitor-public-sharing-off-again.png) |
| Owner requests `GET /api/bookmarks/` | HTTP 200. The API returned both bookmarks, one with `shared=True` and one with `shared=False`. | ![07 – Owner API](07-owner-api-bookmarks.png) |
| Reader requests `GET /api/bookmarks/` | HTTP 200. The API returned a bookmark count of 0, matching the reader’s empty collection. | ![08 – Reader API](08-reader-api-bookmarks.png) |

Across these checks, the private bookmark appeared only in the owner’s results.
The reader could see the shared bookmark on the Shared bookmarks page while
the reader’s personal API collection remained empty.

## Static analysis of bookmark visibility code

We scanned two Python files from linkding 1.47.0, commit `27b7303`.
The API routes select the query for a personal bookmark request. The query
code filters bookmarks by owner and applies the sharing settings.

Bandit scanned 534 lines across the two files, reported zero issues, and
skipped zero files. Screenshots 01–08 document how bookmark visibility
behaved for the owner, reader, and signed-out visitor.

[API routes](bandit-source/bookmarks/api/routes.py) · [Bookmark queries](bandit-source/bookmarks/queries.py) · [Bandit report](bandit-bookmark-review.txt)

![Bandit terminal output showing 534 lines scanned and zero issues reported](09-bandit-bookmark-review.png)
