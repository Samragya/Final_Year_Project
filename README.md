# Cowrie-Based Honeypot Attack Monitoring and MITRE ATT&CK Analysis

## 1. Project Overview

This project develops a Cowrie-based honeypot system for monitoring
controlled SSH activity and analysing captured events. Cowrie runs on an
Ubuntu Server virtual machine and records attacker interactions in JSON
logs. A Python application running on the Windows host collects the
logs, validates and normalizes events, correlates activity by Cowrie
session ID, applies rule-based behavioural categories, and maps
supported findings to MITRE ATT&CK techniques. Structured results are
stored in SQLite and displayed through a local Flask dashboard.

## 2. Project Scope

### Included

-   Cowrie deployment and configuration on Ubuntu Server.
-   Kali Linux as the controlled attacker/testing machine.
-   Isolated VMware Host-only attack network.
-   Automated retrieval of Cowrie JSON logs to the Windows host.
-   Python JSON parsing, validation and normalization.
-   Session correlation using Cowrie session identifiers.
-   Explainable rule-based behavioural classification.
-   Evidence-supported MITRE ATT&CK mapping.
-   SQLite storage.
-   Flask dashboard for events, sessions and analysis results.
-   Controlled testing and evaluation.

### Excluded from the core project

-   AI, machine learning and LLM-based analysis.
-   Building a honeypot from scratch.
-   Modifying Cowrie's internal deception engine.
-   Public Internet deployment.
-   Monitoring protocols beyond the approved test scope.
-   Elasticsearch, Logstash, Filebeat, Kibana, Kafka and cloud analytics
    platforms.

SSH is the primary protocol for testing. Cowrie supports Telnet, but
Telnet remains outside the core test scope unless approved by the
supervisor.

## 3. Network Architecture

The laboratory uses two separate VMware Host-only networks. VMnet2
carries attack traffic between Kali and Cowrie. VMnet3 provides a
restricted management path for Windows to retrieve Cowrie logs from
Ubuntu.

### 3.1 Network addressing

  Machine / interface           Network   Example IP address
  ----------------------------- --------- --------------------
  Kali Linux VM                 VMnet2    `192.168.56.10/24`
  Ubuntu attack interface       VMnet2    `192.168.56.20/24`
  Ubuntu management interface   VMnet3    `192.168.57.20/24`
  Windows host adapter          VMnet3    `192.168.57.1/24`

These addresses are proposed examples and must be checked against the
VMware Virtual Network Editor before configuration.

### 3.2 Network roles

  -----------------------------------------------------------------------
  Network                 Purpose                 Connected systems
  ----------------------- ----------------------- -----------------------
  VMnet2 -- Host-only     Isolated SSH attack and Kali Linux and Ubuntu
                          testing traffic         attack interface

  VMnet3 -- Host-only     Restricted management   Windows host and Ubuntu
                          and log retrieval       management interface

  VMnet8 -- NAT           Temporary package       Enabled only during
                          downloads and           controlled setup or
                          operating-system        maintenance
                          updates, if required    
  -----------------------------------------------------------------------

The Windows host is not connected to VMnet2 in this design. Ubuntu uses
two network interfaces but must not route traffic between VMnet2 and
VMnet3. IP forwarding should remain disabled. The management-side
SSH/SFTP service should accept connections only from the Windows
management address.

Disconnect the temporary NAT adapter before attack scenarios. Bridged
networking is not used.

### 3.3 Network data flow

1.  Kali sends controlled SSH test traffic to Cowrie at `192.168.56.20`
    through VMnet2.
2.  Cowrie records connection, authentication, command and session
    events in its JSON log.
3.  The Ubuntu management interface makes the log available through a
    restricted SSH/SFTP service on VMnet3.
4.  The Windows Python collector connects to Ubuntu and retrieves newly
    appended log data.
5.  The Python processing pipeline analyses the retrieved events.
6.  SQLite stores the structured results on Windows.
7.  Flask reads the database and presents the local dashboard at
    `http://127.0.0.1:5000`.

## 4. System Data Flow

``` text
KALI LINUX VM
192.168.56.10
      |
      | Controlled SSH tests
      v
VMnet2 - Host-only Attack Network
      |
      v
UBUNTU SERVER VM
Attack IP: 192.168.56.20
Management IP: 192.168.57.20
      |
      v
COWRIE HONEYPOT
      |
      | JSON event logging
      v
cowrie.json
      |
      | Restricted SFTP access over VMnet3
      v
WINDOWS HOST
192.168.57.1
      |
      v
Python SFTP Collector
      |
      v
JSON Parser and Normalizer
      |
      v
Session Correlation
      |
      v
Rule-Based Behavioural Analysis
      |
      v
MITRE ATT&CK Evidence Mapping
      |
      v
SQLite Database
      |
      v
Flask Web Application
      |
      v
Local Dashboard
127.0.0.1:5000
```

