# CSCE-4565-Linkding

# A Focused Security Assessment of linkding

University of North Texas · CSCE 4565 Software Security

This project examines who can see a bookmark in linkding when its owner changes the sharing settings. We tested the same bookmarks as the owner, a second signed-in user, and a signed-out visitor. We also reviewed the Python code behind the bookmark lists and ran a focused Bandit scan.

**[View the test results and screenshots](evidence/bookmark-visibility-results.md)**

## Assessment setup

| Item | Details |
| --- | --- |
| Application | linkding, a self-hosted bookmark manager |
| Assessed version | 1.47.0, archive revision `27b7303baf41bb28babc610ac8eaa486e1ddfab5` |
| Environment | Docker on WSL, accessed locally on port 9090 |
| Owner account | `owner_a` saved one private bookmark and one shared bookmark |
| Reader account | `reader_b` had an empty personal bookmark collection |
| Visitor | A signed-out browser session |

The [source baseline](evidence/source-baseline.txt) records the archive name, version, revision, and SHA-256 digest.

## Bookmark visibility results

| Test | Observed result |
| --- | --- |
| Owner opened the personal bookmarks page | Both bookmarks appeared. Only one had the Shared label. |
| Reader opened the shared bookmarks page | The reader saw the shared bookmark. After the owner removed sharing, the page was empty. |
| Visitor opened the shared bookmarks page | With the bookmark shared, the visitor saw it only while public sharing was enabled. Turning public sharing off again returned the page to empty. |
| Owner and reader requested `GET /api/bookmarks/` | Both requests returned HTTP 200. The owner received two records and the reader received zero. |

The reader could see a bookmark on the shared page while their personal API list remained empty. The two views answer different questions: which bookmarks other users have shared, and which bookmarks belong to the requesting user.

## Static code analysis

We examined two Python files that explain the observed behavior. The [API routes](evidence/routes.py) pass the requesting user to the personal bookmark query. The [query code](evidence/queries.py) filters personal bookmarks by owner and checks sharing settings when selecting bookmarks for a shared list.

Bandit scanned **534 lines of code** across these two files, reported **zero issues**, and skipped **zero files**. The scan covered the two selected files. The browser and API tests provide separate evidence of how visibility behaved.

[Read the Bandit report](evidence/bandit-bookmark-review.txt) · [View the terminal screenshot](evidence/bandit-bookmark-review.png)

To repeat the scan from the root of the extracted linkding source archive:

```bash
uvx bandit -f txt bookmarks/api/routes.py bookmarks/queries.py
```

## Project team

Rahul Mathema, Bishika Pokharel, Dario Rocha Perez, and Ryan Muscove.

Rahul recorded the local bookmark visibility checks. The team uses branches and pull requests to document contributions and review evidence.

[Upstream linkding source at the assessed revision](https://github.com/sissbruecker/linkding/tree/27b7303baf41bb28babc610ac8eaa486e1ddfab5)
