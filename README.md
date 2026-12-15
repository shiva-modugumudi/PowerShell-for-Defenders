# PowerShell for Cyber Defenders

**Learn. Detect. Investigate. Defend.**

A practical, blue-team-focused collection of PowerShell scripts, investigation workflows, and detection ideas for SOC analysts, incident responders, and security engineers.

> The goal is to make PowerShell useful for everyday defensive work: collecting evidence, investigating suspicious activity, validating security controls, and supporting repeatable incident response.

## What you'll find here

| Area | Focus |
|---|---|
| [Scripts](scripts/) | Reusable defensive PowerShell utilities |
| [Detection Engineering](detections/) | Detection logic, telemetry requirements, and tuning notes |
| [Labs](labs/) | Hands-on exercises for learning and validation |
| [Documentation](docs/) | Usage notes, investigation workflows, and references |

## Learning roadmap

1. **PowerShell fundamentals** — objects, pipelines, variables, functions, and error handling.
2. **Windows visibility** — processes, services, scheduled tasks, users, and event logs.
3. **Threat investigation** — suspicious PowerShell, persistence clues, and endpoint triage.
4. **Detection engineering** — translate attacker behaviors into observable signals and testable detections.
5. **Automation** — build repeatable collection and reporting workflows.

## Quick start

Use a current, supported version of PowerShell. Clone the repository:

```powershell
git clone https://github.com/shiva-modugumudi/PowerShell-for-Defenders.git
Set-Location PowerShell-for-Defenders
```

Inspect a script before running it. Run only in an environment where you have authorization, and use a test machine or lab for exercises.

## Repository structure

```text
.
├── scripts/       # Defensive PowerShell utilities
├── detections/    # Detection concepts and validation notes
├── labs/          # Guided, hands-on exercises
├── docs/          # Supporting documentation
└── README.md
```

## Safe-use principles

- Use these materials only on systems you own or are explicitly authorized to assess.
- Prefer read-only collection during initial triage.
- Do not paste credentials, tokens, personal data, or production log contents into public issues.
- Validate scripts in a disposable lab before operational use.
- Treat detection examples as starting points; tune them to your environment and telemetry.

## Contributions

Issues and pull requests are welcome. Please include the PowerShell version, Windows version, expected behavior, actual behavior, and sanitized sample output when reporting a problem.

## Author

**Siva Modugumudi**  
Cybersecurity | SOC Operations | Incident Response | Threat Hunting | Detection Engineering

GitHub: [@shiva-modugumudi](https://github.com/shiva-modugumudi)

---

*Built for defenders who want to understand the signal behind the alert.*
