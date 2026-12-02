# SilkRoute tutorials

These five independent notebooks were updated and validated for **SilkRoute 0.2.0**. Run them in order to move from direct database access to dataset selection, enrichment, Python workflows, and cache/export checks. Each first setup cell reports the validated version, the actual imported version and location, and the run output directory.

| Order | Notebook | Main lesson |
| --- | --- | --- |
| 01 | [Direct database access](01_direct_database_access.ipynb) | Separate UniProtKB, AlphaFold DB, and ChEBI records; native export and identifier checks. |
| 02 | [Search and dataset construction](02_search_and_dataset_construction.ipynb) | UniProt search, pagination, selection, ID mapping, and a separate ChEMBL lookup. |
| 03 | [Cross-database enrichment](03_cross_database_enrichment.ipynb) | AlphaFold, InterPro, and PDB cross-references, returned relationships, failures, and coverage. |
| 04 | [Python workflows and provenance](04_reproducible_workflows_and_provenance.ipynb) | Query-first, query composition, router equivalence, metadata, and checksums. |
| 05 | [Sources, cache, and exports](05_sources_cache_and_exports.ipynb) | A genuinely empty first cache, a repeated cache hit, a batch, and CSV/JSON/Parquet round trips. |

The existing [examples](../examples/) are standalone demonstrations. The [YAML workflow guide](../docs/workflow_yaml.md) and [YAML examples](../examples/workflows/) cover declarative workflows; these five notebooks use direct Python calls and Python request dictionaries. `silkroute workflow` is the CLI path for YAML validation and execution. The notebooks require no files from the former centralized tutorial repository.

## Install from a clone

SilkRoute supports Python **3.11 through 3.14**. From this repository root, use a Python interpreter in that range:

```bash
python -m venv .venv
# Activate .venv for your shell, then:
python -m pip install -e . jupyterlab ipykernel
python -m ipykernel install --user --name silkroute-tutorials --display-name "SilkRoute tutorials"
python -m jupyter lab
```

Select the **SilkRoute tutorials** kernel. The editable install brings in the core dependencies defined in [`pyproject.toml`](../pyproject.toml): Polars, PyArrow, Biopython, Zeep, python-dotenv, PyYAML, Typer, dicttoxml, platformdirs, and Niquests. JupyterLab and ipykernel are notebook tools, outside the core package. No notebook needs the optional GUI extra or API credentials for its selected public sources.

Launch Jupyter from the repository root or `tutorials/`. The notebooks find `pyproject.toml` and the local `silkroute` package, and warn if another package location or version is imported. Each execution writes to a new ignored `tutorials/outputs/<notebook>/<UTC-run-id>/` directory. Shared source caches live under ignored `.cache/silkroute_tutorials/<notebook>/`. Notebook 05 deliberately creates a new isolated AlphaFold cache for every run to demonstrate an uncached fetch followed by a real cache hit. Its two calls must be evaluated from returned `fetched`, `cached`, and `failed` metadata, not from file presence alone.

## API coverage

| Workflow | Notebooks | Public API |
| --- | --- | --- |
| Direct generic retrieval | 01, 02, 05 | `fetch_single()` for AlphaFold, ChEBI, ChEMBL; `fetch_batch()` for AlphaFold |
| UniProt search and parsing | 01–03 | `UniprotInterface.submit_search()`, `parse()` |
| UniProt ID mapping | 02 | `download_batch()` using `UniProtKB_AC-ID` to `UniProtKB` |
| Cross-reference enrichment | 03 | `EndpointSpec`, `CrossRefEnricher.enrich()` |
| Python workflow composition | 04 | `Workflow.query_first()`, `query_composition()`, `run()` |
| Export and round trip | 01, 02, 03, 04, 05 | `export_dataframe()` for acquired tables; notebook-authored summaries as appropriate |
| Process cache registry | 05 | `register_cache()`, `list_caches()` |
| YAML configuration | [Guide](../docs/workflow_yaml.md), [examples](../examples/workflows/) | Configuration validation and `silkroute workflow` CLI |

`UniprotInterface` uses its specialized search and ID-mapping methods; its generic `fetch_single()` path is unsupported. AlphaFold's `fetch_single()` and `fetch_batch()` accept cache, parsing, and response-format options. They do not take an export path. `AlphafoldInterface.save()` is a separate save method; `export_dataframe()` is used here for the acquired Polars tables. UniProt's `submit_stream(download=True)` controls a service request parameter, not a local dataset export.

## Sources, identifiers, and network

| Notebook | Public services and identifiers |
| --- | --- |
| 01 | UniProt accession `P69905`; AlphaFold prediction requested with that accession; ChEBI numeric ID `15377` (canonical `CHEBI:15377`). |
| 02 | UniProt human (`9606`) keyword `KW-0929`, reviewed/unreviewed and 20–200 residue filters; a three-accession UniProt mapping job; a separate ChEMBL Imatinib molecule query. |
| 03 | UniProt accessions `A0A080YUZ6`, `A0A087WXP0`, `A0A087WXX7`, `A0A096LNP1`, with available AlphaFold, InterPro, and PDB references. |
| 04 | UniProt `P49913`, `P59665`, and `P60022` through Python workflows. |
| 05 | AlphaFold prediction metadata for `P69905` and `P68871`; `structures=None` avoids coordinate-file downloads. |

Network access is needed for uncached public API operations. Services may be unavailable, rate limited, or change annotations; the notebooks report current metadata and avoid fixed historical row counts. UniProt search metadata records pages and the reported total where available. A completed HTTP request is not proof that every reference was resolved or every biological relationship verified. The selected examples do not download whole databases or structure collections.

## Data and provenance boundaries

The notebooks preserve accession and query identifiers, native fetch metadata, and source-specific records. A UniProt keyword annotation does not establish experimentally verified antimicrobial activity. AlphaFold prediction IDs, protein accessions, and ChEBI IDs describe different entities. Notebook 03 keeps base proteins, source cross-references, external responses, and verified or undetermined relationships separate; one-to-many relationships remain visible.

`export_dataframe()` writes nested list/struct values as JSON text in CSV cells; CSV readers see strings. JSON and Parquet retain nested values. Each notebook reopens key exports and checks row counts and identifiers. SilkRoute's returned fetch metadata is saved with the run. Notebook-authored manifests and checksum indexes combine multiple calls for teaching; they are **not** native SilkRoute provenance sidecars. Native YAML workflow runs have their own metadata and provenance outputs as documented in the [workflow guide](../docs/workflow_yaml.md).

Generated biological records and reports remain ignored by Git. SilkRoute's software license does not grant redistribution rights for external biological data; check each source's terms before sharing tables.
