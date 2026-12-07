# Bill Sefekar website: how to change things

Live site: https://top-dynamos.github.io/william-sefekar/
Repo: github.com/Top-Dynamos/william-sefekar, branch main. GitHub Pages serves the repo root.

The site is generated. Edit the source in this folder, run the build, then upload what changed.

    python3 build.py        # writes dist/ and runs the checks
    cp -r images dist/      # the photographs are not regenerated
    python3 -m http.server 4175 --directory dist     # preview at localhost:4175

The build fails if a page has an en dash or em dash in visible text, more than one h1,
a title over 70 characters, a description outside 110 to 320 characters, broken JSON LD
or a link to a page that does not exist.

## Where each kind of content lives

| To change | Edit |
|---|---|
| A video, or add one | `data/videos.json`. Fields: `id` is the YouTube id, `t` is the title shown, `cat` is one of Music, Teaching, Broadcasts, Books and talks, Community, `note` is the small grey line |
| Phone, email, channel links | `data/site.json` |
| The January 2027 show, or the next one | `EVENT_SCHEMA` and `event_block()` in `build.py`, and `ics()` for the add to calendar file |
| The Eventbrite link | `EVENTBRITE` at the top of the event section in `build.py`. It currently points at the Wild Rover organiser page because the listing for this date was not published yet |
| A page's words | the matching function in `build.py`: `home`, `about`, `teaching`, `books`, `music`, `speaking`, `moments`, `recognition`, `community`, `events`, `videos`, `contact` |
| The persistence philosophy, shown on four pages | `philosophy()` and `COOLIDGE` in `build.py`. Change it once and every page updates |
| What he offers for booking | the `SERVICES` list in `build.py` |
| Colours, type, spacing | `assets/site.css` |
| Navigation | the `NAV` list at the top of `build.py` |

## Waiting on Bill

These places are built and marked in the page, so the material drops in without a redesign.

- The bookmark photograph, on `moments.html`.
- Student appreciation notes and classroom photographs, on `moments.html`. Names and any
  identifying details of children must be removed before anything is published.
- Award and certificate photographs, and television appearance material, on `recognition.html`.
- The flyer for the January show, on `events.html`.
- The title, cover and date of the book in progress, on `books.html`.
- The exact detail of his father's part in founding the East Lake Community Library,
  on `community.html`.
- Confirmation that the wallet keepsake is on page thirty of American Dreamer, and the
  name he gives the keepsake itself, on `about.html` and `books.html`.
- The direct Eventbrite listing for 17 January 2027, on `events.html`.
- Whether he holds a Bachelor of Arts from the University of Maryland. One published
  profile says 1969, another says he took coursework only, so the site names only the
  1975 master's, on `about.html`.

## Rules that do not bend

- No dashes in anything a reader sees, in words or in decoration. Use a colon, a comma,
  a full stop or a chevron. The build checks this.
- Never invent an award, a quote, a student, a ticket link or a photograph of a real event.
- Children are never identifiable.
- Back up the live repo before uploading. Backups live in
  `~/Documents/Bill Sefekar/Backups/<date>/` on the Mac.

## Deploying

Upload only the files that changed, through the GitHub web uploader, in Tahir's Chrome
signed in as tahirbilal16@gmail.com. Order: `assets/`, then `events/`, then the pages and
`sitemap.xml`, `robots.txt` and `llms.txt`. Never delete anything. Then check each file
against the live URL before calling it done.
