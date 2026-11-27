# Conference LaTeX Templates 2027

Overleaf-ready LaTeX templates for **ICML**, **ACL**, and **IJCAI**. Each folder is a self-contained project.

| Conference | Folder | Template version | Main file | Source |
|---|---|---|---|---|
| ICML  | [`ICML/`](ICML)   | ICML 2027 | `example_paper.tex` | https://icml.cc/Conferences/2027/AuthorInstructions |
| ACL   | [`ACL/`](ACL)     | `*ACL` style files (acl-org, latest) | `acl_latex.tex` | https://github.com/acl-org/acl-style-files |
| IJCAI | [`IJCAI/`](IJCAI) | IJCAI-27 | `ijcai27.tex` | https://www.ijcai.org/authors_kit |

## Deadlines & milestones (2027)

All times are **Anywhere on Earth (AoE, UTC-12)**. Last checked: 2026-11-27. Dates can change, so always confirm on the official site.

### Timeline at a glance

| Date | Event |
|---|---|
| 31 Dec 2026 | ICML: suggested OpenReview account creation deadline |
| 04 Jan 2027 | **IJCAI** abstract deadline; **ACL** ARR submission deadline (January cycle) |
| 08 Jan 2027 | ICML: paper submission opens |
| 11 Jan 2027 | **IJCAI** author information and full paper deadline |
| 14 Jan 2027 | **ICML** abstract deadline |
| 18 Jan 2027 | IJCAI: non-primary paper payment deadline |
| 22 Jan 2027 | **ICML** full paper deadline |
| 23 Feb 2027 | ICML: first-stage rejection notification |
| 25 Feb 2027 | IJCAI: summary reject notification |
| 30 Mar - 02 Apr 2027 | IJCAI: author response period |
| 21 Apr 2027 | IJCAI: paper notification |
| 03 May 2027 | ICML: author notification (final decisions) |
| 07 May 2027 | IJCAI: camera-ready |
| 31 Jul - 06 Aug 2027 | ICML 2027, Rio de Janeiro, Brazil |
| 07 - 13 Aug 2027 | IJCAI-27, Kyoto, Japan (satellite: Hengqin, China, 15 - 17 Aug) |
| 17 - 22 Aug 2027 | ACL 2027, Kyoto, Japan |

### ICML 2027 - Rio de Janeiro, Brazil (31 Jul - 6 Aug 2027)

| Milestone | Date |
|---|---|
| Suggested OpenReview account creation | 31 Dec 2026 |
| Paper submission opens | 08 Jan 2027 |
| Abstract deadline | 14 Jan 2027 |
| Full paper deadline | 22 Jan 2027 |
| First-stage rejection notification | 23 Feb 2027 |
| Author notification (final decisions) | 03 May 2027 |
| Expo / Tutorials / Main / Workshops | 31 Jul / 1 Aug / 2 - 4 Aug / 5 - 6 Aug 2027 |

Page limit: 8 pages main body (9 in camera-ready), references and appendices unlimited. Double-blind. Source: https://icml.cc/Conferences/2027/Dates

### ACL 2027 - Kyoto, Japan (17 - 22 Aug 2027)

ACL uses a two-stage process: submit to [ACL Rolling Review (ARR)](https://aclrollingreview.org), then **commit** the reviewed paper to ACL.

| Milestone | Date |
|---|---|
| ARR submission deadline (latest cycle for ACL 2027: January 2027) | 04 Jan 2027 |
| Commitment deadline | TBA |
| Notification of acceptance | TBA |
| Camera-ready deadline | TBA |
| Tutorials / Workshops / Main conference | 17 Aug / 18 - 19 Aug / 20 - 22 Aug 2027 |

Page limit: long 8 pages, short 4 pages (camera-ready +1), references unlimited. Mandatory Limitations section and Responsible NLP checklist. Papers that already have ARR reviews and a meta-review from an earlier cycle can also be committed. Sources: https://2027.aclweb.org and https://aclrollingreview.org/dates

### IJCAI-27 - Kyoto, Japan (7 - 13 Aug 2027) + Hengqin, China (15 - 17 Aug 2027)

Main track and the four special tracks (AI4Science, AI and Health, AI the Arts and Creativity, AI for Social Good) share the same deadlines.

| Milestone | Date |
|---|---|
| Abstract submission deadline | 04 Jan 2027 |
| Author information deadline | 11 Jan 2027 |
| Full paper deadline (including appendix) | 11 Jan 2027 |
| Non-primary paper payment deadline | 18 Jan 2027 |
| Summary reject notification | 25 Feb 2027 |
| Author response period | 30 Mar - 02 Apr 2027 |
| Paper notification | 21 Apr 2027 |
| Camera-ready copy | 07 May 2027 |

Page limit: 9 pages total (7 body + up to 2 for references and optional ethics statement); over-length papers are rejected without review. Double-blind. Primary Paper Initiative: a USD 100 submission fee is waived for primary papers. Other tracks (Journal, Sister Conferences, Demos, etc.) have different deadlines. Source: https://2027.ijcai.org/ijcai-2027-call-for-papers-main-track/

## Use on Overleaf

1. Download the repo as ZIP (Code → Download ZIP), or zip a single conference folder.
2. Overleaf → **New Project → Upload Project**, select the ZIP.
3. Set the main document (see table) and compile with pdfLaTeX (ACL also supports LuaLaTeX via `acl_lualatex.tex`).

Alternatively, with Overleaf's GitHub sync, import this repo and use the subfolder you need.

## Notes

- Templates are redistributed unchanged from the official sources; copyright and licenses belong to their respective organizers. Always check the official call for papers for the current year's formatting rules before submitting.
- ACL 2027 may publish updated style files later; replace the `ACL/` folder contents when they do.
