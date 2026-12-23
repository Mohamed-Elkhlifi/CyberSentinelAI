# CyberSentinel AI

**AI-Assisted Security Operations Center (SOC) Automation**

CyberSentinel AI is a cybersecurity portfolio project demonstrating how workflow automation and artificial intelligence can support Security Operations Center (SOC) operations.

Built with **n8n, PostgreSQL, Docker, and Google Gemini**, the platform automates security event ingestion, brute-force detection, alert management, incident tracking, and AI-assisted security analysis.

> **Project purpose:** Educational and portfolio demonstration. This project is not intended to replace an enterprise-grade SIEM or production security platform.

---

## Architecture

```mermaid

flowchart TD
    A[Security Event] --> B[01 - SOC Event Ingestion]
    B --> C[Validate and Normalize Event]
    C --> D[Store Event in n8n Data Table]
    D --> E[Correlate Failed Logins by Source IP]
    E --> F{Threshold Reached?}

    F -->|No| G[No Alert]
    F -->|Yes| H[Check Existing OPEN Alert]
    H --> I{Alert Exists?}

    I -->|Yes| J[Prevent Duplicate]
    I -->|No| K[Store Security Alert in PostgreSQL]

    K --> L[03 - SOC AI Alert Analysis]
    L --> M[Google Gemini]
    M --> N[Validate Structured AI Response]
    N --> O[Store AI Analysis in PostgreSQL]
    O --> P[Send SOC Alert via Telegram]

    Q[Manual Incident Management Trigger] --> R[02 - SOC Incident Management]
    R --> S[Validate Incident Status]
    S --> T[Update Alert Status]
    S --> U[Generate SOC Summary]

```

### Workflow overview

| Workflow | Responsibility |
|---|---|
| 01 - SOC Event Ingestion | Event ingestion, validation, correlation, and alert creation |
| 02 - SOC Incident Management | Incident status validation and management |
| 03 - SOC AI Alert Analysis | AI-assisted security alert investigation |

---

## Key Features

- **Security Event Ingestion:** Receive security events through an n8n webhook.
- **Event Validation:** Validate and normalize incoming security data.
- **Brute-Force Detection:** Identify repeated failed login attempts.
- **Event Correlation:** Group failed login events by source IP within a five-minute window.
- **Alert Deduplication:** Prevent duplicate OPEN alerts for the same detection.
- **Incident Management:** Manage incident lifecycle statuses.
- **AI-Assisted Analysis:** Use Google Gemini to analyze security alerts.
- **Structured AI Output:** Validate and store structured JSON analysis.
- **Human-in-the-Loop:** Require human review before any response action.

---

## Workflows

### 01 - SOC Event Ingestion

The first workflow handles incoming security events and detects suspicious authentication activity.

Main operations:

1. Receive security events through an n8n production webhook.
2. Validate and normalize incoming data.
3. Store events in the n8n Data Table `security_events`.
4. Correlate failed login attempts by source IP.
5. Evaluate the configured detection threshold over five minutes.
6. Generate a HIGH-severity alert when the threshold is reached.
7. Check for an existing OPEN alert to avoid duplicates.
8. Store new alerts in PostgreSQL.
9. Trigger Workflow 03 for AI-assisted analysis.

### 02 - SOC Incident Management

The second workflow manages the incident lifecycle.

Main operations:

- Accept an alert ID and requested incident status.
- Validate supported statuses:
  - `OPEN`
  - `INVESTIGATING`
  - `RESOLVED`
- Reject unsupported status values.
- Update the corresponding alert in PostgreSQL.
- Generate a SOC summary of stored alerts.

### 03 - SOC AI Alert Analysis

The third workflow provides AI-assisted analysis of newly created security alerts.

Main operations:

1. Receive alert information from Workflow 01.
2. Validate the alert input.
3. Prepare the alert context.
4. Send the context to Google Gemini.
5. Parse and validate the structured AI response.
6. Store the analysis in PostgreSQL, linked to the original alert.

The AI analysis includes:

- Risk assessment
- Explanation
- Possible cause
- Recommended actions
- Confidence score
- Human review requirement

**Important:** AI recommendations do not automatically execute security response actions. Human review remains required.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| PostgreSQL | Security alert and AI analysis storage |
| Docker | Containerized infrastructure |
| Docker Compose | Service configuration and deployment |
| Google Gemini | AI-assisted alert analysis |
| PowerShell | Security event generation and webhook testing |
| Git / GitHub | Version control and project hosting |

---

# CyberSentinel AI

**AI-Assisted Security Operations Center (SOC) Automation Platform**

CyberSentinel AI is an educational cybersecurity project designed to demonstrate how security event ingestion, brute-force detection, incident management, AI-assisted alert analysis, and real-time notifications can be integrated into an automated SOC workflow.

The platform uses n8n for workflow orchestration, PostgreSQL for data persistence, Google Gemini for AI-assisted analysis, and Telegram for SOC alert notifications.

## Repository Structure

```text
CyberSentinelAI/
|
|-- docs/
|   |-- Workflow-01-Technical-Documentation.md
|   |-- Workflow-02-Incident-Management-Documentation.md
|   |-- Workflow-03-AI-Alert-Analysis-Documentation.md
|
|-- workflows/
|   |-- 01-SOC-Event-Ingestion.json
|   |-- 02-SOC-Incident-Management.json
|   |-- 03-SOC-AI-Alert-Analysis.json
|
|-- compose.yml
|-- .gitignore
|-- README.md
```

