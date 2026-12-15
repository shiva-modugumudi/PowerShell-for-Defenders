# Detection Engineering

Document defensive detections and the telemetry needed to support them.

For each detection, include:

1. **Objective** — the behavior or technique being detected.
2. **Data source** — required event logs, providers, and fields.
3. **Logic** — query or analytic, with assumptions stated.
4. **Triage** — investigation steps and useful pivots.
5. **False positives** — expected benign activity and tuning guidance.
6. **Validation** — safe test procedure and expected result.
7. **References** — relevant MITRE ATT&CK techniques and vendor documentation.

Do not describe an alert as production-ready until it has been tested against representative benign and malicious-like lab activity.
