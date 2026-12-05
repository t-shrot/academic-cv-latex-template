[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![LaTeX](https://img.shields.io/badge/LaTeX-BibLaTeX-blue)
[![Example PDF](https://img.shields.io/badge/Preview-PDF-red)](example.pdf)

# Academic CV — automated LaTeX template

This is a reusable two-file academic CV template. All content is placeholder or fictional demonstration data; it contains no real academic record.

## Getting started

1. Upload cv.tex and references.bib to the same Overleaf project, or put them in the same local folder.
2. Set cv.tex as the main document and use pdfLaTeX. The bibliography uses BibLaTeX with Biber.
3. Edit the PERSONAL SETTINGS at the top of cv.tex. In particular, set the family name, given name and two initial variants for automatic bolding. Replace the example email and ORCID settings.
4. Replace each \placeholder{...} command with your actual information. Repeat or remove items and sections as required by your institution.
5. Replace the six demonstration bibliography entries with your own entries and update or remove the demo citations in the research section. Example titles and venues are placeholders; example dates, page numbers and author names are fictional.
6. Recompile from scratch after changing bibliography settings. Locally run pdfLaTeX, Biber, pdfLaTeX, pdfLaTeX (or use latexmk -pdf cv.tex).

## How the automation works

- Author name: the configured family and given name (or initial) are automatically bolded. Full names give more reliable matching.
- Publication titles: DOI takes precedence over URL. If neither exists, the title is plain text.
- Classification: each entry has one primary type and one status. Extra tags can describe research themes.
- Publication counts: generated from the entries in each category, including forthcoming entries in their assigned category.
- Empty publication sections are hidden. Independent numeric labels J, C, A, U and P identify journal articles, conference papers, accepted papers, under-review manuscripts and presentations.
- Research descriptions can cite publications using their keys; no manual numbering required.
- The date represents compilation, not necessarily the last substantive CV edit.

## Keyword examples

| Publication type | Keywords |
|---|---|
| Published journal article | journal, published |
| Forthcoming journal article | journal, forthcoming |
| Accepted article awaiting final publication details | journal, accepted |
| Journal manuscript under review | journal, underreview |
| Published proceedings paper | conference, published |
| Conference presentation | presentation, presented |

When a manuscript changes status, replace its status keyword and update the relevant fields. Do not leave both old and new status tags. Add optional research tags such as education, optimization, selected, or award. These do not change placement.

## Public and internal versions

The default is \internalcvfalse. Switch to \internalcvtrue to include manuscripts under review and an optional submitted-grants section (if list_of_grants.tex exists).

**Privacy:** The switch controls the generated PDF only. It does not redact the source bibliography, intermediate files, or confidential grant file. Never publish your filled-in source files if they contain private information. Share only the public PDF.

## Expected demonstration output

[View the compiled example CV (PDF)](example.pdf)

Public PDF: two journal articles, one conference paper, one accepted paper, and one presentation.
Internal PDF: the same plus one manuscript under review.
The example bibliography demonstrates DOI syntax in comments rather than inventing a DOI.

Adapt the section structure to your institutional requirements. The template is provided as editable source; the publisher should compile it and review the output before distribution.
