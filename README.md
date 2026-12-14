<p align="center">
  <img src="assets/banner.svg" alt="Post Quantum Certificate Migration Auditor banner" width="1280">
</p>

<h1 align="center">Post Quantum Certificate Migration Auditor</h1>

<p align="center"><strong>Audit declared certificate estates for post-quantum migration: algorithm inventory, hybrid certificates, chain size, HSM support and renewal automation. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Certificates issued today must survive quantum tomorrow. This tool turns a declared certificate posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: quantum cryptography.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 post_quantum_certificate_migration_auditor.py examples/sample-hardened.json
python3 post_quantum_certificate_migration_auditor.py examples/sample-exposed.json --format json
python3 post_quantum_certificate_migration_auditor.py examples/sample-critical.json --format csv --output report.csv
python3 post_quantum_certificate_migration_auditor.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "certificates": [
    {"id": "certificate-1", "criticality": "critical",
     "algorithm_inventory_complete": true, "hybrid_or_pqc_plan": false}
  ]
}
```

Each certificate declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `algorithm_inventory_complete` | critical | 20 | Algorithm inventory incomplete |
| `hybrid_or_pqc_plan` | critical | 18 | No hybrid or PQC plan |
| `chain_size_tested` | high | 12 | Larger PQC chain size not tested |
| `hsm_pqc_support` | high | 14 | HSM lacks PQC support |
| `automation_renewal` | high | 12 | Renewal is not automated |
| `crypto_agility_tested` | medium | 10 | Crypto agility not tested |
| `long_lived_certs_prioritised` | medium | 8 | Long-lived certificates not prioritised |
| `client_compatibility_checked` | low | 6 | Client compatibility not checked |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