## 5. Automated SFTP Log Collection

The Windows host runs a Python collector that periodically connects to
Ubuntu over SFTP. The collector uses a pull-based process: Windows
initiates the connection and checks for new log data.

A configurable polling interval, such as two seconds, can be used during
initial testing. The interval is not a guarantee of end-to-end detection
latency.

The collector should:

-   Authenticate using SSH keys.
-   Verify the Ubuntu SSH host key.
-   Use a dedicated account with read-only access to the Cowrie log.
-   Track the last successfully processed byte offset.
-   Retrieve only newly appended data.
-   Process complete newline-delimited JSON records.
-   Retain an incomplete final line until the next poll.
-   Save checkpoints only after records are safely stored in SQLite.
-   Handle connection failures and resume from the last valid
    checkpoint.
-   Detect log rotation, truncation and file replacement.
-   Prevent duplicate event insertion.

Paramiko may be used as the Python SSH/SFTP library. It is an
implementation dependency for the collector, not a separate project
feature or research objective. The overall project scope remains
Python-based Cowrie log processing and analysis.

## 6. Python Processing Components

  Component                   Responsibility
  --------------------------- -----------------------------------------------------
  `main.py`                   Coordinates the collection and analysis workflow
  `sftp_collector.py`         Retrieves new Cowrie log data from Ubuntu
  `log_parser.py`             Parses, validates and normalizes JSON records
  `session_correlator.py`     Groups events by Cowrie session ID
  `behavioural_analyzer.py`   Applies predefined behavioural rules
  `mitre_mapper.py`           Maps supported findings to MITRE ATT&CK
  `database.py`               Stores events, sessions, detections and checkpoints
  `dashboard.py`              Runs the Flask application
  `config.py`                 Stores application settings and file paths

Suggested repository structure:

``` text
cowrie-honeypot-monitoring/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── docs/
│   ├── architecture.md
│   ├── network-design.md
│   ├── data-flow.md
│   ├── threat-model.md
│   ├── test-plan.md
│   └── references.md
│
├── parser/
│   ├── main.py
│   ├── sftp_collector.py
│   ├── log_parser.py
│   ├── session_correlator.py
│   ├── behavioural_analyzer.py
│   ├── mitre_mapper.py
│   └── config.py
│
├── dashboard/
│   ├── dashboard.py
│   ├── database.py
│   ├── templates/
│   └── static/
│
├── tests/
│   ├── scenarios/
│   ├── fixtures/
│   └── results/
│
└── evidence/
    ├── network/
    ├── cowrie/
    ├── parser/
    └── dashboard/
```

## 7. Cowrie Event Processing

Cowrie provides structured JSON events. The parser should inspect actual
records generated by the installed Cowrie version before finalizing
field names and database columns.

Examples of event types include:

  Event                            Analysis use
  -------------------------------- --------------------------------------
  `cowrie.session.connect`         Session start and source information
  `cowrie.login.failed`            Failed authentication
  `cowrie.login.success`           Successful authentication
  `cowrie.command.input`           Command activity
  `cowrie.session.file_download`   Download metadata
  `cowrie.session.file_upload`     Upload metadata
  `cowrie.session.closed`          Session end

Relevant fields may include `session`, `src_ip`, `src_port`,
`timestamp`, `eventid`, `username`, `input`, `url` and file metadata.
Not every event contains every field. Missing values should remain null
or unknown.

The Cowrie session ID is the primary grouping key. Source IP alone must
not be used to merge events because one source can create multiple
independent sessions.

The original Cowrie log remains the source evidence. Processed records
should retain a stable reference such as a source line number or event
reference (`raw_ref`).

## 8. Behavioural Analysis and MITRE ATT&CK

The analysis engine uses predefined, explainable Python rules. Each
detection should retain its rule identifier, category and supporting
event evidence.

