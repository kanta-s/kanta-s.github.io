# Kanta Sato — GitHub Pages site

A simple bilingual personal profile for GitHub Pages. The site contains `Home`, `Resume`, and `Blog`; it intentionally omits Publications and Visualizations.

## Blog

Blog posts are Markdown files in `_posts`. See [`BLOG_GUIDE.md`](BLOG_GUIDE.md) for secure publishing and editing from a smartphone.

## Complete the personal links

Edit `_config.yml` and add the full `twitter` URL. Until then, the profile is shown as `URL準備中` without a dead link.

The profile photo used on the home page is `assets/img/profile.jpeg`.

## Conference presentations

Edit `_data/presentations.yml` to add or update a presentation. Both pages are generated from this file:

- `/resume/` shows the first 3 entries after sorting the year groups from newest to oldest.
- `/presentations/` shows every entry, grouped by year. The total count and year links update automatically.

Place each new presentation above the other entries from the same year. The order within a year follows the data file because the existing records specify years rather than exact dates. A new year is sorted automatically, regardless of its position in the file.

Each entry has a four-digit `year` and a `conference`. Add `title` when the presentation title is available. An optional `detail` line can give the presentation format, acceptance status, date, and location. Keep text in quotes when it contains punctuation such as a colon.

Commit the data change to `main` to rebuild GitHub Pages. No separate edits to either page or the displayed counts are needed.

## Publishing

The repository name is `kanta-s.github.io`, so GitHub Pages publishes it at <https://kanta-s.github.io/> from the `main` branch.

## Optional local preview

```bash
bundle install
bundle exec jekyll serve
```

The site is intentionally product-neutral: it does not include medicine names, treatment claims, company branding, medical advice, or promotional calls to action.
