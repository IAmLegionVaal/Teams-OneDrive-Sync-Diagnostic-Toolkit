# OneDrive before/after state comparison

Created by Dewald. Version 0.1.0-beta.1 — beta, offline evidence analysis.

This tool adds a reproducible review of normalized diagnostic evidence. It reads only the file you select, runs deterministic rules, and emits structured JSON. It does not connect to a device or tenant, execute repairs, collect credentials, or transfer data. It uses only the Python standard library; Python 3.11 or later is required.

## Quick start

Run from this directory after reviewing the source:

```console
python analyzer.py fixtures/synthetic.json --as-of 2030-01-01T00:00:00Z
python analyzer.py fixtures/synthetic.json --output review.json
python -m unittest discover -s tests -v
```

The fixture is entirely synthetic. A new output file is written only when requested. Existing output files are refused. Choose an unsynchronized local directory when handling sensitive evidence; the application does not control OS backup or cloud synchronization. No elevation is needed.

## Inputs and results

See [SCHEMA.md](SCHEMA.md) for the exact normalized input contract. Raw vendor exports require deliberate normalization; this is not a raw Graph/Partner Center/log importer. Unknown fields are rejected to prevent accidental use of unrelated records. Missing observations remain unknown. Results use record numbers rather than source identifiers and fixed explanation text.

`--as-of` accepts a timezone-qualified timestamp. `--warning-days` defaults to 30, allowed range 0–3650. Exit 0 means analysis completed, not that the environment is healthy. `--fail-on-findings` returns 1 for warning/high findings. Invalid input or unavailable output returns 2. Unknown findings still require review even if the process exits 0.

## Diagnostic workflow

Collect before/after user-visible symptoms and installation state. Inventory sync roots locally without publishing account names or paths. Verify cloud and local file availability before considering reset or reinstall. In the reconstructed case reinstall resolved observed symptoms; no proven root cause or universal repair is asserted.

## Architecture and operational guidance

- [Architecture](ARCHITECTURE.md): validation, rules and report boundaries.
- [Runbook and troubleshooting](RUNBOOK.md): evidence collection and interpretation.
- [Security](SECURITY.md): least privilege, privacy and reporting.
- [Validation](VALIDATION.md): tested behavior and untested environments.
- [Contributing](CONTRIBUTING.md): changes and synthetic regression cases.

No result establishes a root cause by itself. This beta implements the documented offline rules only; live collection and full product/environment certification are outside this version's scope.

## Detailed operating reference

[Operator guide](OPERATOR-GUIDE.md) includes evidence mappings, complete procedures, parameter and exit-code tables, the rule catalogue, troubleshooting and a real CLI-generated [synthetic result](examples/expected-report.json).
