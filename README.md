# Wang Research Group website

A complete static redesign for GitHub Pages. The five generated HTML pages are ready to upload; no web framework, subscription, npm installation, or server-side runtime is needed. Original mountain photography, portraits, research descriptions, and scholarly records are retained.

## Preview

Open `index.html` directly in a browser, or run this in the website folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000. Stop the server with Ctrl+C.

## Upload to your existing GitHub Pages repository

1. Unzip the download.
2. Copy the **contents** of `nevada-research-group/` into the root of your `yanwang2006.github.io` repository. `index.html` must be at the repository root, not inside another folder.
3. Commit the updated files. Keep any existing custom-domain `CNAME` file or repository-specific configuration that is not in this package.
4. Continue using your existing GitHub Pages configuration for serving the repository root. The package contains prebuilt HTML, so no build action is required.

The existing Home, Research, Team, and Publications URLs are retained. `education.html` is new. December 7, 2026 update: published to the existing GitHub Pages repository.

## Updating content

Edit the relevant file in `content/`, then run:

```sh
python3 build.py
```

Commit both your changed content files and the regenerated HTML pages. Python 3 is needed only when rebuilding, never by visitors or the hosting service. Do not edit generated HTML for permanent updates: the next build replaces it.

| File | What to edit |
| --- | --- |
| `content/team.json` | People, roles, portraits, biographies, and profile links. First entry is the PI. Other entries are grouped by `status`: `current` or `alumni`. Keep each person’s `id` unique and stable. |
| `content/publications.json` | All scholarly records. Categories and year filter options are generated automatically. |
| `content/research.json` | Research topics, project descriptions, and related publications. |
| `content/education.json` | Courses, outreach, capstone projects, and undergraduate research. |
| `assets/site.css` | Shared colors, typography, spacing, and responsive layouts. |
| `build.py` | Shared navigation/footer and page templates; home introduction and research-area summaries. |

JSON tips: use double quotes, separate entries with commas, and do not leave a comma after the final entry. Copy an existing entry to add another. Text fields are escaped by the generator; fields ending in `_html` intentionally accept simple trusted HTML (`p`, `a`, `strong`, `em`, `ul`, `li`). Do not paste scripts or embeds into these fields.

### Add a publication

Copy this object into `content/publications.json`. Give every record a permanent, unique ID. Put new records first in their category. The list follows the order you enter; the year menu sorts itself.

```json
{
  "id": "your-unique-paper-id",
  "category": "Journal Papers",
  "category_id": "journal-papers",
  "year": "2026",
  "title": "Your paper title",
  "featured": true,
  "citation_html": "<p>Authors. Paper title. Journal, volume, pages. <a href=\"https://doi.org/YOUR-DOI\">Read paper ↗</a></p>"
}
```

The first three records marked `"featured": true` appear on the home page, linked using stable IDs. Set old records to `false` when featuring new ones. `title` is required for featured records; it is optional for others. Existing category IDs are in the data file. Use the same category and category_id consistently for all records of one type. If adding a new type, both the browse menu and type filter will update automatically.

### Add a team member

Add their image under `images/team/`, then copy an entry in `content/team.json`:

```json
{
  "id": "researcher-name",
  "status": "current",
  "featured": false,
  "name": "Researcher name",
  "role": "Ph.D. Student",
  "image": "images/team/researcher.jpg",
  "bio": "Biography text.",
  "links": [{"label": "Google Scholar", "url": "https://scholar.google.com/…"}]
}
```

Use `"links": []` if no profile is available. Team entries display in file order within their group. To move someone to Alumni, set `"status": "alumni"`, record their degree and graduation month in `role`, and update their biography to past tense. The first three current members marked `"featured": true` appear in the home-page portrait strip. Optional `image_position` sets the CSS photo framing, for example `"right center"`. Separate biography paragraphs with `\n\n`.

### Add research or education items

For research, copy a topic object, choose a unique `id`, and edit `title`, `category`, and `body_html`. A heading beginning `<h4>` starts the optional expandable related-publications section. Funding periods are preserved historical information; update descriptions when projects change.

For education, copy an item and edit `title`, `image`, and `description`. Set `category` to the label above the item title. Optional `courses` is a list of course numbers that appear as badges. Items without course badges show a contact link.

## Design and accessibility

- Navy (`#003366`), cool silver (`#b5bcc4`), white, and dark navy; inspired by Nevada's blue-and-silver identity. This is a lab design, not a claim of official brand certification.
- Original Nevada mountain image in the home banner; no remote font or image dependency.
- Shared responsive navigation with keyboard focus indicators, an accessible mobile menu, skip link, and reduced-motion support.
- Core content renders without JavaScript. Search, year/type filtering, and mobile-menu expansion use a small local script. Without JavaScript the mobile navigation remains visible.
- Publication filters include a clear action, result count, and no-results state.