---

## Architecture Overview

The project is organized into three independent workflows:

1. **SOC Event Ingestion:** Receives security events, validates incoming data, stores events, and detects suspicious login activity.
2. **SOC Incident Management:** Handles incident status updates, including investigation and resolution.
3. **AI Alert Analysis:** Uses Google Gemini to analyze detected alerts, stores the analysis in PostgreSQL, and sends notifications through Telegram.

The workflows work together to demonstrate an end-to-end SOC automation process.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Docker | Containerized environment |
| PostgreSQL | Database and analysis persistence |
| Google Gemini | AI-assisted security alert analysis |
| Telegram Bot API | Real-time SOC notifications |
| Git & GitHub | Version control and project hosting |

---

## Local Environment and Installation

### Prerequisites

- Windows, Linux, or macOS
- Docker Desktop or Docker Engine
- Docker Compose
- Git
- Google Gemini API credential configured in n8n
- PostgreSQL credentials configured in n8n
- Telegram Bot credentials configured in n8n

### 1. Clone the repository

```bash
git clone https://github.com/Mohamed-Elkhlifi/CyberSentinelAI.git
cd CyberSentinelAI
```

### 2. Configure environment variables

Create a local `.env` file in the project root.

Configure the variables required by `compose.yml`:

```env
POSTGRES_USER=your_database_user
POSTGRES_PASSWORD=your_database_password
POSTGRES_DB=your_database_name
N8N_ENCRYPTION_KEY=your_secure_encryption_key
```

Use strong local credentials and keep this file private.

### 3. Start the services

```bash
docker compose up -d
```

### 4. Access n8n

Open:

```text
http://localhost:5678
```

Import the three workflow JSON files from the `workflows/` directory.

Configure the required credentials:

- PostgreSQL
- Google Gemini
- Telegram Bot

Replace environment-specific values, including the Telegram Chat ID placeholder, with your own configuration.

Verify the PostgreSQL connection and Telegram notification settings before executing the workflows.

> The workflow exports are provided as project templates. Credentials and environment-specific settings must be configured separately.

---

## Validation and Test Evidence

The project was tested using generated failed-login events and synthetic demonstration data.

### Confirmed test scenario

A demonstration test used the source IP `192.168.1.110`.

| Test | Expected / Observed Result |
|---|---|
| Five failed logins within five minutes | Threshold reached |
| Brute-force detection | `true` |
| Existing OPEN alert check | `alert_exists: true` |
| AI analysis invocation | Successful |
| Gemini structured analysis | Successfully processed |
| PostgreSQL analysis storage | `COMPLETED` |
| Human review requirement | `true` |
| Telegram SOC notification | Successfully delivered |

An integrated test also confirmed that Workflow 03 generated and stored an AI analysis linked to alert ID `15`.

A subsequent test confirmed that the sanitized Workflow 03 export could execute successfully with its configured credentials and notification settings.

These tests use synthetic demonstration data and do not represent a real security incident.

For detailed technical information, see the documentation in the `docs/` directory.

---

## Security Considerations

Security is an important part of this project.

- Never commit `.env` files or credentials to GitHub.
- Store Google Gemini API credentials in n8n credentials.
- Store PostgreSQL credentials securely in n8n.
- Store Telegram Bot credentials in n8n credentials.
- Never hardcode API keys, passwords, or bot tokens in workflow exports.
- Review exported workflow JSON files before publishing.
- Avoid publishing real security logs, personal information, or sensitive infrastructure details.
- Use appropriate authentication and network controls before exposing any service publicly.
- Require human review before executing security response actions.

The `.gitignore` file excludes common secret and local-environment files. However, manual security review remains necessary.

---

## Project Status

**Current implementation:**

- [x] Docker and PostgreSQL environment configured.
- [x] Workflow 01 - SOC Event Ingestion.
- [x] Workflow 02 - SOC Incident Management.
- [x] Workflow 03 - SOC AI Alert Analysis.
- [x] Brute-force detection testing.
- [x] Duplicate alert detection testing.
- [x] Google Gemini integration.
- [x] AI analysis storage in PostgreSQL.
- [x] Telegram SOC alert notifications.
- [x] Integrated workflow testing.
- [x] Workflow technical documentation.
- [x] GitHub repository publication.

The project demonstrates an end-to-end SOC automation scenario combining security event processing, detection logic, incident management, AI-assisted analysis, database persistence, and real-time notifications.

---

## Future Improvements

Potential extensions include:

- Add a security monitoring dashboard.
- Integrate additional security event sources.
- Add more detection rules and correlation scenarios.
- Improve alert prioritization.
- Introduce automated reporting.
- Add more comprehensive integration tests.
- Implement role-based access control for incident management.

---

## Author

**Mohamed El Khlifi**

Cybersecurity | IT Engineering | Workflow Automation | Artificial Intelligence

GitHub: [Mohamed-Elkhlifi](https://github.com/Mohamed-Elkhlifi)

---

## License

No license has been selected yet. All rights are reserved by the repository owner unless a license is added.