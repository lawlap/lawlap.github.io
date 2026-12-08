# Port plan: lawrencelaplue.com → GitHub Pages

Written 2026-10-28.

## Where things stand

- **Current host:** WordPress.com (paid plan, because it carries a custom domain).
- **Domain:** `lawrencelaplue.com`, with DNS served by WordPress.com (`ns1-3.wordpress.com`), so it is most likely registered through WordPress.com too.
- **Email on the domain:** the MX records point to **Zoho Mail**. If you have, or ever gave out, an `@lawrencelaplue.com` address, it stops working when the domain lapses. Check this before you drop the domain.
- **Content (6 URLs):**

  | Page | Current URL | Content |
  |---|---|---|
  | Home | `/` | Bio, family photo, contact info |
  | Teaching | `/teaching-2/` | Course list, 2 syllabus PDFs, external links |
  | Research | `/research/` | Papers, many PDFs, DOI links, 2 SharePoint links |
  | CV / About | `/curriculum-vitae/` | CV PDF, bio, photo |
  | Blog | `/blog/` | One post |
  | Rent vs Buy (2017) | `/2017/05/25/rent-vs-buy/` | Text, `rvb5.xlsx` download |

- **Features that go away on a static site:** comments, sidebar search, likes, share buttons, email subscriptions, and the WordPress.com bar. None of them seem essential to an academic site.

## Target

- **Repo:** `github.com/lawlap/lawlap.github.io` (public, which free GitHub Pages requires).
- **New URL:** `https://lawlap.github.io`. You can add a custom domain later at any time.
- **Format:** plain HTML + one CSS file, with no build step. There are six pages and they rarely change, so a generator (Jekyll, Hugo, Quarto) would add more upkeep than it saves. This can be revisited if the blog grows.
- **Layout:**
  ```
  index.html          Home
  teaching/index.html
  research/index.html
  cv/index.html
  blog/index.html
  blog/rent-vs-buy/index.html
  404.html
  files/              PDFs, xlsx, CV (original WordPress file names)
  img/                photos and header image
  css/style.css       matches the old "Big Brother" theme
  teaching-2/, curriculum-vitae/, 2017/05/25/rent-vs-buy/
                      forwarding pages at the old WordPress addresses
  ```

  The header, menu, sidebar and footer are copied into each page. To change the menu or contact box, edit all six pages plus `404.html`.

## Steps

### 1. Back everything up (do this first, while the site is still live)
- [x] WordPress.com dashboard → **Tools → Export → Export all**. This downloads a `.zip` with an XML file of all posts and pages.
- [x] Same screen → **Export media library**. This downloads every PDF and image.
- [x] Saved both to `OneDrive - New Mexico State University\website\`. They are a one-time backup, not working files.
- [x] Blog comments: the export has none, so nothing is lost.

### 2. Build the new site (Claude can do most of this)
- [x] Put the exported media in `files/` and `img/`. Bring over only the files the pages actually link to.
- [x] Recreate the six pages as HTML. Keep the text as it is, and update anything stale (course list, papers, CV PDF).
- [x] Add a `404.html` page.
- [x] Preview locally and check every link.

### 3. Publish
- [x] Push to `main`.
- [x] GitHub repo → **Settings → Pages → Source: Deploy from a branch → `main` / root**.
- [x] Confirm that `https://lawlap.github.io` loads and every PDF link works.

### 4. Repoint the world to the new URL
- [ ] Update the website link in: your CV PDF, NMSU faculty profile, Google Scholar, ORCID, RePEc/IDEAS, SSRN, LinkedIn, and your email signatures.
- [ ] Search your published papers and working papers for `lawrencelaplue.com`. Printed links can't be changed, which is part of the case for keeping the domain (see the decision below).

### 5. Wind down WordPress.com
- [x] Turn off auto-renew for the plan, so it lapses at the end of the current term. Don't cancel early unless you get a refund.
- [x] Live on lawrencelaplue.com via GitHub Pages since 2026-12-03, HTTPS enforced (GitHub renews the certificate itself). Old WordPress site set to Private.
- [ ] Delete the WordPress.com site after a few weeks of using the new one (Settings → General → Delete site). Re-export first if anything changed there after 2026-10-29.
- [x] Decide what happens to the domain (below) **before** its renewal date.

## After the port: suggested updates

The initial port copied the old site as it was. These are the follow-up changes, most important first; ticked items are done (menu reorg, Resources page and link fixes on 2026-12-03).

**Fix what's out of date or broken**
- [x] ALER "Walling Off Crime" has been published. The DOI now resolves to volume 25, issue 2, starting page 485. Replace "Accepted 2024 … (publication details pending)" with the full citation, and confirm the year and page range.
- [x] Research: the "Working and Completed Papers" heading has nothing under it. Fill it in or remove it.
- [x] Research: "Pollution Havens Revisited" and "Measuring Environmental Stringency" have the same one-line description, which looks like a copy-paste slip.
- [x] Research: the "Journal Metrics (restricted access)" SharePoint link can't be opened by visitors. Remove it from the public page.
- [ ] Research: the data and do-file for the EEPS paper are on NMSU SharePoint, and those links break if the account or sharing settings change. Move the replication package to a permanent home with a DOI (openICPSR, Zenodo, or a GitHub repo archived to Zenodo).
- [ ] Teaching: the course list and syllabi date from about 2015. Replace them with current courses and syllabi.
- [x] Teaching: dead or moved links. Charles Holt's UVA pages are gone, and the bfwpub "Favorite Ways to Learn Economics" page doesn't load. Marketplace Live is now Marketplace Simulations (marketplace-simulation.com).
- [ ] CV PDF dates from July 2022. Upload a current one.
- [x] Contact: make the email address a `mailto:` link.