## Content migration notes

- Corrected one source year badge from 2053 to 2012 using its citation (the article number 205311 had been mistaken for a year), and removed a trailing comma from the nanoHUB tool link.
- Migrated 7 people, 156 scholarly records across all original categories, 6 research topics, and 4 education items. Dates and roles reflect the supplied archive; they have not been independently updated.
- Removed dead placeholder `#0` links, the retired WolfWeb site notice, obsolete tracking scripts, and the unrelated “Graphic Design / 19 June, 2014” template text.
- Several student Google Scholar links pointed to Dr. Wang's profile. Those misleading links are omitted; add each person's correct URL when available.
- The supplied files spell Milad's surname differently in his card and biography. The original content is preserved for your review.
- Missing WolfWeb images and retired PDF URLs were not included in the archive. Their research text and publication titles are retained; the defunct PDF links are shown as plain text. Publisher links are preserved, with stray trailing periods removed from URLs.
- The home-page recent publications now come from the same publication data as the full record. No duplicated highlight list to maintain.
- No separate News or Positions content was supplied. The site links visitors to the PI for collaboration and group inquiries without inventing openings or news.
- Original template license retained in `License.txt`. Existing uploaded photos are reused; no new third-party imagery was added.

Brand context: https://www.unr.edu/nevada-today/blogs/2021/university-website-debuts-true-nevada-blue

## Validation performed

- Generated all five pages successfully with Python 3.
- Checked 103 local file/anchor references: no missing targets or duplicate IDs.
- Checked JavaScript syntax.
- Inspected desktop and 390px mobile layouts in the browser; no horizontal overflow found on checked pages.
- Verified mobile menu opening and Escape dismissal; publication keyword search, type filtering, year filtering, no-results messaging, and reset. The 2026 filter returns eight records; clearing filters restores 156.
- External publisher/profile URLs were preserved, not exhaustively checked for availability. Original roster status and scholarly metadata remain subject to your review.


## October 16, 2026 update

- Added Nolan Hagen (master’s student) and Sarah Alvarado (undergraduate researcher), with the supplied photos and biographies. Minor grammar/spelling edits only.
- Moved Theodore Maranets (Ph.D., May 2026) and Haoran Cui (Ph.D., August 2026) into a dedicated Alumni section and updated their biographies accordingly.
- Home-page portraits now show the PI, Nolan, and Sarah; current/alumni status and home-page selection are controlled through team data.
- Compared all 94 entries exposed on the Google Scholar profile (the page shows “Articles 1–94” with “Show more” disabled). Every entry maps to a website record in `SCHOLAR-AUDIT.csv`.
- Added 20 missing records and removed the duplicate abbreviated citation of the 2022 Quasihexagonal Platinum Nanodendrites paper. Total: 175 scholarly records, including the original talks and posters.
- Added categories for preprints, books/book chapters, dissertations, related coverage, and other scholarly records. “TMS2026 Best Poster Awards” is identified as related coverage authored by Jillian Schultz. “Synthetic superstructures…” is included under Other Scholarly Records because Scholar does not specify its venue/type.
- Existing records retain their original publication-year convention where online-publication and issue years differ; the audit records Scholar’s year separately. Source links lead to the exact Scholar entries.
- Corrected “chemiresitive” to “chemiresistive” in the hydrogen-sensor review title and updated the provisional Nanoscale chemical-etching title/volume/pages from Scholar.
- Validation: 94/94 Scholar mappings, unique record IDs, alumni/current roster separation, supplied image files, successful generation of five HTML pages, and 110 local file/anchor references. Browser visual verification of this update was blocked by the browser security policy; the earlier redesign’s browser checks do not verify these new changes.

### Graduate alumni table

In `content/team.json`, use `status: "alumni"` with `degree`, `graduation_year`, `thesis_title`, and an optional `thesis_url`. Alumni do not require a portrait or biography. Preserve stable person IDs. The table follows the order of alumni in the data file.

### Home portraits and research references

The home page always shows the PI (the first team entry), plus two randomly selected distinct current students with portraits on each page load. Alumni are excluded. With JavaScript disabled, the first two current students are shown.

Each research topic in `content/research.json` has `publication_ids` pointing to stable IDs in `content/publications.json`. Add an ID to each relevant topic when adding a paper. Titles and years are read from the publication record during `python3 build.py`; `publication_highlights` optionally maps a publication ID to existing highlight HTML. Topic links open the exact record on the Publications page. The topical lists indicate relevance, not an assertion of grant funding.
