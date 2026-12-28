# Contributing

Thanks for helping other cadets find good resources. Please read [INTEGRITY.md](INTEGRITY.md) first — it's the most important file here.

## Ways to help

- **Add a resource.** A free website, video, course, or practice tool that helped you learn something the AFOQT measures.
- **Fix or replace a broken link.**
- **Watch a listed video** and confirm it's accurate and appropriate (or report it).
- **Report a problem** with the *Report content* issue template.

## How to add a link

1. Open the right document:
   - a specific subtest → its page in [`subtests/`](subtests/)
   - a book, practice test, or course that covers every subtest → [`general/whole-test-resources.md`](general/whole-test-resources.md)
   - general tips or tips videos → [`general/study-advice.md`](general/study-advice.md)
   - TBAS or PCSM resources → [`general/tbas-and-pcsm.md`](general/tbas-and-pcsm.md)
   - an update to an AFROTC rule or deadline → [`general/afrotc-requirements.md`](general/afrotc-requirements.md). **Link the official page and give the date you checked it.** Label detachment-specific rules as local.

   New to GitHub? See [How to use GitHub](docs/HOWTO.md).

   Each subtest page lists resources under the same headings, in this order:

   **📄 Official → 📚 Books → 🌐 Websites → 🎥 Videos → 🛠️ Practice**

   Put your link under the matching heading. If the heading doesn't exist yet on that page, add it in the right place in that order.

2. Add one line in this format:

   ```
   - [Title](https://link) — Source · One-line note on why it's useful.
   ```

   For books, give the title in italics, the author, and a link only to a free copy or the publisher's page (never a retailer or affiliate link):

   ```
   - ***Book Title*** — Author · One-line note.
   ```

   Add 🏷️ at the start of the line if the resource is commercial or comes from a company that sells prep products.

3. If you add a new page, link it from the index in [README.md](README.md). Keep each section short. **Quality over quantity** — if your link is better than one already there, suggest replacing it.
4. Open a pull request and complete the checklist.

## What gets accepted

- ✅ Official sources, free educational sites, government handbooks, open textbooks
- ✅ Videos that **teach a concept** (how an attitude indicator works, how to set up a rate problem)
- ✅ Free practice from prep companies, tagged 🏷️
- ✅ Books that build general knowledge (vocabulary, math, science, aviation, leadership), free or commercial
- ✅ General study advice that doesn't describe test content
- ❌ Anything claiming "real," "actual," "leaked," or "recalled" questions
- ❌ OATTS installers, lessons, questions, or screenshots copied into this repo. Link to <https://af-oatts.github.io/> instead
- ❌ Air Force or Space Force logos, emblems, or insignia
- ❌ Links to paid content without a 🏷️ tag, or affiliate/referral links
- ❌ Pirated copies of books or courses
- ❌ Personal information about anyone

## Who should contribute

Anyone can suggest a public resource. If you've **already taken the AFOQT**, stick to links to public resources and general, non-content advice. See [INTEGRITY.md](INTEGRITY.md#cadets-who-have-already-tested).

## Review

A maintainer checks every pull request for integrity, link quality, and tone before merging. An automatic link check runs on every pull request and once a week (see the **Actions** tab). Maintainers should ask detachment cadre to look over the repository periodically.

Please also follow the [Code of Conduct](CODE_OF_CONDUCT.md).