**Reorganize**
- [x] Menu: Home · Research · Teaching · CV, with CV linking straight to the PDF. Move the "About Me" text onto Home, and rename the menu item "Lawrence D. LaPlue, III" to "Home". (2026-12-05: at Lawrence's request, About Me moved back off Home to its own page, /about/, with its own menu tab. /cv/ still forwards to the CV PDF.)
- [x] Research: list newest first and group into Publications / Working Papers / Work in Progress. Put the extra links on one line per paper (`Abstract · PDF · Data`) instead of nested bullets.
- [ ] Research: post the full accepted manuscript where each publisher allows it, rather than abstract-only PDFs. Check each journal's self-archiving policy first.
- [x] Blog: it has one post from 2017. Move "Rent vs Buy" under a small "Resources" page and drop Blog from the menu, unless you plan to write more posts.
- [ ] Home: add links to your Google Scholar, ORCID, RePEc/IDEAS and SSRN profiles. (ORCID and the NMSU profile are linked; send the Scholar, RePEc and SSRN IDs.)
- [ ] Header: change the tagline "Economics" to "Associate Professor of Economics, New Mexico State University". Optionally replace the East Tennessee header photo with a local one.

**New content worth considering**
- [ ] A Students / Advising page for IB majors: how study-abroad course matching works, what to send for a course-equivalency review, and who signs what. That would answer the common questions before they reach your inbox.
- [ ] Current teaching, such as econometrics, with a short note on how you teach it, plus links to any public materials.
- [ ] Updated photos. The headshot is from 2017.

## Class support videos (decided 2026-12-03)

- **Hosting:** NMSU OneDrive (Stream), shared with NMSU sign-in only (or only with enrolled students). Videos never go in this repo: it is public and GitHub caps files at 100 MB.
- **Site:** a Classes → ECON 2120G page lists topics in syllabus order and links to each Stream video.
- **First course:** ECON 2120G (Principles of Microeconomics). Pick the best recording of each topic from the Spring and Fall 2026 Zoom recordings (video, transcript and chat), trim them, and upload them at Zoom's native resolution (Stream plays up to 1080p; Download gives the full file).
- **Status (2026-12-04):** 16 clips are cut and saved in OneDrive (`Teaching\ECON 2120G - Principles of Micro\Class videos\Clips`), each shared by an NMSU-only view link. The page is `classes/econ-2120g/`, and its list is `_data/econ2120_videos.yml` (a video with an empty `url` shows "coming soon"). The menu has a new **Classes** item.

## Research page journal indicators

Each publication has a collapsible "Journal indicators" box (`_includes/journal-metrics.html`) fed by `_data/journal_metrics.yml`: SCImago SJR, category rank and quartile, H-index, Cites/Doc. over 2, 3 and 4 years, and the ABDC rating. The figures are SJR 2025 and ABDC 2025, checked December 2026; update the yml when SCImago publishes a new year. The CV PDF (`files/laplue_cv.pdf`) is exported from `LaPlue CV.lyx` in the NMSU OneDrive folder with LyX 2.4.

## Decision: keep or drop the domain?

**Decided (2026-12-03): keep it.** The domain moved to Cloudflare Registrar and is paid through 2029-09-27. GitHub Pages serves the site directly at lawrencelaplue.com: the `CNAME` file and the repo's Pages setting are in place. Cutover = point Cloudflare DNS at GitHub (4 `A` + 4 `AAAA` records for the root, `www` CNAME → `lawlap.github.io`, all "DNS only"), keeping the Zoho `MX`/`TXT` records. Then turn on Enforce HTTPS and wind down WordPress.com.

| | Drop it | Keep it (~$12–20/yr at a registrar such as Cloudflare or Porkbun) |
|---|---|---|
| Cost | $0 | Domain fee only; hosting stays free |
| Old links in papers/CVs | Break | Keep working |
| Zoho email on the domain | Dies | Keeps working (move the MX records to the new registrar) |
| Risk | Someone else can buy the name and put content under it | None |

If you keep it: transfer the domain out of WordPress.com to a cheap registrar, point it at GitHub Pages (four `A` records plus `www` CNAME → `lawlap.github.io`), copy over the Zoho MX/SPF/DKIM records, and add the domain under repo **Settings → Pages → Custom domain**.

If you drop it: let it expire after step 4 is done, and turn off Zoho on that domain first.

## Folder setup (decided)

- **Working copy:** `C:\dev\lawlap.github.io`, next to your other projects in `C:\dev`.
- **Not in OneDrive.** OneDrive sync and `.git` folders conflict: they cause locked files, duplicate "-PC" copies, and corrupted history. GitHub is the backup for this folder.
- **OneDrive is only for** the one-time WordPress export (step 1) and any large source files you don't want in the repo.
