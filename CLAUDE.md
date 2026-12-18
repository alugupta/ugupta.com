# ugupta.com

Personal academic website of Udit Gupta (Assistant Professor, ECE, Cornell Tech; leads the S4AI group). Served at https://ugupta.com (see `CNAME`).

## Stack
- Hand-written static HTML. No build step, no templating, no package manager, no tests.
- Bootstrap 5.0.2 and Font Awesome 6.2 come from CDNs (with SRI hashes). Custom styles are in `assets/style.css`.
- Preview locally with `python3 -m http.server` from the repo root, or by opening the files directly.

## Files
| File | Contents |
|---|---|
| `index.html` | Bio, research statement, honors/awards, research interests, **News** |
| `publications.html` | Papers (reverse chronological), then Patents, Policy Papers and Reports, Theses and Books |
| `students.html` | Prospective-student info + FAQ, then Team: Post-docs, PhD students (photo cards), Master's students, PhD Alumni, MS/MEng/Undergrad Alumni |
| `teaching.html` | Courses (ECE 5755, ECE 6960), then Tutorials and Workshops |
| `files/` | Paper PDFs, slides, posters, `uditgupta_CV.pdf` |
| `assets/images/` | Headshot (`uditgupta.jpeg`), Cornell logo; student photos are in `assets/images/students/` |

Stale or unused, so don't edit them unless asked: `_site/` (an old copy of the site), `publications.html.tg` (an old publications page), `overview.html` (an orphaned fragment), and `sync_ugupta.com` (an old scp deploy script that points at `~/git/website`).

## Editing conventions

**The navbar is copied into each page.** A nav change has to be made in `index.html`, `publications.html`, `students.html` and `teaching.html`. The current page's link gets the `active` class.

**Section headers:** `<h1 class="cornell">` gives a red underline and `<h2 class="cornellgrey">` gives a grey one. Add `inline-block` when the underline should fit the text width.

### News (`index.html`)
Newest first. Add new items at the top of the first `<ul class="news">`:
```html
<li><div>Mon. YYYY</div> 📄 Text … Congratulations to First Last and all co-authors!</li>
```
- Month format: `Jan.`, `Feb.`, `Mar.`, `Apr.`, `May`, `Jun.`, `Jul.`, `Aug.`, `Sep.`, `Oct.`, `Nov.`, `Dec.`
- Emoji convention: 📄 paper/publication, 👋 new lab member, 🎉 student honor, 🚀 open-source/adoption impact. Grants, talks and service usually have no emoji.
- Grants state the amount in parentheses, e.g. `($100K)`. Titles go in `<i>…</i>` or ``…''.
- Keep roughly the most recent 20 items visible. When the list gets long, move the oldest visible items into the `<ul class="news">` inside `<details class="news-earlier">`. Old items there are kept as HTML comments rather than deleted.
- Major awards should also be added to the **Honors/Awards** paragraph. The **research interests** list and research statement change only when explicitly asked.

### Publications (`publications.html`)
Reverse chronological, grouped by year. The **first entry of a year** starts with `<hr/>` and shows the year twice: a `mobile-only` copy under the badge and a `desktop-only` copy in the right column.
```html
            <hr/>
            <li class="row">

            <div class="col-md-1 col-sm-2 col-xs-4 publication-item">
      <h5 style="display:inline-block;"><span class="badge badge-primary" style="background-color:#073949; font-size:14px;">ISCA</span></h5>
                <h2 class="text-secondary mobile-only">2027</h2>
            </div>
            <div class="col-md-9 col-sm-8 col-xs-12">
                <p style="text-decoration: underline;margin-bottom: 0px;"> Paper Title </p>
                <p> First Author, Second Author, <b>Udit Gupta</b> <br/>
               Full Venue Name (ACRONYM) YEAR <br/>
                <a href="https://ugupta.com/files/Name_VENUEYEAR.pdf"><i class="fa-solid fa-file-pdf"></i>[PDF]</a>
                </p>
            </div>
            <div class="col-md-2 col-sm-2 col-xs-4 publication-item">
                <h2 class="text-secondary desktop-only">2027</h2>
            </div>

          </li class="row">
```
Later entries in the same year leave out the `<hr/>`, both year `<h2>`s, and the right-hand `col-md-2` div.

- Bold the owner's name in author lists: `<b>Udit Gupta</b>`.
- Put PDFs in `files/` and name them `Name_VENUEYEAR.pdf` (e.g. `OASIS_SP2027.pdf`).
- **Each venue has a fixed badge color.** Reuse the existing color (`grep 'font-size:14px;">VENUE' publications.html`). For a new venue, pick a color not already in use. Current colors: ISCA `#073949`, HPCA `#1F6FB2`, MICRO `#2C3E50`, ASPLOS `#9FAD9F`, MLSys `#A2998B`, ICML `#808080`, ICLR `#000000`, ICCAD `#8B5A2B`, DAC `#DC3545`, DATE `#4B7B2B`, FPGA `#00695C`, MobiSys `#17A2B8`, S&P `#283593`, arXiv `#D47500`, Nature `#1E8449`, Policy `#6A1B9A`, IISWC `#673147`, PACT `#5D6D7E`, IEEE Micro `#6F42C1`, CACM `#E83E8C`.
- Patents, policy reports and theses go in their own sections at the bottom, using a simpler `<li class="row"><div class="col-md-9 col-xs-12">…` format. A policy report can also appear in the main list with the `Policy` badge.

### Students (`students.html`)
Post-docs and PhD students are photo cards inside a `<div class="row">`:
```html
                <div class="card col-md-4 col-xs-1 border-0"  >
                    <img src="assets/images/students/name.jpg" class="rounded-circle card-img-top" alt="...">
                    <div class="card-body">
                        <p class="card-text text-center"> <b><a href="https://personal-site/">First Last</a></b><br/> </p>
                    </div>
                </div>
```
The CSS crops photos to uniform circles, so square-ish headshots work best. Add co-advising as `<i><br/> co-advised with Name</i>`. Master's students are listed as `<li> <b>Name</b> ( expected to graduate May YYYY) </li>`. When someone graduates, move them to the matching Alumni section with `(now at Company)`, and add a news item if appropriate.

### Teaching (`teaching.html`)
To record a new term, add it to the course's `<p><b>Offered:</b> …</p>` line and update the course website link, which follows the pattern `s4ai-cornelltech.github.io/ece5755-fallYYYY/`.

## Workflow
- Commit messages are short and imperative, e.g. "Update news and publications." Commit or push only when asked.
- Deployment is not handled in this repo. Don't run `sync_ugupta.com`.
- Keep edits to just what was asked. Copy the indentation and markup of the surrounding entries instead of reformatting or "modernizing" the HTML, even where it is quirky (e.g. `</li class="row">`).

## Known issues (fix only if asked)
- Every page has `<title>Document</title>`.
- The nav and bio link `files/uditgupta_cv.pdf`, but the file is `files/uditgupta_CV.pdf`, which breaks on a case-sensitive server.
- Badge label typos: `ISPLED` should be ISLPED, and `SIGM` is cut short.
- Typos in the news ("Congratulatios", "Sustianable", "Unviersity"). `assets/style.css` has a `.desktop-only` selector with no rule body.
