# CyberSentinel AI

## Workflow 01 – SOC Event Ingestion

**Technical Documentation**



Version: 1.0  

Date: 09 December 2026  

Status: Functionally tested



\---



## 1. Overview



The SOC Event Ingestion workflow is responsible for receiving, validating, processing and analyzing security events.



Its primary objective is to identify suspicious authentication activity, particularly brute-force attacks, and generate security alerts while preventing duplicate open alerts.



## 2. Objectives



\- Receive security events through an HTTP Webhook.

\- Validate incoming event data.

\- Normalize security event information.

\- Store valid events in the database.

\- Detect multiple failed login attempts.

\- Identify potential brute-force attacks.

\- Generate high-severity security alerts.

\- Prevent duplicate open alerts for the same source IP and event type.



## 3. Architecture



The workflow follows this processing pipeline:



```text

HTTP Webhook

&#x20;    |

&#x20;    v

IF - Data Validation

&#x20;    |

&#x20;    +---- FALSE ---> Build Validation Error

&#x20;    |

&#x20;    +---- TRUE ----> Edit Fields

&#x20;                          |

&#x20;                          v

&#x20;                 Insert Security Event

&#x20;                          |

&#x20;                          v

&#x20;                      Get row(s)

&#x20;                          |

&#x20;                          v

&#x20;                  Correlation Engine

&#x20;                          |

&#x20;                          v

&#x20;               IF - Brute Force Detected

&#x20;                          |

&#x20;                          +---- TRUE

&#x20;                          |      |

&#x20;                          |      v

&#x20;                          |  Build Security Alert

&#x20;                          |      |

&#x20;                          |      v

&#x20;                          |  Check Existing Open Alert

&#x20;                          |      |

&#x20;                          |      v

&#x20;                          |  IF - Alert Already Exists

&#x20;                          |      |

&#x20;                          |      +---- TRUE ---> Stop

&#x20;                          |      |

&#x20;                          |      +---- FALSE --> Store Security Alert

&#x20;                          |

&#x20;                          +---- FALSE ---> Stop

```



## 4. Components Description



| Component | Responsibility |

|---|---|

| Webhook | Receives HTTP POST security events. |

| IF – Data Validation | Checks required event fields. |

| Build Validation Error | Creates rejection information for invalid events. |

| Edit Fields | Normalizes incoming event data. |

| Data Table – Insert Row | Stores valid events in `security\_events`. |

| Get row(s) | Retrieves failed login events for correlation. |

| Correlation Engine | Analyzes failed logins within a time window. |

| IF – Brute Force Detected | Determines whether the threshold is reached. |

| Build Security Alert | Constructs the security alert. |

| Check Existing Open Alert | Checks for an existing OPEN alert. |

| IF – Alert Already Exists | Prevents duplicate alert creation. |

| Store Security Alert | Inserts a new alert into PostgreSQL. |



## 5. Event Validation



The workflow validates the following fields:



\- `event\_type`: must not be empty.

\- `source\_ip`: must not be empty.

\- `username`: must not be empty.

\- `attempts`: must be greater than zero.



Invalid events are rejected and routed to the validation error branch.



Example rejection:



```json

{

&#x20; "validation\_status": "REJECTED",

&#x20; "severity": "LOW",

&#x20; "error\_type": "INVALID\_EVENT",

&#x20; "error\_message": "Event failed data validation"

}

```



## 6. Brute Force Detection Logic



The Correlation Engine analyzes authentication events using these parameters:



| Parameter | Value |

|---|---|

| Event type | failed\_login |

| Event status | failed |

| Time window | 5 minutes |

| Detection threshold | 5 events |

| Correlation key | source\_ip |



The engine counts matching failed login events from the same source IP within the last five minutes.



When the number of matching events reaches or exceeds five, a brute-force alert is generated.



## 7. Security Alert Management



When brute-force activity is detected, the workflow constructs an alert containing:



\- Alert name

\- Severity

\- Event type

\- Source IP

\- Total failed logins

\- Detection threshold

\- Time window

\- Description

\- Alert status



Default alert properties:



```json

{

&#x20; "alert\_name": "Brute Force Attack Detected",

&#x20; "severity": "HIGH",

&#x20; "event\_type": "failed\_login",

&#x20; "threshold": 5,

&#x20; "window\_minutes": 5,

&#x20; "status": "OPEN"

}

```



## 8. Alert Deduplication



Before inserting a new alert, the workflow checks PostgreSQL for an existing alert matching:



\- Same `source\_ip`

\- Same `event\_type`

\- Status = `OPEN`



If an existing alert is found, the workflow stops the insertion.



Otherwise, the new alert is inserted into `security\_alerts`.



This mechanism prevents multiple open alerts from being created for the same source IP and event type.



## 9. Database Design



### Table: security\_events



Stores incoming validated security events.



Main fields:



\- `id`

\- `event\_type`

\- `source\_ip`

\- `username`

\- `status`

\- `timestamp`

\- `attempts`

\- `createdAt`

\- `updatedAt`



### Table: security\_alerts



Stores detected security alerts.



Main fields:



\- `id`

\- `alert\_name`

\- `severity`

\- `event\_type`

\- `source\_ip`

\- `total\_failed\_logins`

\- `threshold`

\- `window\_minutes`

\- `description`

\- `status`

\- `created\_at`



## 10. Functional Testing



The following tests were executed:



| Test | Input / Scenario | Expected Result | Actual Result |

|---|---|---|---|

| T01 | Valid event | Accepted | PASS |

| T02 | attempts = 0 | Rejected | PASS |

| T03 | Missing source\_ip | Rejected | PASS |

| T04 | Valid event storage | Inserted into database | PASS |

| T05 | Five failed logins | Brute force detected | PASS |

| T06 | Existing open alert | Duplicate blocked | PASS |

| T07 | Duplicate alert insertion | Store node skipped | PASS |



### Evidence – Brute Force Detection



Test source IP: `192.168.1.90`



Observed result:



```json

{

&#x20; "source\_ip": "192.168.1.90",

&#x20; "window\_minutes": 5,

&#x20; "total\_failed\_logins": 10,

&#x20; "threshold": 5,

&#x20; "brute\_force\_detected": true

}

```



Ten events were counted because the PowerShell test script was executed twice, sending five events per execution.



### Evidence – Alert Deduplication



Observed result:



```json

{

&#x20; "alert\_exists": true,

&#x20; "source\_ip": "192.168.1.90",

&#x20; "status": "OPEN"

}

```



The IF node routed the event through the TRUE branch, and the Store Security Alert node was not executed.



## 11. Current Limitations and Future Improvements



The following improvements are planned:



\- Implement parameterized SQL queries.

\- Improve database indexing and query performance.

\- Add additional detection rules.

\- Integrate AI-assisted security event analysis.

\- Implement automated notifications.

\- Add structured logging and monitoring.

\- Expand functional and security testing.



## 12. Conclusion



Workflow 01 provides the core event ingestion and brute-force detection capabilities of CyberSentinel AI.



It successfully receives security events, validates incoming data, stores valid events, detects suspicious authentication activity and prevents duplicate open alerts.



This workflow establishes the foundation for the incident management and AI-assisted analysis components of the CyberSentinel AI project.


