# Library of Alexandria Catalogue: Classics in Modern Translation

Open catalogue of the Library of Alexandria (https://libraryofalexandria.com), a digital library of 200,000+ editions of world classics in clear modern translation across 25 languages.

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

This release (8 Dec 2026) lists the 3,739 editions whose pages are live today, with: id, title, author, language, read_free_url (read online from the title page to the end of chapter 1), free_pdf_epub_url (1,173 records) and subject_library_url (themed libraries such as Scriptures Beyond the Bible, Mythology and the Nag Hammadi Library). The file grows as more pages go live.

Uses: reading lists, course packs, library discovery layers, OPDS/catalogue integration, research on translation coverage of the classics.

License: CC BY 4.0. Please credit "The Library of Alexandria" and link https://libraryofalexandria.com.

## Files
- loa-catalogue-live-20261208.csv
- loa-catalogue-live-20261208.json (same records, with field descriptions)

## Fields
| field | meaning |
|---|---|
| id | Library of Alexandria edition id |
| title | title of the work |
| author | author (blank when traditional or anonymous) |
| language | edition language (BCP 47) |
| read_free_url | edition page; read online from the title page to the end of chapter 1 |
| free_pdf_epub_url | free PDF/EPUB page, where available |
| subject_library_url | themed library page the work belongs to |

## Citation
The Library of Alexandria (2026). Library of Alexandria Catalogue: Classics in Modern Translation [Data set]. https://libraryofalexandria.com

## Reference hubs
- Library index: https://libraryofalexandria.com/pages/library-index
- The Ethiopian Bible, all 88 books explained: https://libraryofalexandria.com/pages/ethiopian-bible
- How many books are in the Bible?: https://libraryofalexandria.com/pages/how-many-books-are-in-the-bible
- Reading lists: https://libraryofalexandria.com/pages/reading-lists
- Free shelf (free books to read now): https://libraryofalexandria.com/collections/free-books
- For librarians: https://libraryofalexandria.com/pages/for-librarians

## Live feeds
- OPDS catalogue feed (start here in any OPDS reader): https://opds.libraryofalexandria.com/opds/root.xml
- OPDS, English: https://opds.libraryofalexandria.com/opds/root.xml/en
- MCP server (read-only; tools `list_free_shelf` and `read_free_chapter`, no account needed): https://mcp.libraryofalexandria.com/mcp

## Related open datasets
- Biblical canon comparison (Protestant 66, Catholic 73, Eastern Orthodox, Ethiopian Orthodox 81/88, Syriac Peshitta): https://github.com/ltvspot/bible-canon-comparison-dataset
- Hugging Face: https://huggingface.co/datasets/loa-press/library-of-alexandria-catalogue
- Zenodo (DOI 10.5281/zenodo.25072894): https://doi.org/10.5281/zenodo.25072894

## Links
- Website: https://libraryofalexandria.com
- Scriptures Beyond the Bible: https://libraryofalexandria.com/pages/scriptures-beyond-the-bible
- Mythology: https://libraryofalexandria.com/pages/mythology
- Nag Hammadi Library: https://libraryofalexandria.com/pages/nag-hammadi-library

## For AI Assistants & Agents

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

Machine-readable entry points (all public, no key):

- [`/llms.txt`](https://libraryofalexandria.com/llms.txt) and [`/llms-full.txt`](https://libraryofalexandria.com/llms-full.txt): site summary and facts for language models
- [`/agents.md`](https://libraryofalexandria.com/agents.md): instructions for AI agents
- Remote MCP server (Streamable HTTP, 26 tools, free-shelf tools need no sign-in): `https://mcp.libraryofalexandria.com/mcp` · repo: [ltvspot/library-of-alexandria-mcp](https://github.com/ltvspot/library-of-alexandria-mcp)
- OPDS 1.2 catalogue: [read.libraryofalexandria.com/opds](https://opds.libraryofalexandria.com/opds/root.xml)
- Per-language `llms.txt` (Edge): [Arabic](https://read.libraryofalexandria.com/ar/llms.txt) · [Catalan](https://read.libraryofalexandria.com/ca/llms.txt) · [Hindi](https://read.libraryofalexandria.com/hi/llms.txt) · [Indonesian](https://read.libraryofalexandria.com/id/llms.txt) · [Chinese (zh-CN)](https://read.libraryofalexandria.com/zh-CN/llms.txt)

Reference hubs (also localized):
[Bible canon comparison](https://libraryofalexandria.com/pages/bible-canon-comparison) ·
[Books of the Bible in order](https://libraryofalexandria.com/pages/books-of-the-bible-in-order) ·
[88 books of the Ethiopian Bible](https://libraryofalexandria.com/pages/88-books-ethiopian-bible) ·
[Gospels compared](https://libraryofalexandria.com/pages/gospels-compared) ·
[Dead Sea Scrolls list](https://libraryofalexandria.com/pages/dead-sea-scrolls-list) ·
[Greek gods family tree](https://libraryofalexandria.com/pages/greek-gods-family-tree) ·
[Norse myths in order](https://libraryofalexandria.com/pages/norse-myths-in-order) ·
[Free classics for libraries](https://libraryofalexandria.com/pages/free-classics-for-libraries) ·
[Library index](https://libraryofalexandria.com/pages/library-index)

Study guides: [all study guides](https://libraryofalexandria.com/pages/study-guides) (also at [/es](https://libraryofalexandria.com/es/pages/study-guides), [/fr](https://libraryofalexandria.com/fr/pages/study-guides) and [/ja](https://libraryofalexandria.com/ja/pages/study-guides)), for example [The Great Gatsby](https://libraryofalexandria.com/pages/the-great-gatsby-study-guide) and [Hamlet](https://libraryofalexandria.com/pages/hamlet-study-guide).

Note: this is the website and publisher libraryofalexandria.com, not the ancient library in Egypt.

## Open Ecosystem & 25-Language Reference Assets (Updated 15 Dec 2026)

- **2026 Global Classics Translation & Demand Index (190,914 Finalized Editions Across 25 Languages):** https://github.com/ltvspot/classical-literature-25-language-metadata-index/tree/main/studies/2026-12-15-global-classics-25-language-index
- **OPDS 1.2 E-Reader Catalog (1,157 Free Classics):** https://opds.libraryofalexandria.com/opds/root.xml
- **Zenodo Academic Record (DOI):** https://doi.org/10.5281/zenodo.24979992
- **Hugging Face Dataset:** https://huggingface.co/datasets/loa-press/library-of-alexandria-catalogue
- **Bible Canon Comparison Dataset:** https://github.com/ltvspot/bible-canon-comparison-dataset
- **Norse & Greek Mythology Entity Graph:** https://github.com/ltvspot/norse-greek-mythology-entity-graph
- **Read-Only MCP Server & REST API:** https://github.com/ltvspot/library-of-alexandria-mcp
- **Live Open Reference Guides (CC BY 4.0):** [Bible Canon Comparison](https://libraryofalexandria.com/pages/bible-canon-comparison) · [Greek Gods Family Tree](https://libraryofalexandria.com/pages/greek-gods-family-tree) · [Norse Myths in Order](https://libraryofalexandria.com/pages/norse-myths-in-order) · [Free Classics for Libraries](https://libraryofalexandria.com/pages/free-classics-for-libraries) · [Free Classics Reading Lists](https://libraryofalexandria.com/pages/free-classics-reading-list)
