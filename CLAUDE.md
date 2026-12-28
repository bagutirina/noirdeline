# Adelina Vancea — portfolio site

Single-page portfolio for Adelina Vancea, cinematographer & photographer based in Tokyo.
Live at https://noirdeline.vercel.app/ — every push to `main` on GitHub
(`bagutirina/noirdeline`) deploys automatically on Vercel (about a minute).

## Who you are talking to

The person using you is Adelina (or Irina, who built the site). Neither is a
developer. Explain in plain language, no jargon, and keep replies short.
Reply in the language they write in (often Romanian).

**Never run git commands (commit, push) yourself.** After you finish an edit,
tell them to open GitHub Desktop, check the changed files, write a short
message, and press "Commit to main" and then "Push origin". See the last section.

## How the project is built

- Everything lives in ONE file: `index.html` (HTML + CSS + JavaScript together).
  There is no build step. Do not split it, do not add frameworks.
- Images are in `images/`. Social-media preview image: `images/og.jpg`.
- Edit only `index.html` in the project root.

### Hard rules (do not break these)

1. Do not delete or rename existing images. The site refers to them by exact filename.
2. Change only what was asked. This is a finished, tuned design (spacing,
   animations, mobile behaviour). No "cleanup", no restyling, no new features
   unless explicitly requested.
3. After editing, check the script for syntax errors before saying you are done:
   extract the largest `<script>` block and run `node --check` on it, if Node is
   available. If a check is not possible, say so.
4. Do not touch `images/og.jpg` or the `og:` / `twitter:` tags in `<head>` unless asked.
5. Never write a role, date or place you are not sure of. **Ask first.**

## Task 1 — Add a new video (most common)

A video appears in two places in `index.html`: the **Reel** (film strip) and
the **Credits** table. Search for `const reelItems` and `const credits`.

**Ask Adelina these questions before editing, all in one message:**

1. The YouTube link.
2. What was her role? (e.g. Camera Operator, Camera Operator & Editor, DP,
   1st AC, 2nd AC, Focus Puller, Editor...)
3. Month and year of the release or shoot.
4. Where was it shot? (default "Tokyo, JP")
5. Type: Music Video, Short Film, Commercial, Film/TV...
6. Optional: cast line (shown in Credits under the title), IMDb link (use it
   as the Credits `url` instead of YouTube).
7. Should it also be in the Reel, or only in Credits? Reel is for the best
   work. Where in the order? (Default: newest first within its group, see
   the Credits groups below.)

**Get the real title** from YouTube, don't guess it:
`https://www.youtube.com/oembed?url=<video link>&format=json`
Use the format `Artist - Song title`, without "(Official Music Video)" or similar.

### Reel entry (`reelItems`, newest first)

```js
{ id: "YOUTUBE_ID", title: "Artist - Song", role: "2026" },
```

`id` is the part after `v=` or after `youtu.be/`. `role` holds the YEAR as a
string; this is how the reel cards show it.

### Credits entry (`credits`)

```js
{
  name: "Artist",
  group: "other",                    // "netflix" or "other" (see below)
  type: "Music Video",
  sub: "Camera Operator & Editor",   // Adelina's role
  loc: "Tokyo, JP",
  year: "Dec 2026",                  // "Mon YYYY"
  url: "https://youtu.be/YOUTUBE_ID",
  cast: "optional cast line",        // omit if none
},
```

- Credits are shown in groups, with a small label above each. The groups are
  defined in `const creditGroups` (just above `const credits`): an `id` and the
  `name` shown on the site, in display order. Right now:
  1. `netflix` → **Netflix Series**
  2. `other` → **Film, Music Video & Commercial**

  Every credit has a `group: "..."` line with one of those ids (add it right
  after `name`). A new Netflix project gets `group: "netflix"`, everything else
  `group: "other"`. Inside a group the order is the order in `credits`:
  chronological, newest first, so put a new item at the top of its group's rows.
  The labels and the numbering (which continues across groups) are generated
  automatically, so never add them by hand. To add, rename or reorder a group,
  edit only `creditGroups` (and set `group` on the credits that belong to it).
- A date range that should stay on one line on phones: write
  `'Sep 2021<br class="date-break" />– Mar 2022'`.
- The name shows without the type, so don't repeat "Music Video" in `name`.

## Task 2 — Add photos to a gallery

Galleries live in `const photoCats` (search for it). Each category has a
`folder` (like `images/events`) and a `photos` list.

1. Ask which category: Portraits, Event Photography, Product Photography,
   Street Photography, Outdoors, or Graphic Design.
2. The photo must already be copied into that category's `images/<folder>/`.
   If it is not, tell Adelina to copy it there first (don't move files for her).
3. Read the real pixel width and height of the file (use a script or image
   tool; don't guess). Add one line at the **end** of that category's `photos`:
   `{ file: "name.jpg", w: 1920, h: 1080 },`
4. The filename must match exactly, including upper/lower case and the extension.
5. The category cover (`main`) is a separate file. Change it only if asked.
6. Large photos: ideally around 1920px wide and under ~500 KB, or the site
   loads slowly. If a file is much bigger, offer to make a smaller copy.

## Task 3 — Other common edits

- **About photos:** `.about-photos` in the About section (4 tilted photos). They are
  `images/about_2.jpg` to `about_5.jpg`. Keep `alt` text describing the photo.
- **Career timeline in About:** `.career-item` blocks in the About section HTML.
- **Text changes:** find the text and edit only that. Keep the other parts of the line.
- **Link preview (what appears when sharing the link):** the `og:image` tag in
  `<head>`, pointing to `images/og.jpg` (1200×630). If it is replaced, tell
  Adelina that WhatsApp/Facebook keep the old preview for people who got the
  link before; adding `?v=2` to the link bypasses that.

## Publishing (explain this to Adelina after every edit)

1. Open **GitHub Desktop** (the project is already cloned).
2. On the left it lists the changed files. Check they are the ones expected
   (`index.html`, and the new image if any).
3. Bottom left: type a short message (e.g. "add Kr-Hybrid video") and press
   **Commit to main**.
4. Press **Push origin** (top).
5. After about a minute, check https://noirdeline.vercel.app/ (refresh with
   Ctrl+F5).

If something looks broken after publishing, don't panic: in GitHub Desktop,
History tab → right-click the last commit → **Revert changes in commit**, then
Push origin again. The previous version is back in a minute.

Before starting any work, if GitHub Desktop shows a **Pull origin** button,
press it first. It means someone else (Irina) changed the project, and this
avoids conflicts.
