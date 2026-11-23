---
name: books
description: "Micro.blog for 7robots: bookshelves, books and reading goals, blog posts, and the commonplace-book . Tools are the 7robots portal tools prefixed books_."
---

# Micro.blog: books, posts and the commonplace book

MCP server for Micro.blog. Use these tools to manage bookshelves, add/remove books, track reading goals, write blog posts, and run the commonplace-book routine.

## Data Model

- **Bookshelves** contain books. Each bookshelf has an `id` and a `name`.
- **Books** belong to a bookshelf. Each book has an `id`, `title`, `author`, optional `isbn`, and optional `cover_url`.
- **Reading Goals** track yearly reading targets with a `goal_id`, `value` (target), and `progress` (current count).

## Available Tools

### Bookshelf Management

| Tool | Description |
|------|-------------|
| `books_get_bookshelves` | List all bookshelves |
| `books_get_bookshelf_books(bookshelf_id)` | List books in a bookshelf |
| `books_add_bookshelf(name)` | Create a new bookshelf |
| `books_rename_bookshelf(bookshelf_id, name)` | Rename an existing bookshelf |

### Book Management

| Tool | Description |
|------|-------------|
| `books_add_book(title, author, bookshelf_id, isbn?, cover_url?)` | Add a book to a bookshelf |
| `books_move_book(book_id, bookshelf_id)` | Move a book to a different bookshelf |
| `books_remove_book(bookshelf_id, book_id)` | Remove a book from a bookshelf |
| `books_change_book_cover(bookshelf_id, book_id, cover_url)` | Update a book's cover image |

### Reading Goals

| Tool | Description |
|------|-------------|
| `books_get_reading_goals` | List all reading goals |
| `books_get_goal_progress(goal_id)` | Get progress toward a specific goal |
| `books_update_reading_goal(goal_id, value, progress?)` | Update a goal's target or progress |

### Blog posts (Micropub)

| Tool | Description |
|------|-------------|
| `books_get_blog_config` | The account's blogs (destination uids) and media endpoint |
| `books_list_categories(destination?)` | Post categories |
| `books_list_posts(limit?, offset?, destination?)` | Recent posts, newest first |
| `books_get_post(url)` | One post's exact source |
| `books_upload_image(image_url)` | Copy an image to micro.blog; returns its micro.blog URL |
| `books_create_post(content, title?, categories?, draft?, published?)` | Publish, save a draft, or schedule (future `published`) |
| `books_update_post(url, title?, content?, categories?)` | Replace those fields |
| `books_delete_post(url)` | Delete; asks the human to confirm first |

### Commonplace book

| Tool | Description |
|------|-------------|
| `books_find_book_cover(title, author?)` | Open Library covers: `cover_url` plus `source_url` to credit |
| `books_format_commonplace_post(...)` | Preview the post; changes nothing |
| `books_post_commonplace_quote(...)` | Publish one quote in the house format |

## Commonplace routine

Craft is the source of truth. Each quote is its own doc in the Craft folder
**anthologia/commonplace**, and the doc **Commonplace Index** splits them into
"Posted to micro.blog" and "Not yet posted". Craft is a separate connector; this
server only touches micro.blog and Open Library.

Every 4 days at about 9am ET, post one unposted quote, with no preview (the owner
approved this):

1. Read the Commonplace Index and take the top entry under "Not yet posted".
2. Read that doc. The quote is its `>` blocks, one paragraph each. Note the
   Source file, Book/Source, Author, "Attribution in file", and any image with its
   credit line.
3. If the doc has no image, call `books_find_book_cover(title, author)`, pick the
   candidate matching the book, and add the image to the Craft doc with a credit
   line `Cover image: [Open Library](<source_url>)` under it.
4. Call `books_post_commonplace_quote` with:
   - `doc_name`: the Source file (`hypomnemata/We-make-plans.md` becomes the
     title "We make plans")
   - `paragraphs`: the quote exactly as written
   - `attribution`: the "Attribution in file" line as written, or else
     "Author, Book"
   - `image`: url, alt ("<Book> by <Author> book cover"), credit_name, credit_url
   It refuses if a recent post already has the title; then pick the next quote.
5. Update Craft: in the doc, set Status to Posted and add the Post URL and
   Published date; in the index, move the entry to "Posted to micro.blog" with
   the date.
6. Tell the owner how it went: the title, the URL, and any `warnings`.

The server enforces the format: the Commonplace category, the attribution at the
bottom of the quote, 📚 💬 in every post (for micro.blog Discover), curly and
matched quote marks, and the cover copied to micro.blog at 400px with alt text
and a credit line.

House rules:

- Keep deliberate stylings exactly as written (like "blackswangreen"). Never add
  [sic] or "fix" them.
- The Last of the Mohicans quote stays credited to Cooper. Don't flag it again.
- Outside the scheduled routine, change things on micro.blog only when asked.
- Never modify GitHub. The old 7robots.github.io archive is read-only.

## Bookshelves

Add, move and finish books on the owner's shelves when asked: Currently
reading, Want to read, Finished reading, and reading next. For a re-read, use
the same edition as before.

## Query Tips

- Always call `books_get_bookshelves` first to discover available bookshelf IDs before operating on books.
- Use `books_get_bookshelf_books` to find a book's ID before moving, removing, or updating its cover.
- When adding a book, `isbn` and `cover_url` are optional — provide them if available for richer metadata.
- Reading goals are typically yearly. Use `books_get_reading_goals` to find the goal ID, then `books_update_reading_goal` to adjust the target or log progress.
