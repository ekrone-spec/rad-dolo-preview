---
name: rad-journal-post
description: Publish a journal post on raddolo.com from text Rad Dolo supplies, optionally with an image and a ShopMy collection link. Use whenever Erik pastes a blog post, article text or "speaking points" from Rad, with or without a ShopMy link or photo, or asks to add, replace or update a journal post or a homepage shop card on the Rad Dolo site. Starts from the approved example posts in this folder, keeps Rad's wording, enforces the site's no hyphen rule, wires the shop link, runs the checks, ships and verifies live.
---

# Rad Dolo journal post

Rad writes; we publish. Her wording is kept. Our edits are limited to the house
rules below, formatting, and the closing shop link. Never invent facts about
her, her clients, prices or results.

## Start from the examples

Read the posts in `examples/` before writing anything. They are approved and
show the exact frontmatter, heading style, voice and closing link:

- `winter-outfit-formula.md`: long post, numbered sections, ShopMy link
- `holiday-gift-guide.md`: whole-photo collage (`feature: full`), gift card section
- `how-i-styled-the-fall-segment.md`: written from a photo when Rad's points were missing

## Steps

1. **Read what Erik pasted.** Separate Rad's own words from any quoted older
   text in an email thread. If she asks for something ("can I give speaking
   points"), the request is not the content: ask or work from what she sent.
2. **Collection link.** Strip tracking parameters (`?fbclid=`, `utm_`). Confirm
   it resolves: `curl -s https://api.shopmy.us/api/collections/<id>` returns a
   name and pins. Note its name.
3. **Image.** If Erik gave one, save it at repo root as `blog-<slug>.jpg`,
   resized: `sips -s format jpeg -s formatOptions 78 --resampleWidth 1200 <in> --out blog-<slug>.jpg`.
   If none, use the collection's cover from the live function:
   `curl -s "https://www.raddolo.com/.netlify/functions/shop-image?u=<urlencoded collection url>" -o /tmp/x.img`
   then resize the same way. For a collage, tall graphic or anything with
   text in it, add `feature: full` so the article shows it uncropped.
4. **Write `content/journal/<slug>.md`.** Frontmatter as in the examples: title,
   date (today, from `date +%Y-%m-%d`), category (one of Closet edit, Wardrobe,
   Shopping, Packing, Men's styling, Events, The journal), minutes (about 200
   words a minute), description, image, optional feature. Body: her text with
   `##` headings. End with
   `<a href="<collection url>" target="_blank" rel="noopener noreferrer">Shop my …</a>`.
5. **House rules on her text.** No hyphens and no em or en dashes in visible
   copy: "T-shirt" becomes "tee", "straight-leg" becomes "straight leg",
   "go-to" becomes "go to", "mass-produced" becomes "mass produced". The Venmo
   handle @Radmila-Dolokhanova is the only exception. Fix obvious typos only
   ("peak" for "peek"); leave her phrasing even when clunky, and say so.
6. **Homepage shop card, if asked.** Edit `content/shop.json`: title, url,
   `"image": ""` so the function fetches the cover. Three cards; card three is
   the wide one.
7. **Counts.** Raise `EXPECT` in `qa/audit.py`: posts +1 and sitemap +1 per post.
8. **Review.** A fresh subagent that has not seen the work reviews the diff and
   the built page before shipping (see the checks below for what it confirms).
9. **Ship.** `git stash; git pull --rebase origin main; git stash pop`, run the
   audit, commit only the files touched, push. Wait for the live URL to return
   200, then report.

## Checks (all must pass before showing Erik)

Run each and report the result:

- `/usr/bin/python3 qa/audit.py` ends with `ALL CHECKS PASSED`.
- `grep -nE "[a-z]-[a-z]|[—–]" content/journal/<slug>.md | grep -v "image:\|href="` prints nothing.
- Description is 110 to 170 characters; title is 60 or fewer.
- `grep -c 'target="_blank"' dist/journal/<slug>/index.html` is at least 1 and the shop URL has no `fbclid`.
- The image file exists at repo root and is under 600 KB.
- SEO/AEO: `dist/journal/<slug>/index.html` has a BlogPosting block with `"datePublished": "<today>"`, a canonical of `https://www.raddolo.com/journal/<slug>/`, an og:image, exactly one h1, and the URL appears in `dist/sitemap.xml` and `dist/feed.xml`. (The audit enforces structured data and datePublished on every page.)
- After deploy: `curl -s -o /dev/null -w "%{http_code}" https://www.raddolo.com/journal/<slug>/` returns 200.
- If a shop card changed: the shop-image function returns 200 with an image content type for its URL.

## Report

Three lines, as Erik's rules require: what was tested (with results), the
risk (including any of Rad's phrasing left as written or any problem in her
image), and the revert (`git revert` the commit by name, then push). Mention
that the daily emailer will draft a Buttondown newsletter for each new post.

## Afterwards

When a post Erik approves turns out well, copy it into `examples/` so the
next run starts from it.
