# Managing your NE Post & Polish website

Your homepage is one main file, plus a folder of photos. There is nothing
to compile and nothing to install. Edit a file, save it, and the live site
updates within a minute or two.

## The files

- `index.html` — the homepage and the partners view. The words, colors,
  layout, quote form, prices, and photo file names are all in this one file.
- `assets/` — the photos used by the homepage. They are `.webp` files.
- `ask.html` — the separate Ask page. It has its own copies of the phone
  number and email.
- `thanks.html` — the “Request received” page people see after the quote
  form. This is the one page that still uses `styles.css`.
- `styles.css` — colors and layout for `thanks.html` only. It does **not**
  control the homepage.
- `images/` — the old photo gallery. The new homepage does not use it.
- `favicon.ico` and `apple-touch-icon.png` — the small site icons. Leave
  them alone.
- `CNAME` — the file that keeps the site at its web address. Never delete
  or edit it.
- `MANAGE.md` — this guide.

## How to edit (on your phone, in the GitHub app)

1. Open the GitHub app and go to `habitatconcepts / NE-Post-Polish-static`.
2. Tap the file you need, usually `index.html`.
3. Tap the pencil icon (top right) to edit.
4. Use Find to search for the exact words you can see on the page. Change
   those words. The old `<!-- EDIT: ... -->` markers are gone, so do not
   look for them.
5. Make your change, scroll down, tap **Commit changes**.

That is it. The site rebuilds itself.

## Common edits

- **Change a headline or paragraph:** search for the words you see on the
  page, then edit the words between the tags, e.g.
  `<h1>Your words here</h1>`. Do not delete the `<h1>` or `</h1>`.
- **Change the phone number:** do this in **both** `index.html` and
  `ask.html`. Search for `696-6857` and replace every match, including the
  `tel:+14016966857` links. The homepage has many matches; the Ask page
  has 2.
- **Change the email:** do this in **both** `index.html` and `ask.html`.
  Search for `Nepostandpolish@gmail.com` and replace every match. The
  homepage has many matches; the Ask page has 1.
- **Swap a homepage photo:** use `assets/`, not `images/`. The safest way
  is to upload the new photo with the **exact same file name** as the old
  one, replacing it. If you use a new name, also change that
  `assets/...` name in `index.html` to match. Homepage photos should be
  `.webp` files.
- **Change a homepage color:** open `index.html`, find the `<style>` part
  near the top, and edit the color codes in the first `:root{` list. That
  is where the homepage colors live. There is also a dark-mode `:root{`
  list just below it; if the color must match in dark mode, change it
  there too. Editing `styles.css` will only change `thanks.html`.
- **Add a town to the service area:** a town name lives in 3 places in
  `index.html`: the search-data list near the top (`areaServed`), the
  homepage service-area list, and the partners-view service-area list.
  All 3 must match. This one is easy to miss a spot on — hand it to
  Phoenix if you want it done clean.
- **Partners view:** it is inside `index.html`, after the homepage
  sections. Keep partner prices to the regular published prices only.
  Do not put packet-only season prices on the website.
- **Change a price:** hand it to Phoenix. Do not change prices by hand.
  One price can appear in many places — `$349` appears 9 times and
  `$470` appears 8 times in `index.html`, including the quote-form
  choices and the search-data price range. If one spot is missed, the
  site can disagree with itself.

## Do not delete

The homepage has a few blocks that keep it working. Do not delete these
from `index.html`:

- The Google tag near the top (it starts with
  `<!-- Google tag (gtag.js) -->`).
- The page description line (`name="description"`).
- The two icon links (`favicon.ico` and `apple-touch-icon.png`).
- The search-data block (`application/ld+json`). It carries the phone,
  email, service-area towns, and price range.
- The whole `<style>...</style>` block, including both `:root{` color
  lists.
- The whole quote-form block, including the hidden fields and the photo
  upload field.
- The `<script>...</script>` blocks near the bottom. They run the
  partners view, the build-your-own choices, and the calculator.
- Any `assets/...` photo reference, unless you are changing it to match
  a photo you uploaded with a new name.

## Rules that keep the site working

- Never delete anything inside `<...>` brackets — only change the words
  between them.
- Photo file names are case-sensitive: `Photo.webp` and `photo.webp`
  are different files.
- Never delete or edit `CNAME`.
- Never rename a file in `assets/` without updating its `assets/...`
  reference in `index.html`.
- If the site ever looks broken after an edit, tell Phoenix what you
  changed and it can be undone in seconds.

## Quote form

The “Get a quote” form sends requests straight to
Nepostandpolish@gmail.com (free, via FormSubmit — no account needed).

- FormSubmit's first-use step: the first time someone submits, FormSubmit
  emails you an activation link. Click it once and quotes flow in after
  that.
- To send quotes somewhere else, edit the form's `action=` address in
  `index.html` (search for `formsubmit.co/`).
- After submitting, visitors land on `thanks.html` (“Request received”).
