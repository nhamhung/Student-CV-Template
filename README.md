# Technical Student CV Template

**[Download the latest CV PDF](https://github.com/nhamhung/Student-CV-Template/releases/latest/download/student-cv.pdf)** · [View build runs](https://github.com/nhamhung/Student-CV-Template/actions/workflows/build-pdf.yml)

A RenderCV template for technical students applying to university programmes,
scholarships, internships, or research opportunities. Edit one YAML file to generate
a selectable-text PDF with a centered header, consistent entry headings, and
separate lines for the school and programme.

All names, institutions, achievements, projects, dates, and skills in `cv.yaml`
are fictional examples or placeholders. Replace them before submitting a CV.

## CV standards

1. **Plan first.** Follow the [planning skill](.agents/skills/cv-planning/SKILL.md). Review the source material, propose the changes and publication scope, and wait for the user's approval before execution. Include AGENTS.md and .agents/skills when copying this repository.
2. **Write in English throughout.** Use English for headings, descriptions, event names, award levels, roles and publication details. Translate non-English titles and journal names. Use the applicant’s approved English spelling for names. Write Vietnamese names and places without diacritics, for example Nguyen Duy Anh and Da Nang. Translate descriptive titles and keep official identifiers and URLs intact. Use a verified English title when available, otherwise provide a faithful translation.
3. **Follow the [reference CV](https://github.com/tuanthanhnguyen/CV/blob/main/Nguyen_Tuan_Thanh_CV.yaml).** Start with Engineering Classic, Arial, a centred header, bold institutions and roles, italic programmes, regular locations and right-aligned dates. Keep the 4.15 cm date column as a starting point. Widen it if needed to keep each date range on one line. Keep entries together and headings with their first entry.
4. **Justify every bullet and main description.** Set `design.typography.alignment: justified` for profiles, entry descriptions, summaries and highlights. Align wrapped lines to both margins and let the final line start at the left without stretching it. Keep continuation lines aligned with the first word after the bullet. Keep headings left-aligned, the header centred and dates right-aligned. Check for excessive gaps and awkward hyphenation in the PDF. Rephrase long clauses or shorten link labels to fix them.
5. **Give each entry substance.** Begin **every sentence of every bullet** with an action verb, including education and follow-up sentences. For example, “Designed the circuit. Tested it under three loads.” Move labels and links to the heading or summary. Describe the student's own contribution, method or context and documented result. Include verified scale, grade, selection process, competition level or team ranking where useful. Distinguish personal work from team results and selection from participation. Omit invented duties, metrics and filler. Use the reference for style and depth only.
6. **Separate citations from contributions.** Put the citation in an unbulleted `summary` directly under the co-author heading. Use an English short title linked to an approved source, an italic journal name and concise volume, issue and page details on one line. Use separate bullets for methods, findings and recognition.
7. **Lead with evidence.** Follow [Nguyen Tuan Thanh’s profile](https://github.com/tuanthanhnguyen/CV/blob/main/Nguyen_Tuan_Thanh_CV.yaml). Open with the strongest relevant distinction and academic direction. Connect it to specific work in a concise second sentence. Use a professional third-person tone and omit first-person pronouns.
8. **Order sections for the application.** Follow [Trinh Bui Quang Minh’s layout](https://github.com/minhtbq09/Quang-Minh-CV/blob/main/Trinh_Bui_Quang_Minh_CV.pdf). Use Profile, Education, Technical Projects, Research Experience, Industry Experience, Honours and Awards, Technical Skills, Certifications, Community and Activities, then Additional. Omit unsupported sections. Rank entries by relevance and distinction, using recency to break ties.
9. **Size entries by substance.** Use 1–2 bullets per honour or award and 3–4 per research experience, internship or major project. Cover the problem, personal contribution, methods and outcome. Exclude citations and tool lists from the count. Request missing evidence when a target cannot be met accurately.
10. **Check the PDF before delivery.** Render, inspect every page and verify the longest dates and citations stay on one line. Check italics, alignment, clipping, page breaks, links, English wording and factual accuracy. Shorten copy before reducing type size. For public copies inspect contact details, PDF links and metadata against the approved disclosure plan.

## Quick start

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then:

```bash
git clone https://github.com/nhamhung/Student-CV-Template.git
cd Student-CV-Template
uv sync
uv run rendercv render cv.yaml \
  --output-folder build \
  --dont-generate-markdown \
  --dont-generate-html \
  --dont-generate-png
```

The example PDF is `build/Your_Name_CV.pdf`. After changing `cv.name`, the PDF filename
changes to match the name. Python 3.12 is selected by `.python-version`;
RenderCV 2.8 and its full rendering dependencies are declared in `pyproject.toml`.
The first build may need internet access to download rendering resources.

Without uv, use Python 3.12 or newer:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
rendercv render cv.yaml --output-folder build \
  --dont-generate-markdown --dont-generate-html --dont-generate-png
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell instead.

## Personalize the content

- Set your name, city, and email under `cv`. A phone field is optional.
- Replace the education entry and its academic results.
- Write award titles as **Result, Competition**; use the scholarship's name for scholarships.
- Describe projects using what you built, the tools you used, and the verified result.
- Format activity entries using `position` and `company`; the template displays both in bold.
- List specific languages, instruments, development boards, and software you actually use.
- Delete sections and bullets that do not apply. Do not keep fictional achievements.
- Replace the example project URL with your own link, or remove the link from the summary.

Entries appear in the order they are written. Prefer recent activities first,
while giving your strongest relevant achievements prominence.

## Adjust the layout

Use the [reference YAML](https://github.com/tuanthanhnguyen/CV/blob/main/Nguyen_Tuan_Thanh_CV.yaml) as the baseline. Keep these defaults unless the approved layout requires a change.

- Set Arial body text at 10 pt, the name at 30 pt and section titles at 1.4 em. Use 0.65 em line spacing and 0.5 in vertical and 0.55 in horizontal margins.
- Leave 0.4 cm below the name and contact row, 0.45 cm above section titles and 0.25 cm below. Keep 1 em between entries, 0.1 cm above highlights and 0.12 cm between bullets.
- Use one date format throughout, such as “Aug 2024 – present”. Keep the institution and role bold, the programme italic and the location in regular type. Use a consistent hanging indent for bullets.
- Keep the top note off and avoid page breaks inside entries. Inspect the rendered PDF at full size, especially long bullets and the last entry on each page.

The `design` block controls the appearance:

| Setting | Purpose |
| --- | --- |
| `page` | Margins, paper size, and visibility of the top note |
| `typography` | Font, alignment, line spacing, and font sizes |
| `header.alignment` | Centered name and contact details |
| `section_titles` | Space above and below section headings |
| `sections.space_between_regular_entries` | Space between activities and awards |
| `entries.highlights` | Bullet spacing |
| `templates.education_entry` | Bold school name, italic programme, regular location |
| `templates.experience_entry` | Bold role and organization, regular location |

The default paper size is US Letter. Set `design.page.size: a4` to use A4.
If Arial is unavailable on your machine, choose an installed font or the theme's
default by removing `font_family`.

Entries are kept together with `allow_page_break: false`, which can leave blank
space at the bottom of a page. Shorten long entries or adjust spacing after
reviewing the generated PDF. Content length determines the page count; aim for
readable text rather than shrinking the font to force a page limit.

The education template uses `AREA` directly because this example has no degree.
For a university degree, add a `degree` field and adapt the template to display it.

## Build on GitHub

The Actions workflow builds the PDF on every branch or tag push, including pushes
that only change documentation. It also runs on pull requests that change the CV
or build configuration and can be run manually. Open **Actions → Build CV PDF →
a successful run → Artifacts → student-cv** to download the PDF.

Actions artifacts expire after seven days. The workflow also publishes the PDF
from the current `main` commit as a GitHub Release asset named `student-cv.pdf`.
The download link at the top opens the latest published PDF directly. Generated
PDFs, Typst files under `build/`, and local virtual environments are excluded
from Git.

## Sharing your own copy

This repository starts private. To distribute a reusable template, first replace
any personal content you have added and review the Git history and build artifacts.
If you make a public copy later, GitHub's template-repository setting can let
students create independent copies. Private repository access remains limited
to invited collaborators.

## Origin and license

Adapted from the layout of [the original CV project](https://github.com/tuanthanhnguyen/CV/blob/main/Nguyen_Tuan_Thanh_CV.yaml).
The original personal CV content and Git history are not included.
Rendering is provided by [RenderCV](https://github.com/rendercv/rendercv).

The template files in this repository are available under the [MIT License](LICENSE).
RenderCV and other dependencies retain their own licenses.