Initial rule examples:

  -----------------------------------------------------------------------
  Observed behaviour      Possible category       MITRE ATT&CK reference
  ----------------------- ----------------------- -----------------------
  Repeated failed         Password guessing       T1110.001 -- Password
  authentication attempts behaviour               Guessing

  `whoami` or `id`        User discovery          T1033 -- System
  command                                         Owner/User Discovery

  `uname` command         System information      T1082 -- System
                          discovery               Information Discovery

  File retrieval attempt  Ingress tool transfer   T1105 -- Ingress Tool
  using `wget` or `curl`  attempt                 Transfer
  -----------------------------------------------------------------------

These are candidate mappings, not automatic proof of a technique. A
command such as `wget` indicates an observed transfer attempt; it does
not prove that a payload executed successfully. Events without
sufficient evidence should remain Unmapped.

## 9. SQLite Database

SQLite runs on the Windows host. The logical data model includes:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `sessions`                          Session identifiers, source
                                      details, protocol and session times

  `events`                            Normalized Cowrie events and source
                                      references

  `detections`                        Rule-based findings, categories,
                                      severity and evidence

  `techniques`                        MITRE ATT&CK technique identifiers
                                      and names

  `collector_state`                   File identity, byte offset and
                                      collection checkpoint
  -----------------------------------------------------------------------

The final schema should be based on actual Cowrie event records and the
requirements of the implementation.

Dashboard metrics must be calculated from database records. Each
displayed event or detection should be traceable to its original Cowrie
evidence.

## 10. Flask Dashboard

The Flask application runs on Windows and reads data from SQLite. The
dashboard is accessed locally at `http://127.0.0.1:5000`.

Core views:

-   Overview of event and session totals.
-   Authentication activity.
-   Session list and session details.
-   Timestamp-ordered event timelines.
-   Observed commands and behavioural categories.
-   MITRE ATT&CK mappings and Unmapped events.
-   File-transfer metadata where available.
-   Collector status and last successful collection time.

The dashboard is a presentation layer. It does not collect logs directly
from Cowrie and does not replace the Python processing engine.

## 11. Security Controls

-   Keep Kali and the Ubuntu attack interface on VMnet2.
-   Keep the Windows host off VMnet2.
-   Use VMnet3 only for restricted management-side log retrieval.
-   Disable IP forwarding on Ubuntu.
-   Restrict SFTP access to the Windows management IP.
-   Use a dedicated read-only SFTP account.
-   Use SSH key authentication and verify the server host key.
-   Disconnect NAT before attack scenarios.
-   Do not use Bridged networking.
-   Keep Flask bound to `127.0.0.1`.
-   Do not execute captured payloads or malware.
-   Protect credentials, private keys, databases and raw logs.
-   Preserve the original Cowrie log and retain `raw_ref` traceability.

## 12. Testing and Evaluation

Testing uses controlled scenarios generated from Kali within the
isolated laboratory.

  -----------------------------------------------------------------------
  Evaluation area                     Measurement
  ----------------------------------- -----------------------------------
  Log collection                      Expected and retrieved event counts

  Collection reliability              Missing or duplicated records

  Collection latency                  Time from Cowrie log write to
                                      Windows collection

  End-to-end latency                  Time from event generation to
                                      dashboard display

  Parsing                             Correct field extraction and
                                      malformed-record handling

  Session correlation                 Correct grouping of events by
                                      session ID

  Detection                           Precision, recall, F1-score and
                                      false-positive rate where labelled
                                      test data supports calculation

  Database consistency                Comparison of stored records with
                                      parser output

  Dashboard consistency               Comparison of displayed values with
                                      SQLite queries

  Recovery                            Resume behaviour after connection
                                      failure or application restart

  Log rotation                        Correct collection across file
                                      rotation or replacement
  -----------------------------------------------------------------------

Near-real-time performance must be reported using measured results. A
two-second polling interval alone does not establish a two-second
detection time.

## 13. Technology Stack

  Technology                 Role
  -------------------------- ----------------------------------------------------
  VMware Workstation         Virtual laboratory and network configuration
  Ubuntu Server              Cowrie honeypot host
  Kali Linux                 Controlled attacker/testing machine
  Cowrie                     SSH honeypot and event generation
  Windows                    Host-side Python processing and dashboard
  Python                     Log collection, parsing and analysis
  Paramiko                   Python SSH/SFTP client library, if selected
  JSON                       Cowrie event format
  SQLite                     Structured event and detection storage
  Flask                      Local dashboard application
  HTML, CSS and JavaScript   Dashboard interface
  MITRE ATT&CK               Reference for evidence-supported technique mapping
  Nmap and Wireshark         Controlled lab testing and traffic inspection
