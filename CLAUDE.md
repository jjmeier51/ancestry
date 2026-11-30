# Meier Family Tree — project memory

This repository is the persistent memory for the family-history project. Read
this file first in every session. Everything learned through research must be
written into the files described below **and** reflected on the website, never
only in chat.

## What this is

A static, dependency-free family-tree website (HTML/CSS/JS, hash-routed SPA)
deployed on Vercel at **meiertree.com**. The homepage is the interactive tree.
The owner is J.J. Meier (jjmeier51@gmail.com); their person id is in
`data/site.json` → `owner` / `rootPerson`.

## Where data lives (source of truth)

| File | Purpose | Who edits |
| --- | --- | --- |
| `data/source/*.ged` | The owner's GEDCOM export(s) from Ancestry | owner uploads; never edit |
| `data/tree.json` | Core tree: people, families, vital events, residences, notes. **Generated** from the GEDCOM by `scripts/import_gedcom.py`. | script only |
| `data/research/<personId>.json` | Everything learned by research for one person (see schema below). Survives GEDCOM re-imports. | Claude + owner |
| `data/stories.json` | Long-form family stories | Claude + owner |
| `data/site.json` | Title, root/owner person, confidence-level definitions | owner |
| `media/<personId>/` | Photos, documents, records attached to that person | `scripts/attach_media.py` |
| `research/LOG.md` | Chronological research log (what was searched, found, ruled out, next steps) | Claude, every session |
| `research/people/<personId>.md` | Optional long-form research notes per person (evidence, reasoning, open questions) | Claude |
| `data/additions.json` | People and families the research added beyond the GEDCOM, plus parent corrections (`setParents`) for GEDCOM people. **Generated** by `scripts/import_handoff.py`; later research additions can be appended by hand (ids `H####`, families `HF####`). | script + Claude |
| `data/additions-manual.json` | Hand-maintained additions in the same shape as `additions.json` (people `M####`, `setParents`, families `MF####`). Applied by `build.py` after the generated file. Use this for people added after the handoff (e.g. the owner's brothers). | Claude + owner |
| `data/story-exclusions.json` | Story ids hidden from the site because they are research notes or corrections, not family stories (their text stays in `data/stories.json` and `research/story-notes.md`). | Claude |
| `data/places.json` | Geocoded coordinates for every place string in the data (Nominatim). **Generated** by `scripts/geocode_places.py`; run it after adding people or places (polite: 1 request/s, cached, failures cached as null). | script only |
| `data/handoff_ids.json` | Stable id map for people created from the handoff. Never edit. | script only |
| `research/imported/round6/` | The 8 Oct 2026 run on the Cognetti line (24 people, 10 new relatives → `M0097`–`M0106`, 4 stories). Imported with `ROUND=round6 python3 scripts/import_round4.py` (idempotent; `PRESET_IDS` maps its Notarianni parents to the round-5 `M0088`/`M0089`). Leads: `research/leads-round6.md`. | owner uploads; script reads |
| `research/imported/round5/` | The 8 Oct 2026 overnight run on living members (52 people, 18 new relatives). Imported with `ROUND=round5 python3 scripts/import_round4.py` (later rounds put bio additions into `researchNotes`, never into the About). | owner uploads; script reads |
| `research/imported/round4/` | The 8 Oct 2026 overnight research run (SUMMARY.md, appendix.md, one result file per person, new_people.json, stories.json, leads.json, media manifest). Read-only source; merged by `scripts/import_round4.py` (idempotent; new-person id map in `_work/new_ids.json`). Leads to buy or order: `research/leads-round4.md`. | owner uploads; script reads |
| `research/imported/` | The owner's uploaded research reports and the 1.3 MB project handoff (Oct 2026). Read-only sources. | owner uploads |
| `research/lines.md`, `sources.md`, `open-questions.md`, `owner-preferences.md` | Reference copies of the handoff's lineage narrative, sources consulted, open questions and the owner's stated preferences. Start research here. | script; Claude appends |
| `data/family.js` | **Generated** bundle the site loads. Never hand-edit. | `scripts/build.py` |
| `images/og/*.png`, `p/<id>.html`, `s/<id>.html` | **Generated** link-preview cards (1200×630) and per-person/per-story preview pages with Open Graph tags; `build.py` calls `scripts/build_share.py` (only changed cards are redrawn; `--force` redraws all). Share links are `https://meiertree.com/p/<id>`; the profile Share button uses them. | script only |

## Owner preferences (from the handoff, keep following them)

1. Uploaded reports and later research override the Ancestry tree where they conflict.
2. Look for standout people: war heroes, celebrities, athletes, politicians; include distant cousins, not only direct ancestors.
3. Highlight ties to **Long Island**, **Northeastern Pennsylvania** and **Virginia**.
4. Fill gaps, add colour (interesting facts), convert probable links to confirmed with records, push the Meier line back, pin every line to specific towns and people.
5. Label every finding with confidence and a source. Living people outside the owner's immediate family are not researched beyond names already in the tree. On 8 Oct 2026 the owner asked for research on his immediate living family (his household, his father's siblings, his mother's brothers): use public records and obituaries only, never people-search sites, and never record addresses or phone numbers.
6. Short questions get short answers.
7. The owner's Google Drive folder of Ancestry screenshots is public: https://drive.google.com/drive/folders/1nLAbzaMlKOSgimj590vLgkfDQMesBRVJ (already downloaded and attached as media).

## Key facts (Oct 2026 state)

- Owner: John Joseph "Johnny" Meier, b. 16 Jun 1992 Alexandria City Hospital, lives in Ashburn VA, id `I282604492552`. Parents Thomas F. Meier (b. 1959) and Sharon M. Petriello (b. 1960). Brothers Thomas Francis "Tommy" Meier Jr. (`M0001`, b. 30 Jul 1990) and Matthew "Matt" Meier (`M0002`, b. 22 Jan 1998), both in Ashburn VA. The owner supplied these details on 8 Oct 2026 and approved showing them. Owner is engaged to Shannon McCarthy (`M0019`); Tommy Jr. is married to Laura (`M0020`), son Luca (`M0021`). Thomas Sr. and Sharon married 8 Oct 1988 in Scranton (John; the GEDCOM's 1989 is wrong). Thomas Sr. (East Stroudsburg QB 1978–80; head football coach George Mason HS then Herndon HS 1990–2006; Langley HS assistant principal, retired 2014) met Sharon at East Stroudsburg. His siblings (`M0012`–`M0018`, birth months/years and towns from a background report John pulled and shared on 8 Oct 2026; Claude never queries such sites and never records addresses/phones): Kathryn A. "Kathy" (b. May 1955, m. Richard "Rick" McGinley `M0027`; near Doylestown; children Ryan, Daniel, Kate `M0107`–`M0109`), Danny (b. 1953/54, the coach and principal; wife Annie, four children `M0022`–`M0026`), Jamie (ESU All-PSAC receiver 1979, West Potomac offensive coordinator 1989, principal of Waynewood Elementary, Alexandria, 2006–17, retired after 31 years in FCPS; Chantilly VA, wife Marie `M0028`, daughters Sarah and Samantha), Susan M. "Susie" (c.1961/62, now Baldassarre `M0113`/`MF0038`; Ottsville), Ann K. "Nancy" (c.1963/64; m. Tony Russo `M0031`; Doylestown; children Anthony Jr. `M0032`, b. 6 Dec 1997, Archbishop Wood/Temple/Michigan State QB whose Temple bio names his parents and "uncle Dan Meier", Chelsea, Gianna, Emily `M0033`–`M0035`), John Francis "Jack" (c.1966/67; Jamison), Theresa A. "Terri" (b. Jul 1969; m. Gregory L. Borgman `M0036`, divorced; Yardley/Morrisville; children Kaysie, Rylie, Bobby `M0110`–`M0112`), all raised in Levittown; exact birth days are not in public records. Kathryn McGuire Meier died of breast cancer, Sept 1970. Laura (`M0020`) kept her surname De Santis. James C. Meier never remarried. Maternal grandfather John T. Petriello Sr. died 1 Mar 2025; grandmother Mary Cognetti Petriello living; uncles John Jr. (d. 2024) and Paul.
- McAvoy line (Oct 2026): Elizabeth McAvoy McGuire (1897–1984), John's great-grandmother, was one of twelve children of William R. McAvoy (c.1857–1899, b. New York) and Catherine Murphy (1860–1931) of Plymouth, nine of whom lived (1900 and 1910 censuses: 12 born / 9 living): Mary, Agnes, Katherine, William Jr., Josephine, Gertrude, Anna, Elizabeth, Claire (`M0114`–`M0120`, `H0064`). Catherine kept a restaurant on Main St in 1900 and married the miner John H. Jones c.1903 (214 Vine St). FamilySearch published-tree image endpoint (`ancestors.familysearch.org/service/tree/tree-data/published/sources/<PID>/images/i/<n>/image.jpg`) serves attached record images without login; `r.jina.ai` renders some FS index-record pages.
- `additions-manual.json` may also carry `merges` (`{"from","into","reason"}`: the duplicate disappears, its family links and name move to the survivor, shown as "Merged duplicate records"); research files may carry `conflicts` (`{field, site, found, assessment}`, shown as "Conflicting evidence"). A family in `additions-manual.json` may carry `"status": "engaged"`, `"partner"` or `"divorced"`; the site labels the couple accordingly (fiancé(e), partner, former husband/wife).
- Meier line (confirmed to Munzingen, Baden): James C. (1928–2008) → William F. (c.1904–1963) → Henry J. (1866–1940) → Friedrich Mayer (1835–1913) → Heinrich Mayer (c.1796) → Michael Mayer, carpenter. Spelling went Mayer → Meyer/Myer → Meier (first on the 1892 marriage docket).
- Only proven Revolutionary patriot: Ensign Thomas Lamoreaux (SAR P-232580). Bull Smith of Smithtown is a 10th-great-grandfather (`I282608065309`), rated probable since Nov 2026: every Long Island line depends on Keturah Tuttle being the daughter of John Tuthill and Temperance Smith (no record says so outright, ~80%; Alva Tuttle's 1968 book, read 12 Nov 2026, takes it from the family contributor Lotta (Tuthill) Vail, so the next proof must come from Orange County deeds or an estate administration; 15 Nov 2026: the 1752 Smithtown marriage of John Tuthill and Temperance Smith is now proved from Rev. Daggett's register (NYGBR 44:283), Job→James and Bull→Job are confirmed from Pelletreau's printed deeds, will and divisions, and F. K. Smith 1967 adds Austin Smith m. Mehitable Tuthill `M0156`; Keturah's step ~80%, overall 70–75%; link table in `research/lines.md`).
- Notable relatives (Nov 2026 report, summary in `research/lines.md`): Maria P. Cognetti (AAML president) and Judge Ralph A. Cognetti (`M0128`/`M0129`, children of Joseph F.), Sal Cognetti Jr. (`M0130`), Rep.-elect Paige Cognetti (in-law, won PA-8 3 Nov 2026), architect Samuel G. White and painter Christian White (8C2R via Job Smith 2d's daughter Anna and Stanford White; Pelletreau 1898), Gov. John S. Fine (1893–1978, 5C2R via Philip Croup, `M0145`). Celebrity cousins checked in depth on 12 Nov 2026 (each ~44–60% overall, capped by John's side): Rand Paul 12C1R via William King of Salem (`M0148`), Matt Damon 12C and James Taylor 11C1R via William Hammond, Jane Fonda 11C2R and Kate Upton 13C via Thomas Hammond & Rose Trippe; their paths sit in the `notable` text of those ancestors, not as people. Sarah Hammond's 1640 engagement is in the Winthrop Papers (story `S204`). Hauppauge (report of 30 Nov 2026, story `S205`): first residents the Wheelers (in-law only, via Joshua Horton `M0160` m. Mary Wheeler `M0161`), landowners the Hauppauge Smiths (cousins, not ancestors); Joseph Blydenburgh (1732–1833) is not a blood relative. Confidence badges rate the link to John: anyone whose path runs through Keturah's parents is at most probable (17 former 'confirmed' badges capped 30 Nov 2026).
- Blood cousins include President Benjamin Harrison (6C5R), First Ladies Anna Symmes Harrison and Julia Gardiner Tyler, Titanic victim James Clinch Smith, NYC Mayor Cornelius Van Wyck Lawrence. See `research/lines.md`.
- Disproven or unproven lines stay in the tree with `unverified` badges and a note: the Sayre/Josiah Topping parents, the Youngs/Horne ancestry of Mary Wells, Bull Smith's "Sir Samuel" parents, the Brewster line, "Captain" Johann C. Doll.
- Open questions and the records that would settle them: `research/open-questions.md`; round-4 (8 Oct 2026) findings and the ten records worth ordering: `research/imported/round4/SUMMARY.md`. Round 4 settled: Henry J. Meier d. 20 Dec 1950 (not 1940); Theresa Meier b. 1868; Helen Ferlaino = Maria Filomena, b. 8 Oct 1894; James McGuire's Danville birthplace; Deliverance King as John Tuthill's first wife. Still for John to decide: splitting the merged Grub wives (H0078), Katie→Grace Petrillo, Carmine Fiorillo's mother, Frederick Meier's birth day; from round 5: deleting the unlinked Cassie Hayes (`I282625149693`), whether John and Shannon married in Sep 2025 (site says engaged), Nancy Holland's death date; from round 6: adding Ralph A. Cognetti's daughter Helen (b. c.1941, possibly living), Frank Cognetti's arrival year (1905 manifest candidate vs 1907/08), Anthony R. Cognetti's colleges.
- Cognetti line (Oct 2026): Frank Cognetti (c.1891–after 1950, Dasà → Scranton) m. Helen Ferlaino (1894–1965); eight children, all lived to adulthood: Ralph A. (1913–2009, m. Marguerite Forgione), Sal (1915–1990, m. Elizabeth Notarianni), Joseph F. (1919–2009, m. Domenica), Anthony R. (1924–2008), John, Angeline (1922–2009, m. Nicholas Butchko), Leo S. (1929–2019, m. Jean Rossi), Mary (b. 1933, John's grandmother, m. John T. Petriello). The Dasà Cognettas emigrated to Stamford CT; Frank's own arrival is unproven (candidate: Francesco Cognetta, 17, June 1905). The Nicastro Cognetto family (H0381, H0513) is unrelated. Importer notes are labelled by round (`LABEL`/`RTAG` in `scripts/import_round4.py`).

## Standard workflow for a research session

1. `git pull`, read `research/LOG.md` (latest entries) and this file.
2. Do the research the owner asks for.
3. Record findings:
   - facts, confidence, residences, military, fun facts, sources, research log →
     `data/research/<id>.json`
   - files found (census images, records, photos, newspaper clippings) →
     `python3 scripts/attach_media.py <id> <file> --title ... --date ... --type record --source ...`
   - links to online records → `attach_media.py <id> --url ... --type link`
   - narrative → `data/stories.json` or `research/people/<id>.md`
   - a dated entry in `research/LOG.md`
4. `python3 scripts/geocode_places.py` if any new place names were added, then `python3 scripts/build.py` (validates and regenerates `data/family.js`).
   - New person found by research: add to `data/additions.json` → `people` (next free `H####` id) and a family in `families` (or a `setParents` entry for a GEDCOM person whose parents were wrong, with `reason`), then write `data/research/<id>.json`.
   - **Do not re-run `scripts/import_handoff.py`** unless the handoff file itself changes: it regenerates the research files of every handoff person (it keeps `media`, `photo` and researchLog entries dated after 2026-10-08, but overwrites other fields).
5. Commit with a descriptive message and push. Vercel deploys automatically.

If the owner provides a new GEDCOM: copy it to `data/source/`, run
`python3 scripts/import_gedcom.py data/source/<file>.ged`, then `build.py`.
Person ids come from the GEDCOM (`I123`); keep them stable so research files
keep matching. If Ancestry renumbers ids on export, map old→new ids before
replacing `tree.json` and rename the research files accordingly.

## Research file schema (`data/research/<id>.json`)

```json
{
  "id": "I12",
  "link": { "confidence": "confirmed|probable|possible|unverified", "note": "why" },
  "tags": ["military", "immigrant", "artist", "athlete", "notable", "clergy", "politician", "author", "pioneer"],
  "summary": "One-sentence summary shown at the top of the profile.",
  "bio": "Longer narrative, plain prose only: no record ids, citations, census locators or research-process remarks (those go in researchNotes, facts, events and sources). Blank lines separate paragraphs.",
  "researchNotes": "Evidence detail in note form (record ids, census sheets, conflicting readings); shown collapsed under Research status.",
  "photo": "media/I12/portrait.jpg",
  "funFacts": ["..."],
  "residences": [{ "date": "1900–1910", "place": "Rochester, New York", "note": "optional" }],
  "military": [{ "branch": "US Army", "service": "1917–1919", "rank": "", "unit": "", "theatre": "", "note": "" }],
  "notable": "Why this person is noteworthy (famous, awards, public roles).",
  "events": [{ "title": "Naturalized", "date": "1905", "place": "", "description": "" }],
  "facts": [{ "label": "Religion", "value": "Lutheran" }],
  "media": [{ "file": "media/I12/1900-census.jpg", "type": "record", "title": "1900 US Census", "date": "1900", "source": "FamilySearch", "note": "", "people": ["I13"] }],
  "sources": ["Citation or URL", "..."],
  "researchLog": [{ "date": "2026-10-07", "note": "Found 1900 census; confirms parents." }]
}
```
Any key here overlays the same key on the person from `tree.json`.

## Confidence scale (link to the owner)

- **confirmed** — documented by primary records (birth/marriage/death, census
  chain, DNA match) all the way to the owner.
- **probable** — strong secondary evidence; one more record would confirm.
- **possible** — a reasonable guess from indirect evidence; flag clearly.
- **unverified** — nothing beyond the imported tree yet (default).

Change confidence only with a sources entry and a researchLog note explaining
why.

## What counts as a story

The Stories page is for family history: events, anecdotes, traditions, places
and people. Never publish research process as a story ("the tree was wrong
about X", "record Y confirms Z", ruled-out leads). That belongs in
`research/LOG.md`, the person's `researchLog`, or `research/story-notes.md`.
If the owner reports a correction, log it; do not write it up as a story.

A research file with `"manual": true` is hand-maintained (the owner's own
details, for example) and is never overwritten by `import_handoff.py`.

## Conventions

- Dates: ISO `YYYY-MM-DD` when exact, else `YYYY`, `ABT 1890`, `BEF 1900`,
  `BET 1890 AND 1892` (GEDCOM style is accepted).
- Places: most specific first, comma separated (`Rochester, Monroe, New York, USA`).
- Media files: lowercase, hyphenated, descriptive (`1900-census-rochester.jpg`),
  under 2 MB where possible. Portraits: add `--portrait` so they show as the avatar.
- Living people (no death record, born within 105 years) show only a birth
  year on the public site; `scripts/build.py` reduces the date automatically
  (`privacy.livingBirthDates` in `data/site.json`). Full dates may be kept in
  `data/tree.json` and `data/research/` for the owner's records.
- Keep `data/tree.json` untouched by hand; it is regenerated from the GEDCOM.

## Code map

- `index.html` — shell; `css/app.css` — navy theme (tokens at top)
- `js/data.js` — data access, dates, relationship calculator
- `js/app.js` — router (`#/`, `#/tree/<id>`, `#/person/<id>`, `#/people`,
  `#/timeline[/<id>]`, `#/stories[/<id>]`, `#/media`), sheet, search, lightbox
- `js/views/tree.js` — hourglass/ancestor/descendant layout, pan, pinch, inertia. Pedigree rule (Oct 2026): a couple always sits side by side under their child; only the generations above slide outward, and only as far as their own fans need (`layoutAncestors`), so the chart is narrow near the root and fans out at the top.
- `js/views/profile.js` — person page sections
- View as: `data/site.json` → `viewAs` (ids offered) and `viewAsLabels`; `F.setViewer(id)` in `js/data.js` makes `rootPerson()`/`owner()` return the viewer (tree root, relationship sentences); `A.chooseViewer()` in `js/app.js` shows the chooser (first visit, or the "Viewing as" chip in the tree HUD); choice kept in localStorage `viewAs` for one hour.
- Maps: `A.placeLink(place)` in `js/app.js` makes any place tappable; `A.showMap` opens a Leaflet sheet (cdnjs, OpenStreetMap tiles, dark CSS filter) using `data/places.json` coordinates.
- `scripts/` — `import_gedcom.py`, `build.py`, `build_share.py` (link-preview cards and pages; Pillow + the Inter fonts in /usr/share/fonts/opentype/inter), `attach_media.py`, `geocode_places.py`, `import_handoff.py` (one-off merge of the project handoff), `attach_drive_screenshots.py` (one-off)
- Media hunting: `scripts/find_wikitree.py --attach` matches deceased people to WikiTree profiles (public API, 1 req/s) and attaches the profile link, Find a Grave links quoted in the profile and up to four images (report `research/wikitree-matches.json`; re-run to pick up new people, `retry` entries are redone). `scripts/find_wikipedia_media.py --tagged --attach` does the same against Wikipedia/Wikidata/Commons for people with a `notable`/public-role tag (report `research/wikipedia-matches.json`). `scripts/audit_wikitree.py` re-checks every match against the current rules (`--dry` to preview, `--keep`/`--reject` for manual overrides) and removes the attachments of rejected ones. Wikimedia throttles this environment's shared IP hard (HTTP 429 after almost every call), so that pass is slow; WikiTree is not throttled. The 104 Ancestry photos referenced in the GEDCOM (`ancestryMedia`) cannot be downloaded without login: the owner must export them from Ancestry or share them via Drive.

Test locally: `python3 -m http.server 8000` then open http://localhost:8000.
Run `python3 scripts/build.py --check` before committing.
