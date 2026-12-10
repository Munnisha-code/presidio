# presidio-anonymizer: Package Summary

## Package structure

`presidio-anonymizer` (v2.2.366, Python `>=3.11,<3.15`) takes text plus detected PII spans (for example from presidio-analyzer) and replaces them using configurable operators. Its only core runtime dependency is `cryptography`. The optional extras are `server` (Flask, gunicorn or waitress) and `ahds` (Azure Health Data Services de-identification).

```
presidio_anonymizer/
├── anonymizer_engine.py          # AnonymizerEngine: main entry point
├── deanonymize_engine.py         # DeanonymizeEngine: reverses reversible ops (e.g. decrypt)
├── batch_anonymizer_engine.py    # Batch variants for lists and dicts
├── batch_deanonymize_engine.py
├── core/
│   ├── engine_base.py            # Shared operator-application logic
│   └── text_replace_builder.py   # Applies replacements to the text by position
├── entities/
│   ├── conflict_resolution_strategy.py   # How overlapping entities are merged
│   ├── invalid_exception.py
│   └── engine/                   # RecognizerResult, OperatorConfig, PIIEntity,
│       │                         # DictRecognizerResult
│       └── result/               # EngineResult, OperatorResult
├── operators/                    # Operator base class plus implementations:
│   │                             # replace, redact, mask, hash, encrypt, decrypt,
│   │                             # keep, deanonymize_keep, custom, ahds_surrogate
│   ├── aes_cipher.py             # AES helper for encrypt/decrypt
│   └── operators_factory.py      # Registers and looks up operators
└── services/
    ├── app_entities_convertor.py # Turns REST JSON payloads into entities
    └── validators.py             # Input validation helpers
```

Other top-level files:
- `app.py`: Flask REST server.
- `Dockerfile*`, `entrypoint.sh`, `logging.ini`: container and deployment files.
- `pyproject.toml`, `uv.lock`: project metadata and dependencies.
- `tests/`: the test suite.

## Tests

The suite has 27 test files:
- **Top level:** engines, batch engines, entities, results, conflict resolution, the README examples, and AHDS.
- `tests/operators/`: one file per operator, plus the operator factory.
- `tests/services/`: the AES cipher and the validators.
- `tests/integration/`: end-to-end anonymize and deanonymize runs.

## Test results

Command: `pytest presidio-anonymizer/tests` (run from `/workspace` with the system Python 3.12.16)

| Result | Count |
| --- | --- |
| Passed | 325 |
| Skipped | 15 |
| Failed | 0 |

Runtime: about 3.5 s.

All 15 skipped tests are in `test_ahds_surrogate.py`. They need the optional AHDS integration:
- 8 skipped because `azure.identity` is not installed (the `ahds` extra is missing).
- 7 skipped because the `AHDS_ENDPOINT` environment variable is not set (they need a live Azure service).

The skips come from the environment, not from failures.

## Notes

- `presidio-anonymizer/venv/` is a Windows-style virtualenv (`Scripts/`, `Lib/`) and can't be used on this Linux host. The tests ran with the system `pytest`, not the uv-managed environment described in `AGENTS.md`.
- No existing source code was modified. The only file written is this summary.
