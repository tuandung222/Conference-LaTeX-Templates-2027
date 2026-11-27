# Conference LaTeX Templates 2027

Overleaf-ready LaTeX templates for **ICML**, **ACL**, and **IJCAI**. Each folder is a self-contained project.

| Conference | Folder | Template version | Main file | Source |
|---|---|---|---|---|
| ICML  | [`ICML/`](ICML)   | ICML 2026 (latest released; update when ICML 2027 is published) | `example_paper.tex` | https://icml.cc/Conferences/2026/AuthorInstructions |
| ACL   | [`ACL/`](ACL)     | `*ACL` style files (acl-org, latest) | `acl_latex.tex` | https://github.com/acl-org/acl-style-files |
| IJCAI | [`IJCAI/`](IJCAI) | IJCAI-27 | `ijcai27.tex` | https://www.ijcai.org/authors_kit |

## Use on Overleaf

1. Download the repo as ZIP (Code → Download ZIP), or zip a single conference folder.
2. Overleaf → **New Project → Upload Project**, select the ZIP.
3. Set the main document (see table) and compile with pdfLaTeX (ACL also supports LuaLaTeX via `acl_lualatex.tex`).

Alternatively, with Overleaf's GitHub sync, import this repo and use the subfolder you need.

## Notes

- Templates are redistributed unchanged from the official sources; copyright and licenses belong to their respective organizers. Always check the official call for papers for the current year's formatting rules before submitting.
- ICML 2027 and ACL 2027 templates may be released later; replace the folder contents when they are available.
