# Book tracker (working tool)

Rick Howard's reading log: books read by year, currently reading, and want to read.

- `index.html` is the whole app. `books.json` is the master list (since the GoodReads import on 2026-12-25).
- `covers/` holds cover images. Books added from the page may carry a `coverUrl` until Claude saves the image here.
- The page saves edits straight to `books.json` on `main` through the GitHub API, using a fine-grained token kept only in the browser.
