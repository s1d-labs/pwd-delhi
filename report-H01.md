# H01: PWD Delhi public data (www.pwddelhi.gov.in)

**Status:** ✅ COMPLETE. All 14 projects finished on 5 Nov 2026. 3 rows stay out of reach ([9](#9-known-gaps-and-quality-issues)), and one flag needs a fix.
**Updated:** 5 Nov 2026 04:40 CET (09:10 IST) · **Family:** `pwd-delhi` · **Code:** `s1d-labs/pwd-delhi@6401038` (pushed; 1 uncommitted file: this report)
**Projects:** 14 projects, all with task `crawl`, target `www.pwddelhi.gov.in`, `proxy=IN`, `proxy_only=["95.134.119."]`: `pwd-delhi-projects`, `-project-details`, `-circulars`, `-court-cases`, `-arbitration`, `-contractors`, `-buildings`, `-flyovers`, `-fobs`, `-subways`, `-roads`, `-street-lights`, `-offices`, `-pages`
**Data:** `select data from public.records where project = 'pwd-delhi-projects'` (and the other 13 names) · Metabase "Team data (scrape_hub)" · bucket `s1d-labs-ansh`, folders `pwd-delhi-<name>/`
**Previous report:** first report

---

## Contents
1. [TL;DR](#1-tldr)
2. [Where things stand](#2-where-things-stand)
3. [Pick up here](#3-pick-up-here)
4. [What stands out](#4-what-stands-out)
5. [The source](#5-the-source)
   - 5.1 [Site map](#51-site-map)
6. [How it is collected](#6-how-it-is-collected)
7. [The data](#7-the-data)
   - 7.1 [Fields](#71-fields)
   - 7.2 [What is in it](#72-what-is-in-it)
   - 7.3 [How to query it](#73-how-to-query-it)
8. [Verification](#8-verification)
9. [Known gaps and quality issues](#9-known-gaps-and-quality-issues)
10. [Risks and open decisions](#10-risks-and-open-decisions)
11. [Next steps](#11-next-steps)

---

## 1. TL;DR
- **All 1,619 queue items are done.** The hub stores **45,923 records** in 14 projects and **5.14 GB** of files. The runs had 0 errors and 0 blocked requests.
- **Projects: 13,137 of 13,139.** The site's list sorts on `created_at`, and **8,767 projects share one value** (`2025-12-27T13:47`). The list pages repeat some rows and never show others. A read by cost range and by filters found 612 more projects. 2 projects stay out of reach.
- **Court cases: 2,149 of 2,149** (the same fix). **Circulars: 3,581 of 3,582.** The site's own S3 bucket refuses 19 circular files (403/404).
- **Bug (ours):** no road has `is_unnamed = true`. The 18 unnamed roads are also in the main list, and the main-list pass wrote over their flag ([9](#9-known-gaps-and-quality-issues), #3).
- **Most interesting:** the source cost data has impossible values. One "Civil work" shows ₹1,63,595 crore. 5,326 projects (40.5 %) show more expenditure than project cost ([4](#4-what-stands-out)).
- **Next action (owner: ansh):** fix the `is_unnamed` flag and the dashboard total of `pwd-delhi-project-details`, then run Setup ([11](#11-next-steps)).

## 2. Where things stand

| Project | State | Items done / total | Failed · pending · running | Records stored | Site total | Pace (24 h) | ETA |
|---|---|---:|---|---:|---:|---:|---|
| `pwd-delhi-projects` | ✅ | 314 / 314 | 0 · 0 · 0 | 13,137 | 13,139 | 314 | done |
| `pwd-delhi-project-details` | ✅ | 634 / 634 | 0 · 0 · 0 | 13,137 | 13,139 | 634 | done |
| `pwd-delhi-circulars` | ✅ | 43 / 43 | 0 · 0 · 0 | 3,581 | 3,582 | 43 | done |
| `pwd-delhi-court-cases` | ✅ | 58 / 58 | 0 · 0 · 0 | 2,149 | 2,149 | 58 | done |
| `pwd-delhi-arbitration` | ✅ | 6 / 6 | 0 · 0 · 0 | 390 | 390 | 6 | done |
| `pwd-delhi-contractors` | ✅ | 105 / 105 | 0 · 0 · 0 | 9,014 | 9,014 | 105 | done |
| `pwd-delhi-buildings` | ✅ | 13 / 13 | 0 · 0 · 0 | 1,011 | 1,011 | 13 | done |
| `pwd-delhi-flyovers` | ✅ | 2 / 2 | 0 · 0 · 0 | 78 | 78 | 2 | done |
| `pwd-delhi-fobs` | ✅ | 2 / 2 | 0 · 0 · 0 | 15 | 15 | 2 | done |
| `pwd-delhi-subways` | ✅ | 2 / 2 | 0 · 0 · 0 | 62 | 62 | 2 | done |
| `pwd-delhi-roads` | ✅ | 18 / 18 | 0 · 0 · 0 | 1,297 | 1,297 + 18 unnamed | 18 | done |
| `pwd-delhi-street-lights` | ✅ | 250 / 250 | 0 · 0 · 0 | 492 | (per day) | 250 | new days need Setup |
| `pwd-delhi-offices` | ✅ | 2 / 2 | 0 · 0 · 0 | 504 | 363 + 141 | 2 | done |
| `pwd-delhi-pages` | ✅ | 170 / 170 | 0 · 0 · 0 | 1,056 | 170 pages | 170 | done |

- The "site total" column comes from the site's API on 4–5 Nov 2026 (`totalElements`, `totalItems`, `total_records`).
- `queue.fetched` is much larger than the stored count for `pwd-delhi-projects` (39,445) and `pwd-delhi-court-cases` (6,447). The cause is the second pass and the union reads, which send the same ids again. The stored counts above are distinct ids.
- **Hub view:** the health check `pwd-delhi:www.pwddelhi.gov.in` is up (04:37 CET, 974 ms, via `in-10`). No project is paused or throttled.
- The work ran from 4 Nov 2026 20:25 CET to 5 Nov 2026 04:15 CET, in 36 runs on the runner accounts of 3 team members.

## 3. Pick up here
- **Repo:** `~/pwd-delhi` (branch `main`, in step with `origin/main`; the only uncommitted file is this report). **Run the tests:** `.venv/bin/python -m pytest tests -q`. **Try one item:** `myproxy run .venv/bin/python crawl.py --local roads 1`.
- **Caution:** `~/work/pwd-delhi` is a second clone at `44681ec` (the template, 4 commits behind). Do not work there; use `~/pwd-delhi`, or do `git pull` there first.
- **Next action:** in `parsers.py`, function `parse_rows`, do not write `is_unnamed = False` for the main road list. Then run Setup ([11](#11-next-steps), #1).
- **Waiting on:** decisions by ansh: the 3 deletions ([11](#11-next-steps), #9) and whether to chase the last 3 rows ([10](#10-risks-and-open-decisions)).

## 4. What stands out
1. **The paging of the site loses rows, and does it the same way every time.** The project list sorts on `created_at`, and 8,767 of 13,137 projects carry `2025-12-27T13:47` (a bulk import). Two full passes returned the same 13,136 rows with only 12,525 distinct ids. Pages 42–47 repeat pages 118–124. *So what:* do not trust page-by-page reads of these lists. The code now reads projects by cost range (`budget_range`) and court cases per court, category and status.
2. **The cost fields hold impossible values.** The source totals ₹5,48,297 crore for "completed" works. Three works alone show ₹1,63,595 crore (`48960`, "Civil work"), ₹1,46,373 crore (`10520`, "Fixing Road signages") and ₹1,25,932 crore (`29896`). These are probably data-entry errors at the source (not confirmed). *So what:* filter the outliers before you sum amounts.
3. **Expenditure is above project cost in 5,326 of 13,137 projects (40.5 %).** In the extreme cases, a street-lighting work with a cost of ₹4,16,936 shows ₹14.98 crore spent (359 times). A hospital maintenance work with a cost of ₹2,50,000 shows ₹6.00 crore spent (240 times). This is an indicator, not a finding. Many of these are running maintenance accounts with a token estimate.
4. **2,477 "working" projects are past their end date, and 2,370 of them show 0 % physical progress.** Only 1,075 projects have any physical progress entry. The progress data at the source is thin.
5. **Court-case dates are stale at the source.** 426 active cases have a next hearing date in the past. Only 14 cases have a hearing in the next 30 days. 1,319 of 1,331 archived cases have no status.
6. **Arbitration claims total ₹2,554 crore**, and awards total ₹651.9 crore. The largest claim is ₹306.73 crore, for the elevated road over the Barapullah Nallah (`1711`). The same work has a second claim of ₹128.28 crore (`1729`).
7. **The contractor register has 9,014 rows but 7,720 distinct names.** About 1,294 rows repeat a name. Probably the same firm is registered more than once (not checked).
8. **The street-light report covers 3 divisions only**, on 206 days from 2 Mar 2026 to 4 Nov 2026. On 4 Nov 2026 it showed 25,350 lights installed, 24,928 working and 400 to repair.

## 5. The source
- **Publisher:** Public Works Department (PWD), Government of NCT of Delhi. The pages call JSON APIs on the same host. No key, no login and no captcha are necessary for public data.
- **Network:** the site (an AWS load balancer) answers 403 to Germany (team box), to GitHub runners, and to the team proxies in `191.219.x`. It answered only through `95.134.119.x` (`in-08` to `in-10`) on 4–5 Nov 2026. The circular files on S3 (`pwddelhi.s3.ap-south-1.amazonaws.com`) answer from anywhere.
- **robots.txt:** `Disallow:` (empty), so all paths are permitted. No 429 or 503 during the crawl: `http_<code>` metrics show only `file_http_403` (38, the S3 files of [9](#9-known-gaps-and-quality-issues), #2).

### 5.1 Site map
| What | URL / form | Notes |
|---|---|---|
| Projects (list) | `GET /api/projects/search?page=&size=` | 0-based pages; **`size` max 100**; sort parameters have no effect; filters `zoneId`, `circleId`, `divisionId`, `subDivisionId`, `categoryId`, `budget_range=<lo>-<hi>` (rupees, inclusive) |
| Project detail | `/api/projects/<id>`, `/progress-chart`, `/location-history`, `/inspections`, `/media?limit=100&offset=` | photos in pages of 100 |
| Circulars | `POST /circular/api/search` (multipart `page`, `size`) | files on S3 |
| Court cases | `POST /api/litigation/court-cases/search?office_type=pwd_office&report_type=list_of_cases` | `is_archived=true` gives a separate list; filters `court_id`, `case_category_id`, `current_status` |
| Arbitration | `POST /api/litigation/arbitration-cases/search` | `secretariat` lists are empty |
| Contractors | `GET /pms/api/contractors?sort_by=id&sort_order=ASC` | sort by id works here |
| Maintenance inventory | `/api/maintenance/{buildings,flyovers,fobs,subways,roads}/search`, `/api/maintenance/roads/<id>` | `list_type=unnamed` for unnamed roads |
| Street lights | `/street-light-inspection/api/data?date=YYYY-MM-DD` | one call per day |
| Offices | `/api/nodal-officers?limit=10000`, `/pms/api/users-tree` | contact data removed |
| Pages | the 170 URLs of `sitemap.xml` (English and Hindi) | documents in `<main>`; the home page also holds the menu and pop-up documents |
| Not public / no data | PWD Sewa, `/admin`; sanction search (`/api/tenders/search`: "backend not ready"); arbitrators, consultants, desilting ("No data found") | not scraped |

## 6. How it is collected
- **Code:** `crawl.py` (the task: one handler for each item kind, requests, file downloads, the hub loop); `parsers.py` (pure parsing: requests, typed values, `scrub()`, one flat record for each row, page parsing); `family.py` (projects, queues, pool settings); `setup_family.py` (Setup workflow); `filters.json` (filter ids for the union reads); `pages.txt` (sitemap); `project_detail_ids_*.txt` (ids for detail items).
- **Queue:** one item = one API page of 100 rows (25 projects for details), one day (street lights), one site page, one cost range (`<CRAWL>-cost-<lo>-<hi>`), one filter union (`<CRAWL>-filters-active|archived`), or 25 project ids (`<CRAWL>-ids<n>-<nnnn>`). The key prefix `CRAWL = "2026-11"` marks the pass.
- **Pace & behaviour:** 2 threads for each worker (4 for circulars and pages). Each thread waits 1 s after each request to the site. At most 3 workers at the same time (3 proxies). The site answered in 0.25 s on average for project details (13,860 s over 56,360 requests). Files on S3 and the uploads go direct, not through the proxy.
- **Decision (ansh, 4 Nov 2026):** scrape the whole site on the pool, never on the box.
- **Decision (Claude, 4 Nov 2026):** remove phone numbers, e-mail addresses, fax numbers, PAN, bank details, login names and private addresses of parties from records and raw files (`parsers.scrub`). Keep the names of firms, courts, advocates, arbitrators and officers.
- **Decision (Claude, 5 Nov 2026):** read projects by cost range and court cases by filter union, after two identical passes showed the paging gap.

## 7. The data
- **Where:** `public.records` (one row for each `project`, `record_id`); bucket `s1d-labs-ansh`: `pwd-delhi-<name>/pages/<key>.json.gz` (raw answers), `pwd-delhi-circulars/files/<id>.pdf` (3.54 GB), `pwd-delhi-pages/docs/<doc id>.<ext>` (0.47 GB), `pwd-delhi-project-details/files/<project id>/<n>.<ext>` (photos; 1.12 GB with raw answers).
- **Record id:** the site's own id (`141440`), except `<date>-<division id>` for street lights, `office-<id>` for offices, and `page:<path>`, `row:<page>#<table>.<row>`, `doc-<sha1>` for pages.
- **Example** (`pwd-delhi-court-cases`, `999`): `{"id": 999, "court": "High Court of Delhi", "zone": "South Maintenance Zone", "circle": "South Maintenance Circle", "zone_id": 3, …}`.

### 7.1 Fields
| Field | Source | Notes |
|---|---|---|
| `estimated_cost`, `tender_amount`, `sanctioned_amount` | project list | rupees, as the API gives them; **outliers up to ₹1.6 lakh crore** |
| `project_cost`, `expenditure`, `cost_remaining` | progress chart | **negative `cost_remaining` in 40.5 % of projects** |
| `status_history` (derived) | status logs | `"<date> <status>; …"`; **4,827 projects have no history** |
| `monthly_trend` (derived) | progress chart | `"YYYY-MM: physical p, financial f; …"` |
| `next_hearing_date` | court list | **in the past for 426 active cases** |
| `is_unnamed` (derived) | roads | **wrong: false for all 1,297 roads** ([9](#9-known-gaps-and-quality-issues), #3) |
| `file_status`, `file_path`, `file_sha256` | circulars, documents | `stored`, `missing`, `error`, `none` |
| dates | all | `YYYY-MM-DD`; UTC timestamps read in Indian time |

### 7.2 What is in it
| Projects by status | Count | Cost (₹ crore, source values) |
|---|---:|---:|
| `completed` | 7,970 | 5,48,297.2 |
| `working` | 5,151 | 9,795.4 |
| `handovered` | 16 | 164.0 |

| Projects by zone | Count |
|---|---:|
| East Maintenance Zone | 3,176 |
| South Maintenance Zone | 2,831 |
| North Maintenance Zone | 2,450 |
| Health Zone | 1,977 |
| Judiciary & Project Zone | 1,223 |
| (no zone) | 697 |

| Court cases by court (top 5) | Count | | Circulars by category | Count |
|---|---:|---|---|---:|
| High Court of Delhi | 814 | | `circular` | 1,050 |
| Labour Court | 236 | | `office_order` | 908 |
| Tis Hazari Court | 208 | | `transfer_posting` | 846 |
| District Court | 166 | | `office_memorandum` | 390 |
| Dwarka Court | 127 | | `housing_allotment` | 127 |

- **Roads:** 1,732.4 km of road, 7,426.1 lane-km. **Buildings:** 480 hospital buildings are the largest group.
- **Circulars:** from 1 Nov 1977 to 3 Nov 2026; 338 in 2026. **Documents:** 324 PDF (316.4 MB), 7 ZIP (154.0 MB), 1 XLSX.
- **Photos:** 769 photos of 107 projects. Location history for 167 projects. No inspections at the source.

### 7.3 How to query it
```sql
-- projects with cost, progress and status history in one row
select p.record_id, p.data->>'project_name' name, p.data->>'status' status,
       (p.data->>'estimated_cost')::numeric cost, (d.data->>'expenditure')::numeric spent, d.data->>'status_history' history
from public.records p join public.records d on d.project = 'pwd-delhi-project-details' and d.record_id = p.record_id
where p.project = 'pwd-delhi-projects' limit 20;

-- active court cases by court and status
select data->>'court' court, data->>'current_status' status, count(*)
from public.records where project = 'pwd-delhi-court-cases' and data->>'is_archived' = 'false' group by 1, 2 order by 3 desc;

-- circulars of 2026 with their file in the bucket
select data->>'uploaded_date', data->>'subject', data->>'file_path'
from public.records where project = 'pwd-delhi-circulars' and data->>'uploaded_date' >= '2026-01-01' order by 1 desc;

-- arbitration claims and awards by status (₹ crore)
select data->>'current_status', count(*), round(sum((data->>'total_claim_amount')::numeric)/1e7, 1), round(sum((data->>'award_amount')::numeric)/1e7, 1)
from public.records where project = 'pwd-delhi-arbitration' group by 1;
```

## 8. Verification
- **Tests:** 20 passed (`.venv/bin/python -m pytest tests -q`, 5 Nov 2026 04:38 CET). Offline, on saved API answers with personal values replaced.
- **CI:** last `check` and `setup`: success, 5 Nov 2026 03:57 CET, commit `6401038`. The `check` workflow cannot reach the site; its `scrape-check` step may fail and is set to `continue-on-error`.
- **scrape-check:** last result 5 Nov 2026 03:43 CET: OK, 0 failed, 0 warnings (union items, through `myproxy`). Earlier on 4–5 Nov 2026: OK for all 14 projects.
- **Cross-checks done:** stored counts against the site's totals (table in [2](#2-where-things-stand)); record ids stable on rerun (scrape-check); the paging gap measured from the raw pages in the bucket (two passes, identical).
- **Not checked:** the content of the 3,562 stored PDFs (only the size and checksum at upload); whether the 1,294 repeated contractor names are the same firm; the cause of the cost outliers.

## 9. Known gaps and quality issues
| # | Issue | Size | Impact / what to do |
|---|---|---|---|
| 1 | **Projects the site does not show** (missed by us, caused by the source) | 2 of 13,139 | Both have no cost. The filter union found 1,467 of the 1,474 projects at cost 0–1 (failure `cost_bucket_short`). Try filter pairs (zone × category) for that range, or accept. |
| 2 | Circular files refused by the site's S3 (missing at the source) | 19 of 3,581 | Records keep `file_status = missing` and the URL. Retrying will not help. |
| 3 | **`is_unnamed` is false for every road** (our bug) | 18 roads | All 18 unnamed roads are also in the main list (checked in the raw pages), and the later main pass overwrote the flag. Fix in `parsers.parse_rows`, then re-run the unnamed items. |
| 4 | One circular missing (missed by us, probably the paging gap) | 1 of 3,582 | Read circulars by date range (`fromDate`, `toDate`) as a union. |
| 5 | Dashboard total of `pwd-delhi-project-details` is too high (our mistake) | 13,802 expected vs 13,139 | The detail-by-id items count their projects again. Set their `expected` to 0 in `family.py`. Progress and ETA only. |
| 6 | Cost outliers and expenditure above cost (at the source) | 5,326 projects; 3 values above ₹1 lakh crore | Flag or filter before analysis ([4](#4-what-stands-out)). |
| 7 | Stale or empty fields (at the source) | 426 past hearing dates; 4,827 projects with no status history; 6,452 with no funding source | Data quality of the source; document it in any use. |

## 10. Risks and open decisions
- **Risks:**
  - A change to `CRAWL` starts a new full pass of about 6–8 hours. Change it only for a planned refresh, and set `FILES_SINCE` at the same time, or all 3.5 GB of circular files download again.
  - The site may change its accepted proxy range. Then all items fail with 403. Watch `http_403` on scrape.s1d.me and pause the projects.
  - `in-06` and `in-07` were not tested (reserved for another member). Only 3 proxies serve this family.
- **To decide (ansh):**
  1. Chase the last 3 rows (#1, #4) with more union reads, or accept them. *Recommendation:* fix #4 (one small item kind), accept #1.
  2. How often to refresh. *Recommendation:* run Setup daily for new street-light days, and a full pass each month with `FILES_SINCE`.

## 11. Next steps
**To do now**
1. Fix `is_unnamed`: in `parsers.parse_rows`, set the flag only for `unnamed-roads` items, and leave it out for `roads` (`parsers.py`, the line `rec["is_unnamed"] = kind == "unnamed-roads"`). Then re-queue the `2026-11-unnamed-p0001` item, or add a new key, and run Setup.
2. In `family.py`, `detail_id_items()`: set `"expected": 0`, push, then run Setup (`gh workflow run setup.yml -R s1d-labs/pwd-delhi`).

**To decide**
3. The last 3 rows ([10](#10-risks-and-open-decisions), decision 1).
4. The refresh plan ([10](#10-risks-and-open-decisions), decision 2).

**Later**
5. Add a circulars union by date range for the 1 missing circular (#4).
6. Check the repeated contractor names: `select lower(data->>'name'), count(*) from public.records where project = 'pwd-delhi-contractors' group by 1 having count(*) > 1 order by 2 desc;`
7. Load the PDFs to text, if the circulars will be searched.

**Housekeeping**
8. Update or remove the stale clone `~/work/pwd-delhi` (at `44681ec`).
9. Waiting for a yes from ansh to delete: `tests/pages/catalogue-page-1.html` (template page), `__pycache__/crawl.cpython-312.pyc` (committed by the template; remove from git only), `.scrape-check/` (test output).
10. No secrets in the repo or in this report. No secrets were shared in chat.
