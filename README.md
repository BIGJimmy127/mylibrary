# Jimmy's virtual library

A personal bookshelf you can walk along: every book I've read or want to read on Goodreads, shown as a 3D spine with its real cover art and a spine colour sampled from that cover.

- Hover a spine to lift it and see its details; click it to slide the book out into a large front-cover view.
- Search the shelves, filter by genre, or sort by colour, author, title, year or height.
- "Pick a book for me" pulls a random book off the shelf.
- **Listen** to any book over generated background music that matches its mood. Twelve public-domain classics have their full text, chapter by chapter, to read along with.
- A night mode, reading stats, and a link to any single book (`#book-<id>`).

Built from the [Virtual Library Build Guide](https://github.com/carollia99/virtual-library-guide).

## Running it

It is a static site, with no build step: `index.html` plus the `covers/` and `audio/` folders.

- **GitHub Pages:** in the repo's **Settings → Pages**, set **Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` then publishes the site on every push to `main`.
- **Locally:** serve the folder with any static server, for example `python3 -m http.server`, then open http://localhost:8000. Opening `index.html` straight from disk won't load the chapter files.

## The Claude version

The same page also runs as a Claude artifact. There it gains features that need Claude's services and so are hidden here:

- plain-English search across the shelves and any other book
- the "Ask the librarian" chat
- a reading voice
- discussion questions and quizzes
- visitor notes, hearts and votes, and recommendations
- my own ratings, notes, shelves and cover photos

## Credits

- Book data and cover images come from my Goodreads shelves. The covers belong to their publishers and illustrators.
- The public-domain texts are from [Project Gutenberg](https://www.gutenberg.org/) (via [GITenberg](https://github.com/GITenberg)) and [Standard Ebooks](https://standardebooks.org/) (Winnie-the-Pooh).
- The short book introductions were written for this site.
- Fonts: Cormorant Garamond, Karla and Space Mono from Google Fonts.
