# Loan Review Automation

Loan Review Automation is a personal engineering project designed for internal use by credit risk analysts who review U.S. public-company borrowers. It prepares annual and quarterly reviews from SEC filings, organizing financial statements, calculating ratios, comparing fiscal periods, and drafting commentary for analyst review. The design goal is to reduce preparation time and labor costs. The repository provides no measured savings or evidence of a bank production deployment.

## The workflow it replaces

I started by pulling filings from SEC EDGAR, entering figures into Excel templates, and writing explanations for changes in revenue, margins, and other credit metrics. Each review repeated the same preparation work and left less time for assessing the borrower.

The tool automates filing retrieval, fiscal-period matching, financial statement mapping, ratio calculations, period comparisons, and first-draft commentary. Analysts review the numbers and sources, resolve gaps in the evidence, and make the credit assessment.

## Data flow

```text
Ticker + fiscal labels, or an existing review request
  → SEC filing metadata and XBRL fiscal contexts verify dates for live requests
  → SEC XBRL facts or a supplied source dataset map to report line items
  → Versioned formulas calculate metrics from adopted facts
  → Optional commentary uses filing excerpts and calculated comparisons
  → Validation records financial checks and outstanding acceptance conditions
  → Local review files, with optional BigQuery publication
```

- **Inputs and periods.** [The formal CLI](scripts/agent_runner.py) routes to [the review workflow](scripts/review_workflow.py). Live SEC runs use [the SEC client](scripts/sec_client.py) to retrieve filing metadata and tagged financial facts. Annual reviews cover four consecutive fiscal years. Quarterly reviews use two year-end dates and two comparable interim dates, with income compared on a year-to-date basis. The request stores actual fiscal dates and the filing cutoff.
- **Numbers and lineage.** [Source mapping](scripts/loan_review_sources.py) selects observations for the requested entity, fiscal period, unit, and definition. [The calculation pipeline](scripts/loan_review_pipeline.py) retains formula versions and input fact IDs. Missing, conflicting, and not-calculable values have explicit statuses and remain visible in the report.
- **Commentary.** [The commentary stage](scripts/formal_commentary.py) can use filing excerpts such as MD&A and debt notes alongside calculated comparisons. [The OpenAI integration](scripts/mda_commentary.py) drafts English explanations for live SEC runs with model commentary enabled. Saved commentary can be used offline, and commentary can be turned off. Financial values come from the source and calculation pipeline. Model explanations require analyst review for accuracy and attribution.
- **Validation.** The [report contract](scripts/loan_review_contract.py) and [acceptance specification](references/loan-review-acceptance-spec-v1.0.md) define the layout, calculations, evidence requirements, and reconciliation checks. A successfully generated review can remain a draft when financial acceptance conditions are open.

## Review files

Each run writes to its own local output directory. The Markdown report, Excel workbook, and HTML dashboard use the same canonical report data. Run timestamps use `America/Chicago`, while SEC fiscal and filing dates retain their source dates.

| File | What it contains and how to use it |
| --- | --- |
| `report.md`, `dashboard.html` | The review tables, commentary, source references, and draft or acceptance status. Open the HTML file locally or start with the Markdown memo. |
| `loan_review.xlsx` | The Excel export, when enabled. Use the Review and Sources sheets to trace values, formulas, and evidence. |
| `review_request.json`, `source_inputs.json` | The fiscal request for SEC and snapshot runs, plus the mapped source inputs and evidence. Check scope, period, accession, and source locator here. |
| `report.json` | Canonical facts, metrics, evidence links, formula inputs, and narrative records. Use this file to trace a delivered value back to its inputs. |
| `commentary.json`, `commentary_inputs.json`, `commentary_validation.json` | The displayed commentary, available generation inputs and filing excerpts, and coverage or failure diagnostics. Input files are written when the corresponding stage has data. |
| `acceptance.json`, `review_findings.md`, `missing_data.csv`, `reconciliations.csv` | Acceptance blockers, missing inputs, unresolved definitions, and reconciliation results. |
| `run_manifest.json`, `delivery.json` | Run status, stages, output paths, and publication or delivery status. |

Start with `acceptance.json` and the findings to identify open issues. For a material figure, follow its fact ID to the original observation or formula inputs, and compare the period, units, and definition with the filing. Review each material commentary claim against its cited passage and confirm that any explanation is fairly attributed. A citation identifies the evidence to inspect. It does not establish that the explanation is correct.

## Quick start

Run from the repository root with Python 3.13 and a POSIX shell. Package installation requires access to a Python package index. The example itself uses a synthetic snapshot and needs no SEC access, OpenAI API key, Google Cloud credentials, or Excel runtime.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install requests openai google-cloud-bigquery google-cloud-storage tzdata

out_dir="$(mktemp -d)/review"
run_status=0
python scripts/agent_runner.py SYNTHETIC-ONLY \
  --source snapshot \
  --request examples/synthetic_review_request.json \
  --source-snapshot examples/synthetic_source_snapshot.json \
  --commentary-mode off --no-excel \
  --output-dir "$out_dir" || run_status=$?
printf 'Exit status: %s\nOutputs: %s\n' "$run_status" "$out_dir"
```

Expect exit status **2** and a draft with `report.md`, `dashboard.html`, `report.json`, and the validation files. The fixture deliberately provides incomplete financial evidence. Exit status **0** means the report met the project's acceptance checks. **1** means execution or requested delivery failed. Use a new or empty output directory for each run. Run `python scripts/agent_runner.py --help` for the CLI options.

## Supported modes and limits

| Mode or integration | Current role |
| --- | --- |
| **Live SEC EDGAR and XBRL** | Supply a ticker with `--source sec --mode annual` or `--mode quarterly` and four labels via `--periods`. You can also reuse a verified `--request`. Set `SEC_USER_AGENT` in the environment with your name and contact email. |
| **Local snapshot or workbook** | Snapshots replay extracted inputs with a matching review request. The optional legacy `.xls` adapter is specific to the supported workpaper layout and feeds the same report contract. See the [workbook integration notes](references/loan-review-report-integration.md). |
| **OpenAI** | Live model commentary requires `OPENAI_API_KEY`. Select `--commentary-mode off` to skip it. Supplied commentary can be rendered offline. See [commentary modes and model configuration](references/formal-commentary.md). |
| **Excel** | Workbook export uses Node and `@oai/artifact-tool`. Configure `REVIEW_NODE` and `REVIEW_NODE_MODULES` if the bundled runtime is unavailable. Use `--no-excel` for a Python-only run. |
| **BigQuery and dbt** | Optional cloud execution stages run-scoped source data and publishes accepted reports after delivery checks. BigQuery can also be selected as an input source. Configure Google Cloud credentials and your own project and dataset, and install the dbt BigQuery adapter for cloud execution. Selected formulas have dbt comparison or migration paths. See the [dbt project](references/dbt/) and [migration status](docs/migration-calculations-dbt/IMPLEMENTATION_STATUS.md). |
| **Looker Studio** | Optional BigQuery-backed delivery. The runner can construct a run-specific link for an accepted, published review when an existing template is configured. Template setup and remote rendering verification are separate steps. See the [Looker Studio workflow](references/looker-visualization.md). |

The formal review workflow is the default. The runner also retains explicit legacy and source-only entry points. Local reports are analyst work products. Report acceptance describes evidence, calculation, and delivery checks within this project. Lending decisions, policy exceptions, and borrower recommendations remain with the analyst and the institution's approval process.
rtual environments, logs and generated reports are excluded from version control. Existing local credentials and external Codex skills are not included in this package.
