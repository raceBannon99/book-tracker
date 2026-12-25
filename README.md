# Book tracker (working tool)

Rick Howard's reading log: books read by year, currently reading, and want to read.
Served by GitHub Pages from this `book-tracker` branch only (no Library content lives here).

- `index.html` is the whole app. `books.json` is the master list (since the GoodReads import on 2026-12-25).
- `covers/` holds downloaded cover images. Books added from the page may carry a `coverUrl` until Claude saves the image here.
- The page saves edits straight to `books.json` on this branch through the GitHub API with a fine-grained token kept in the browser.
