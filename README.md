# Sensor Monitor — Test Sensor Logic

## Purpose
This is a local, simulated validation exercise using fictional practice data. It tests normal readings, empty input, missing values, and values above their configured thresholds. It does not connect to hardware, accounts, production systems, or external services.

## Files
- `practice-data.csv` — supplied 24-record input, preserved as the original working input.
- `data-dictionary.csv` — supplied field descriptions.
- `validation-template.csv` — supplied blank template, retained unchanged.
- `synthetic-test-inputs.csv` — two clearly labeled synthetic edge cases.
- `test_sensor_logic.py` — reproducible Python test and processing script.
- `processed-sensor-data.csv` — working output; original six fields are retained and `logic_result` is added.
- `test-results.csv` — expected/observed results and evidence for four test cases.
- `validation_evidence.txt` — concise execution evidence.

## Tool and setup
Tool: Python 3 (standard library only; no third-party packages required).
Run from this folder:
```bash
python test_sensor_logic.py
```
The script reads `practice-data.csv` and regenerates `processed-sensor-data.csv`, `test-results.csv`, and `validation_evidence.txt`.

## Logic and assumptions
1. A record is `NORMAL` when numeric `value` is less than or equal to `threshold`.
2. A record is `OUT_OF_RANGE` when `value` is greater than `threshold`.
3. A blank `value` or `threshold` is reported as `MISSING_DATA`; it is never silently changed to zero.
4. A blank sample ID is reported as `MISSING_SAMPLE_ID`.
5. An input containing zero records is rejected as `EMPTY_INPUT_REJECTED`.
6. `value` and `threshold` are compared in the same unit. The supplied dictionary does not specify physical units, so no units are invented.
7. This exercise interprets “out of range” as exceeding the row's supplied threshold. It does not define sensor-specific minimum/maximum engineering limits.

## Test summary
- T01 normal supplied sample: 42 <= 60, expected and observed `NORMAL`.
- T02 empty input: expected and observed `EMPTY_INPUT_REJECTED`.
- T03 synthetic blank value: expected and observed `MISSING_DATA`.
- T04 synthetic value 75 > threshold 60: expected and observed `OUT_OF_RANGE`.

## Original-to-output workflow
1. Preserve `practice-data.csv` and `data-dictionary.csv`.
2. Read the original six columns without renaming or deleting fields.
3. Evaluate each supplied row and append `logic_result` in the separate output file.
4. Exercise edge cases using the separate synthetic file/examples; do not alter the supplied 24 records.
5. Record expected result, observed result, pass/fail, and evidence in `test-results.csv`.

## Limitations
- Data is fictional and contains no real sensor measurements.
- No physical units or sensor-specific operating ranges were supplied.
- Empty-input behavior is validated as a zero-record condition in the local test script.
- This is a rule-based simulation, not firmware/hardware verification.
