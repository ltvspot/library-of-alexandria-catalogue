---
license: cc-by-4.0
language:
- en
- fr
- ru
- es
- it
- pl
- de
- cs
- ja
pretty_name: Library of Alexandria Catalogue (live editions)
size_categories:
- 1K<n<10K
task_categories:
- text-retrieval
tags:
- books
- library
- catalogue
- classics
- metadata
- multilingual
- open-data
configs:
- config_name: default
  data_files: data.csv
---

# Library of Alexandria Catalogue: live editions (open dataset, 8 December 2026)

Library of Alexandria: 200,000+ classic books to read and listen to, in 25 languages, with a free preview of every book and a free trial.

This open dataset is the catalogue of the 3,739 Library of Alexandria editions whose pages are live as of 8 December 2026. It holds **metadata only**: one row per edition with its identifier, title, author, language and the links to its pages. It contains no book text.

## Contents

| | |
|---|---|
| Records | 3,739 editions (3,739 distinct `id` values, no duplicates) |
| Languages | English 3,699 · French 12 · Russian 9 · Spanish (Latin America, `es-419`) 7 · Italian 4 · Polish 4 · German 2 · Czech 1 · Japanese 1 |
| Free PDF/EPUB page present | 1,173 records |
| Subject library present | 180 records (Scriptures Beyond the Bible 139, Mythology 41) |
| Authors listed | 3,313 records (426 blank where the edition lists none) |
| Snapshot date | 8 December 2026 |

The file grows as more edition pages go live.

## Files

| File | Format | Notes |
|---|---|---|
| `data.csv` | CSV, UTF-8, header row | One row per edition |
| `data.json` | JSON, UTF-8 | Same 3,739 records under `records`, plus `name`, `version`, `license`, `publisher`, `url`, `description`, `fields` and `count` |
| `CITATION.cff` | Citation File Format 1.2 | Machine-readable citation |
| `LICENSE` | Text | CC BY 4.0 notice |

## Column dictionary

| Column | Type | Description | Filled |
|---|---|---|---|
| `id` | string | Library of Alexandria edition identifier (unique) | 3,739 / 3,739 |
| `title` | string | Title of the edition | 3,739 / 3,739 |
| `author` | string | Author; blank when the edition lists none | 3,313 / 3,739 |
| `language` | string | Language/locale code of the edition (BCP 47, e.g. `en`, `fr`, `es-419`) | 3,739 / 3,739 |
| `read_free_url` | URL | Edition page: read free online from the title page to the end of chapter 1 | 3,739 / 3,739 |
| `free_pdf_epub_url` | URL | Free PDF/EPUB page, where one exists | 1,173 / 3,739 |
| `subject_library_url` | URL | Subject library page the edition belongs to, where it has one | 180 / 3,739 |

## Intended uses

Reading lists, course packs, library discovery layers, OPDS and catalogue integration, and research on language coverage of the classics. The matching free tools for developers and libraries are on the pages below.

## Licence

The metadata in this dataset is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "The Library of Alexandria" and link https://libraryofalexandria.com.

## Citation

> The Library of Alexandria (2026). *Library of Alexandria Catalogue: live editions (December 2026)* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24979992

```bibtex
@dataset{loa_catalogue_live_2026,
  author    = {{The Library of Alexandria}},
  title     = {Library of Alexandria Catalogue: live editions (December 2026)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24979992},
  url       = {https://doi.org/10.5281/zenodo.24979992}
}
```

## Links

- For librarians: https://libraryofalexandria.com/pages/for-librarians
- For developers (free REST API and MCP server): https://libraryofalexandria.com/pages/developers

## Published copies

- Zenodo: https://zenodo.org/records/24979992 (DOI 10.5281/zenodo.24979992)
- Hugging Face: https://huggingface.co/datasets/loa-press/library-of-alexandria-catalogue
