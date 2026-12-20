# CyberSentinel AI

**CyberSentinel AI** is a portfolio project that demonstrates an AI-assisted Security Operations Center (SOC) workflow built with n8n, PostgreSQL, Docker, and Google Gemini.

The project automates security-event ingestion, basic correlation for repeated failed logins, alert creation, incident management, and AI-assisted alert analysis. It is a learning and demonstration project, not a production-grade security platform.

## Architecture

```text
Security event
     |
     v
01 - SOC Event Ingestion (n8n)
     |
     +--> Validate and normalize event
     |
     +--> Store event in PostgreSQL
     |
     +--> Correlate failed logins by source IP
     |
     +--> Detect threshold reached
              |
              v
       Check for existing OPEN alert
              |
       New alert only
              |
              v
       Store security alert
              |
              v
03 - SOC AI Alert Analysis (n8n)
              |
              v
       Google Gemini analysis
              |
              v
       Validate AI response
              |
              v
       Store analysis in PostgreSQL


02 - SOC Incident Management (n8n)
     |
     +--> Validate incident status
     +--> Update alert status
     +--> Generate SOC summary
```

## Workflows

### 01 - SOC Event Ingestion

- Receives security events through an n8n production webhook.
- Validates and normalizes incoming event data.
- Stores events in the `security_events` data table.
- Correlates failed login events by source IP over a five-minute window.
- Uses a configurable threshold to identify possible brute-force activity.
- Creates a `HIGH` security alert when the threshold is reached.
- Checks for an existing open alert to avoid duplicate alert creation.
- Calls Workflow 03 for new alerts.

### 02 - SOC Incident Management

- Accepts an alert ID and a requested incident status.
- Validates supported statuses (`OPEN`, `INVESTIGATING`, `RESOLVED`).
- Updates the alert status in PostgreSQL.
- Generates a SOC summary of stored alerts.

### 03 - SOC AI Alert Analysis

- Receives a newly created alert from Workflow 01.
- Validates the alert input.
- Sends alert context to Google Gemini.
- Parses and validates the structured AI response.
- Stores the analysis in PostgreSQL, linked to the original alert.
- Keeps human review required; it does not automatically execute response actions.

## Technology stack

- **n8n** - workflow automation and orchestration
- **PostgreSQL** - security alerts and AI-analysis storage
- **Docker / Docker Compose** - local service deployment
- **Google Gemini** - AI-assisted alert analysis
- **PowerShell** - webhook test-event generation

## Repository structure

```text
CyberSentinelAI/
├── docs/
│   ├── Workflow-01-Technical-Documentation.md
│   ├── Workflow-02-Incident-Management-Documentation.md
│   └── Workflow-03-AI-Alert-Analysis-Documentation.md
├── workflows/
│   ├── (sanitized n8n workflow JSON exports)
├── reports/
│   └── (test evidence and project reports)
├── compose.yml
├── .gitignore
└── README.md
```

## Local environment

The project was developed on Windows using Docker Desktop, n8n, and PostgreSQL.

The local n8n editor is available at:

```text
http://localhost:5678
```

The production webhook used for local testing is:

```text
http://localhost:5678/webhook/soc/events
```

Do not expose this local development endpoint publicly without appropriate authentication, network controls, and security review.

## Validation and test evidence

The project was tested end-to-end with failed-login events.

A confirmed test case used source IP `192.168.1.110`:

- Five failed login events were correlated within the configured five-minute window.
- The brute-force detection condition evaluated to `true`.
- An existing open alert was found (`alert_exists: true`) during the duplicate-check test.
- A separate integrated test confirmed that Workflow 03 invoked Gemini and saved a completed analysis in PostgreSQL for alert ID `15`.
- The AI analysis included a human-review requirement.

See the `docs/` directory for workflow-level technical documentation. Test values are demonstration data, not evidence of a real attack.

## Security notes

**Never commit secrets to GitHub.**

Before pushing this repository:

1. Keep `.env` out of Git.
2. Do not commit API keys, passwords, tokens, private keys, or database credentials.
3. Review exported n8n JSON files for credential data and sensitive values before committing.
4. Use placeholders in example configuration files.
5. Do not publish real security logs, personal data, or sensitive infrastructure details.

The `.gitignore` file excludes common secret and local-environment files, but it does not replace a manual review before publishing.

## Project status

The three workflows have been created. Workflow 01 and Workflow 03 are published in the local n8n instance. End-to-end alert ingestion and AI analysis, brute-force threshold detection, and duplicate-alert checking have been tested.

This repository is intended as a technical portfolio and educational demonstration. Review and adapt all configurations before using the design in a real environment.

## License

No license has been selected yet. Unless a license is added, all rights are reserved by the repository owner by default.
