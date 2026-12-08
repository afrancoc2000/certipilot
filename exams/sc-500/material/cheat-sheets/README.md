# SC-500 Revision Assets

Original, mechanism-first review material following the AZ-305 asset formats,
not its curriculum. Sources were checked on **2026-12-07** against the
[SC-500 outline](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/sc-500).
See [exam.md](../../exam.md) and [blueprint.json](../../blueprint.json) for
the authoritative-source list and complete objective inventory.

## Exam-day cheat sheet

- [Markdown source](EXAM-DAY-CHEAT-SHEET.md)
- [Browser/print HTML](EXAM-DAY-CHEAT-SHEET.html)
- [Portrait A4 PDF](EXAM-DAY-CHEAT-SHEET.pdf)

The cheat sheet explains control boundaries, causal failure modes, and
cross-domain distractors. Its last section links the first-party sources.
It is a revision aid, not a claim of complete preparation or learned coverage.

The [official-course companion](../course/README.md) adds a 12-path crosswalk,
original summaries, four overview diagrams, official diagram and
knowledge-check links, and 12 original practice questions with separate
rationales. Selected course mechanisms are incorporated in these revision aids.
Course-versus-product discrepancies are recorded rather than silently copied.
For objective-by-objective diagrams beyond the compact four-map overview, use
the [full local visual atlas](../course/VISUAL-COVERAGE.html) and
[87 reusable objective SVGs](../course/diagrams/README.md). Their exact mappings
cover all 118 catalog subskills; these condensed sheets remain selective.

The atlas review is reflected in the sheets: authentication strength versus
passwordless sign-in, vault purge scope, SAS policy limits, SQL masking and
auditing boundaries, malware-result handling, VM scanning prerequisites,
Basic log query periods, and DCR/DCE ingestion endpoints. See the
[course cautions](../course/README.md#course-versus-product-cautions) for
course-versus-product differences, not an outdated course rule.

## Landscape A4 one-pagers

| Sheet | Browser / editable source | Printable PDF |
| --- | --- | --- |
| D1 - Identity, access, and governance | [HTML](one-pagers/d1-identity-access-governance.html) | [PDF](one-pagers/d1-identity-access-governance.pdf) |
| D2 - Storage, databases, and networking | [HTML](one-pagers/d2-storage-databases-networking.html) | [PDF](one-pagers/d2-storage-databases-networking.pdf) |
| D3 - Compute and AI security | [HTML](one-pagers/d3-compute-ai-security.html) | [PDF](one-pagers/d3-compute-ai-security.pdf) |
| D4 - Security posture and monitoring | [HTML](one-pagers/d4-security-posture-monitoring.html) | [PDF](one-pagers/d4-security-posture-monitoring.pdf) |
| Cross-domain decision locks | [HTML](one-pagers/extras-cross-domain-decisions.html) | [PDF](one-pagers/extras-cross-domain-decisions.pdf) |

The supplemental sheet is not a fifth domain. Unlike AZ-305's existing
`extras-missing-topics` name, its name does not imply the exam catalog omits
official scope. Every sheet includes a root question, causal distinctions,
common failure modes, sources, and a verification date.

## Updating and printing

Edit the cheat sheet's Markdown source and the one-pagers' HTML sources.
Keep sources/dates current and do not infer general availability from inclusion
in the exam outline. The current Conditional Access source labels agent
targeting preview. Sentinel connector Logic App playbooks and Defender generated
playbooks are different families; verify their authorization requirements.
No AZ-305 questions, learner records, third-party captures, or borrowed images
are included.

To regenerate the cheat sheet HTML, run this from the repository root with
Python's `Markdown` package available:

```powershell
$dir = Join-Path (Get-Location) 'exams\sc-500\material\cheat-sheets'
$body = python -m markdown -x fenced_code "$dir\EXAM-DAY-CHEAT-SHEET.md"
if ($LASTEXITCODE -ne 0) { throw 'Markdown conversion failed' }
$head = '<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><title>SC-500 Exam-Day Cheat Sheet</title><link rel="stylesheet" href="pdf/cheat-sheet.css"></head><body>'
$html = $head + ($body -join "`n") + '</body></html>'
[System.IO.File]::WriteAllText("$dir\EXAM-DAY-CHEAT-SHEET.html", $html, [System.Text.UTF8Encoding]::new($false))
```

Open an HTML file in a Chromium-based browser and print to PDF:

- Paper: **A4**, scale **100%**, background graphics **on**, browser
  headers/footers **off**. Allow the stylesheet's page margins.
- Cheat sheet: **portrait**, styled by [cheat-sheet.css](pdf/cheat-sheet.css).
- One-pagers: **landscape**, styled by [onepager.css](one-pagers/onepager.css).
  Each domain and the supplemental sheet should produce exactly one page.

The supplied PDFs were rendered with these CSS page settings. After edits,
recheck page count, legibility, clipping, and that source links still work.
Keep PDFs alongside their corresponding source files. Personal study evidence
remains separate under the ignored exam assets folder.
