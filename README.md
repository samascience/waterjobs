# U.S. water and environmental engineering jobs: H-1B directory

**December 17, 2026 snapshot** | [Download ZIP](https://github.com/samascience/waterjobs/archive/refs/heads/main.zip) | [Offline finder](index.html) | [Excel workbook](Water-Engineering-H1B-Directory.xlsx) | [CSV and JSON data](data/)

Search 145 U.S. job ads, find employers with a history of H-1B filings, or explore 94 job boards and career sites. **Only 3 ads explicitly offered H-1B support for the advertised position.** Past filings are a separate way to find employers worth asking, not evidence that a particular job offers sponsorship.

This is a saved directory, not a live feed. The ads were reviewed on December 16-17, 2026. Positions can close early, policies can change, and no employer was contacted. Check the original ad and confirm the exact role, location and start date with the hiring team.

## Open the finder offline

1. Use **Download ZIP** above and extract the archive, or open [index.html](index.html) on GitHub and choose **Download raw file**. Keep the `.html` extension. GitHub's source preview does not run the finder.
2. Open the saved `index.html` in a browser with JavaScript enabled. The page includes its data, styles and search logic. No installation, server or internet connection is needed to browse it. External postings, searches and source links need internet access.
3. Start in **145 job ads**. Set **Sponsorship** to **Explicit H-1B support**. Try **Worksite** = **Texas** to see the Austin role. Search by title, employer, skill or requisition ID and use **Experience** to narrow the results. **Reset** clears the current filters; **Show more** loads another page of matches.

### What the ad actually says

| Finder filter | Ads | How to use the result | `sponsorship_class` in CSV |
| --- | ---: | --- | --- |
| Explicit H-1B support | 3 | CDM Smith: Hartford, CT (4782), Austin, TX (3227) and Phoenix, AZ (4664). The statement applies to those requisitions, not every job at the company. | `yes` |
| Conditional or visa unclear | 3 | Northwestern made H-1B support conditional. HNTB and the University of Illinois Urbana-Champaign mentioned sponsorship without specifying H-1B. Confirm the visa type and conditions. | `other` |
| Sponsorship not stated | 139 | No commitment was found in the ad. Silence is neither an offer nor a refusal. Ask before investing time in an application. | `ask` |

**All six mentioning support** combines the first two rows. Read the employer's wording and the notes in [jobs.csv](data/jobs.csv) or the workbook. Experience bands are search aids, not eligibility rules. Check degree, licensing, pay period and review dates in the original ad.

To expand the search, switch to **water employers** or **broader employers**. Filter by sector and filing type, such as FY26 new employment or change of employer. Selecting a worksite limits the filing counts to that location. Example titles can still come from other locations. Under **job sites**, filter by channel to find specialist boards, employer portals, research institutions and utilities. A web search or career page is not a screened vacancy.

## Track applications in Excel

Save a private copy of the [13-sheet workbook](Water-Engineering-H1B-Directory.xlsx). **Start Here** links to the six ads mentioning support and all other sheets. Use the filter arrows in row 3 on the tabular sheets.

- **Sponsorship** contains those six ads; the three explicit offers of support are green. **More Jobs** contains the 139 unstated leads. For ads covering several states, use a *Contains* filter on **State**.
- Use the **Follow-up** dropdown on either job sheet to record progress, such as **Asked HR**, **Support confirmed**, **Applied** or **Closed**. Keep personal notes and your edited tracker out of the public repository.
- **Search Guide** has search terms and recruiter questions. For example: "For requisition [ID] in [city], will the employing entity sponsor a first cap-subject H-1B, including registration if needed, for this start date?" For a change of employer or a research appointment, use the corresponding question instead.

## Data files

The [data directory](data/) contains UTF-8 CSVs with headers and a JSON copy of the finder data. CSV dates use `YYYY-MM-DD`. Import identifiers such as `reference`, `case_number` and `soc_code` as text. Blank fields mean missing, not captured or not applicable; they are not numeric zeros. Links are exported as URLs, not just spreadsheet labels.

| File | Rows | Contents |
| --- | ---: | --- |
| [jobs.csv](data/jobs.csv) | 145 | One row per ad or campaign, with evidence, requirements, pay, dates, `posting_url` and optional `other_url`. Multiple state codes are separated by `; `. |
| [job_sites.csv](data/job_sites.csv) | 94 | **Job Sites**: channel, destination URL and search suggestions. |
| [water_employers.csv](data/water_employers.csv) | 336 | **Water Employers**: filing counts, example titles, employer links and policy notes. |
| [broader_employers.csv](data/broader_employers.csv) | 457 | **Other Environmental**: non-water cases, including some air, safety and energy roles. |
| [states.csv](data/states.csv) | 53 | **By State**: 50 states, DC, Guam and the U.S. Virgin Islands. Multi-state ads count in each listed state. |
| [local_employers.csv](data/local_employers.csv) | 1,058 | **Local Employers**: employer and worksite state, example cities and filing counts. |
| [research_public.csv](data/research_public.csv) | 172 | **Research & Public**: a subset of historical employers, not a list of confirmed cap-exempt sponsors. |
| [dol_cases.csv](data/dol_cases.csv) | 2,123 | **DOL Cases**: unique certified cases, titles, worksites, decision dates, worker counts, wage units and quarterly `source_url`. |
| [uscis_approvals.csv](data/uscis_approvals.csv) | 721 | **USCIS Approvals**: 716 historical names plus 5 job-only references. Includes unmatched names and match flags by year. |
| [search_guide.csv](data/search_guide.csv) | 27 | **Search Guide**: questions, search phrases and links. `workbook_location` identifies internal sheet links. |
| [sources.csv](data/sources.csv) | 46 | **Sources**: selection rules, policy references, limitations and links to 12 DOL and 3 USCIS data files. |

[finder.json](data/finder.json) contains the complete `script#data` object from the HTML: `jobs`, `groups.Water`, `groups.Adjacent` (broader), `sites` and `states`. Each site is `[channel, name, [label, URL], guidance]`. An employer's `local` entries are keyed by worksite code and contain, in order, all three-year cases, FY26 cases, FY26 new, FY26 change, three-year new, three-year change and example cities.

To list the three explicit ads with Python 3, run this from the extracted directory:

```python
import csv

with open("data/jobs.csv", encoding="utf-8", newline="") as f:
    for job in csv.DictReader(f):
        if job["sponsorship_class"] == "yes":
            print(job["state"], job["title"], job["posting_url"])
```

## Sources, methods and limits

**Job ads.** The selection covers public employer and university ads, not the entire U.S. market. Known closed, internship, citizenship-only and no-sponsorship postings were excluded. One campaign can cover multiple offices; an ad is not a count of hires. Posted pay is in USD per year unless another period is noted. Historical filing wages are separate from advertised pay.

**Department of Labor (DOL).** The [Office of Foreign Labor Certification disclosure files](https://www.dol.gov/agencies/eta/foreign-labor/performance) cover FY2024-26 here (October 1, 2023 through September 30, 2026). The directory uses certified H-1B [Labor Condition Applications (LCAs)](https://flag.dol.gov/programs/LCA) by decision date, deduplicated by `case_number`. The worksite is from the main disclosure record, not necessarily headquarters.

- **Water:** 1,057 cases. Title screening included wastewater, hydrology, drainage, reuse, flood and stormwater work. Water-related Standard Occupational Classification (SOC) codes included 17-2051.02, 19-2043 and 11-9121.02. Of these cases, 687 had title evidence and 370 relied on the occupation code alone.
- **Broader environmental:** 1,066 other cases, selected by Environmental Engineers SOC 17-2081 or related titles such as remediation, wetlands or PFAS. Cases belong to only one group. Titles and codes can miss relevant work or include weak matches; inspect `match` and `job_title_as_filed`.

Of the 336 water and 457 broader employer names, **77 appear in both groups**, leaving **716 distinct names**. `name_key` normalizes case and accents, converts `&` to `AND` and removes spaces and punctuation. Use it to compare employer summaries with cases, not as proof of legal identity. Affiliates can have different names and unrelated entities can share a name.

An LCA can cover several workers. `new_workers` and `change_workers` are requested workers; summaries count a case once in each category with a positive count. The categories can overlap. New employment does not identify first-time cap registrations. **A certified LCA is not a hire, a visa approval or a promise to sponsor.**

**USCIS.** The [H-1B Employer Data Hub](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub) reports petition approvals **across all occupations**, not for a specific posting or water team. Counts are grouped by normalized petitioner name and fiscal year across locations. Six name variants are documented in **Sources**. Unmatched names and ambiguous identifier suffixes leave counts blank; `0` means a reported zero. Totals already include new and change approvals. Do not add approvals to LCAs, pair them case by case or infer an approval rate. See the [Hub definitions](https://www.uscis.gov/tools/reports-and-studies/h-1b-employer-data-hub/understanding-our-h-1b-employer-data-hub).

## Recheck or refresh the snapshot

1. Follow `posting_url` and search the employer's site by requisition ID if a link has moved. Recheck the deadline, exact sponsorship wording and hiring entity. Record the review date and remove closed ads from any new snapshot.
2. For historical updates, use [sources.csv](data/sources.csv) to find the original quarters and fiscal years. For newer files, start at the DOL and USCIS pages above. Repeat the case, occupation and name checks separately for each source. Review ambiguous matches manually.
3. Update the workbook, the embedded HTML data, displayed dates and counts, and the matching CSV and JSON exports together. The finder reads its embedded data, not `data/`; editing a CSV alone will not update it. Reconcile unique cases, overlapping names and ad categories before publishing.

This directory is a research aid, not legal advice. Confirm current eligibility, timing and any cap exemption with the employer and qualified immigration counsel.