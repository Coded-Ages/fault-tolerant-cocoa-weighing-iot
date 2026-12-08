# Fault-Tolerant Cocoa & Rural Produce Buying-Centre Weighing Network

---

## 1. Background

Cocoa and rural agricultural produce form a major pillar of Ghana's rural economy, with thousands of buying centres and collection depots weighing, grading, and recording farmers' harvests daily. During peak harvest windows, accurate and timely logging of weighing and storage transactions is critical for fair farmer payments, depot stock control, and reconciliation across regional warehouses.

Because many buying centres operate in remote agricultural communities, they frequently rely on unstable cellular or wireless backhaul links characterized by high latency, heavy packet loss, and prolonged connectivity blackouts. Standard cloud-connected IoT telemetry deployments assume continuous end-to-end connectivity and fail under these conditions in two costly ways:

1. **Data Loss:** Weighing logs generated while a link is down are lost if edge nodes hold records only in volatile memory or lack crash-safe local buffers.
2. **Double-Counting:** Naive retry mechanisms or multi-gateway failover paths retransmit unacknowledged transactions once connectivity returns, causing duplicate bag counts and financial discrepancies between depots and central offices.

This project designs, emulates, and benchmarks a **fault-tolerant, store-and-forward IoT weighing network** so that weighing and storage records captured during prolonged outages survive disconnections without data loss or double-counting and synchronize reliably onto a central operations tracker and management dashboard when links recover.

---

## 2. Scope

### In Scope
* **Virtual Network Nodes (Python 3):** Virtual buying-centre weighing stations, intermediate forwarding nodes, Eclipse Mosquitto MQTT gateways, and a central state-tracking application.
* **Management & Operations Dashboard:** A centralized interface displaying synchronized weighing logs, depot storage totals, node connectivity status, and queue backlog metrics for management viewing and day-to-day operations.
* **Persistent Store-and-Forward & Deduplication:** SQLite local queues (Write-Ahead Logging enabled), configurable deterministic queue-overflow policies (**drop-oldest**, **reject-new**, and **priority retention**), globally unique message IDs (UUIDs), and idempotent duplicate detection at the central tracker.
* **Controlled Network Emulation & Fault Injection:** Isolated virtual hosts and links using Linux network namespaces (Semester 1) and Mininet modelling **star**, **tree**, and **multi-gateway** topologies (Semester 2), with configurable latency, packet loss, and complete link blackouts injected via `tc`/NetEm.
* **Protocol Inspection & Performance Analytics:** Packet-level inspection of TCP/MQTT retransmissions and session resumptions in Wireshark, and automated benchmarking of delivery guarantees, queue occupancy, and partition recovery speed using Pandas and Matplotlib.

### Out of Scope
* Physical load-cell fabrication, microcontroller/ESP32 hardware prototyping, or physical digital scale interfacing.
* Field deployment over live rural cellular (2G/3G/4G), satellite, or physical LoRaWAN radio links.
* Integration with commercial enterprise resource planning (ERP), accounting, or mobile-money payment gateways.
* Production-grade public-key infrastructure (PKI), hardware security modules, or regulatory metrology certification.

---

## 3. Team Members & Roles

To enable parallel development and clean Git history, ownership is divided by subsystem interface:


| **Member 1 (Messaging & Apps)** | Arthur Sylvester  | 7264923 | greatman3040@icloud.com | Virtual buying stations, intermediate forwarders, Eclipse Mosquitto config, central tracker, and management/operations dashboard. | Clean Python 3 + Paho MQTT v2 node services, frozen JSON message contract, and operational dashboard. |

| **Member 2 (Storage & Integrity)** | Addae George Yeboah  | 7258723 | www.addae2005.gmail.com | SQLite persistent queue library (WAL mode), overflow policies (drop-oldest, reject-new, priority retention), and central deduplication registry. | Crash-safe queue module and automated zero-loss / zero-duplicate verification tests. |

| **Member 3 (Networks & Analytics)** | Akpalu Eugene Godfirst | 7262223 | info.egsakpalu@gmail.com | Linux network namespaces, Mininet topologies (star, tree, multi-gateway), `tc`/NetEm fault scripts, Wireshark captures, and Pandas/Matplotlib analytics. | Automated experiment runner, packet traces, and benchmark performance charts. |

> **Shared Responsibilities:** All three members jointly own the Ubuntu 24.04 lab setup, Phase 1 planning documentation, JSON payload and `QueueStore` interface freeze, Pull Request reviews, and Final Year Project report writing.

---

## 4. Tools & Stack

| Tool / Technology | Category | How It Is Used in This Project |
| :--- | :--- | :--- |

| **Python 3 (3.10+)** | Core Runtime | Implements virtual buying-centre stations, intermediate forwarding relays, central tracker, dashboard backend, and automation scripts. |

| **Eclipse Mosquitto (2.0.x / 2.1.x)** | MQTT Broker | Acts as the local/regional MQTT gateway broker handling client sessions, QoS exchanges, and multi-gateway failover routing. |

| **Paho MQTT (v2 API)** | Messaging Library | Python MQTT client library (`CallbackAPIVersion.VERSION2`) used by stations, forwarders, and the central tracker to publish/subscribe weighing records. |

| **SQLite (WAL Mode)** | Embedded Database | Provides crash-safe persistent local queues at stations/forwarders (`PRAGMA journal_mode=WAL;`) and the permanent deduplication state registry at the central tracker. |

| **Linux Network Namespaces** | Network Isolation | Isolates virtual nodes with independent network stacks and `veth` pairs during Semester 1 fault-injection verification. |

| **Mininet (2.3.0)** | Network Emulator | Constructs scalable, reproducible **star**, **tree**, and **multi-gateway** rural network topologies on a single Ubuntu 24.04 host in Semester 2. |

| **`tc` / NetEm** | Fault Injection | Injects kernel-level latency (e.g., 300 ms), packet loss (e.g., 15%), and complete link blackouts onto virtual interfaces during experiments. |

| **Wireshark / `tshark`** | Protocol Analyzer | Captures and inspects TCP/MQTT retransmissions (`mqtt || tcp.analysis.retransmission`) and backlog burst behavior upon link recovery. |

| **Pandas & Matplotlib** | Data Analytics | Processes experiment telemetry CSV/SQLite logs (`sent_time`, `received_time`, `queue_depth`, `dropped_count`, `duplicate_count`) to plot recovery speed, queue occupancy, and delivery guarantees. |

| **Flask / Streamlit (Python)** | Operations Dashboard | Renders live and synchronized depot totals, recent weighing logs, and link/queue status for management viewing and operations. |

| **Git & GitHub Projects** | Version Control & PM | Manages source code via feature branches/PRs and tracks milestones, tasks, and blockers across the semester. |

---

## 5. Main Architecture

### High-Level System Overview


+---------------------------------------------------------------------------------------------------+
|      EMULATED DISCONNECTED IOT NETWORK (Linux Network Namespaces / Mininet: Star, Tree, Multi-GW) |
|                                                                                                   |
|  +-----------------------+    MQTT     +------------------+    Retry    +----------------------+  |
|  | Buying-Centre Station | ----------> |  Unstable Link   | ----------> |  Forwarding Node     |  |
|  | - Python 3 + Paho v2  |             |  (tc / NetEm)    |             |  - Python 3 Relay    |  |
|  | - SQLite Local Queue  |             |  Delay / Loss /  |             |  - SQLite Buffer     |  |
|  | - UUID & Overflow     |             |  Link Blackouts  |             |  - Store-and-Forward |  |
|  +-----------------------+             +------------------+             +----------------------+  |
|                                                 |                                  |              |
|                                                 | Packet Capture                   | Batch Relay  |
|                                                 v                                  v              |
|                                        +------------------+             +----------------------+  |
|                                        |    Wireshark     |             |    MQTT Gateway(s)   |  |
|                                        | Retransmission   |             |  - Eclipse Mosquitto |  |
|                                        | & Session Audit  |             |  - Failover Routing  |  |
|                                        +------------------+             +----------------------+  |
|                                                                                    |              |
|                                                                                    | Sync         |
|                                                                                    v              |
|  +---------------------------------+     Metrics & Logs     +----------------------------------+  |
|  |   Pandas & Matplotlib Pipeline  | <--------------------- | Central Tracker & Ops Dashboard  |  |
|  | - Recovery Speed                |                        | - SQLite Idempotent Dedup DB     |  |
|  | - Queue Occupancy               |                        | - Zero Double-Counting State     |  |
|  | - Delivery Guarantee Reports    |                        | - Management & Operations View   |  |
|  +---------------------------------+                        +----------------------------------+  |
+---------------------------------------------------------------------------------------------------+
```

### Subsystem Breakdown & Interactions

1. **Virtual Buying-Centre Station (`src/station/` — Member 1):** Simulates harvest weighing transactions (`message_id`, `station_id`, `event_type`, `weight_kg`, `created_at`, `hop_count`). Every record is written to the station's local SQLite queue *before* any network send is attempted, decoupling transaction capture from link availability.
2. **Persistent Local Queue & Overflow Manager (`src/storage/` — Member 2):** Manages durable on-disk queuing using SQLite in Write-Ahead Logging (`WAL`) mode. Tracks message states (`PENDING`, `IN_FLIGHT`, `ACKED`, `DROPPED`) and enforces configurable queue-overflow policies (**Drop-Oldest**, **Reject-New**, or **Priority Retention**) when prolonged blackouts fill the bounded buffer.
3. **Intermediate Forwarding Node (`src/forwarder/` — Member 1):** Used primarily in tree and multi-hop topologies to aggregate records from remote villages and buffer them locally in SQLite before batch-forwarding upstream to a gateway when backhaul links recover.
4. **MQTT Gateway Layer (`config/mosquitto.conf` — Member 1):** Runs one or more Eclipse Mosquitto instances. In multi-gateway topologies, stations detect primary gateway loss via keep-alive/publish timeouts and fail over to a secondary gateway.
5. **Central State Tracker & Management Dashboard (`src/tracker/`, `src/dashboard/` — Members 1 & 2):** Subscribes to gateway topics, validates every incoming `message_id` against Member 2's SQLite `processed_messages` table inside a single atomic transaction (ignoring duplicates while still returning acknowledgments), updates authoritative depot inventory totals, and displays real-time and post-outage metrics on the management operations dashboard.
6. **Emulation, Fault Injection & Analytics Harness (`experiments/`, `analysis/` — Member 3):** Orchestrates Linux namespaces or Mininet topologies, triggers timed `tc`/NetEm impairment profiles, captures traffic for Wireshark inspection, and exports timestamped CSV/SQLite telemetry logs to Pandas and Matplotlib for automated evaluation.

---

## 6. Risk Register

| ID | Category | Risk Description | Likelihood | Impact | Concrete Mitigation Strategy |
| :--- | :--- | :--- | :---: | :---: | :--- |

| **R1** | Environment | Linux kernel features (`netns`, `tc`/NetEm, Mininet, Open vSwitch) do not run natively on Windows or macOS laptops, causing inconsistent team setups. | High | High | Standardize on a shared **Ubuntu 24.04 LTS VM** (VirtualBox/VMware) or dual-boot Linux image provisioned via a single `setup.sh` script in Step 0. |

| **R2** | Technical | **Paho MQTT v2.x API breaking changes** cause `Unsupported callback API version` errors when following legacy v1.x tutorials. | Medium | Medium | Pin exact package versions in `requirements.txt` and enforce `mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, ...)` in a shared client wrapper inside `src/common/`. |

| **R3** | Technical | **SQLite database lock errors** (`database is locked`) when station writer threads and MQTT sender threads access the queue concurrently. | High | High | Enable `PRAGMA journal_mode=WAL;`, set `busy_timeout=5000`, and route all DB operations through Member 2's thread-safe storage module. |

| **R4** | Technical | **Duplicate race conditions** during multi-gateway failover when the same message arrives nearly simultaneously via two gateways. | Medium | High | Enforce a `PRIMARY KEY` / `UNIQUE` constraint on `message_id` in the central SQLite database using `INSERT OR IGNORE` inside an atomic transaction. |

| **R5** | Technical | **Host CPU/RAM exhaustion** when running large Mininet topologies with many Python processes, Mosquitto brokers, and Wireshark captures simultaneously. | Medium | Medium | Profile resource usage early, keep station counts realistic (e.g., 5–20 virtual stations), use lightweight headless `tshark` for automated runs, and avoid heavy GUI overhead during benchmarks. |

| **R6** | Schedule | **Scope creep on the management dashboard** (over-engineering UI styling) delaying core networking and Mininet benchmarks. | Medium | Medium | Keep the dashboard minimal and functional (live totals, node health, queue counts) using a lightweight Python framework; freeze UI work once core operational views pass tests. |

| **R7** | Schedule | **Integration friction** if messaging, storage, and emulation tracks diverge in data formats or CLI flags. | Medium | High | Freeze the JSON payload schema, `QueueStore` Python methods (`enqueue`, `peek_pending`, `mark_acked`, `is_duplicate`), and node CLI arguments in Step 0. |

---

## 7. Feasibility Report

### Technical Feasibility
The proposed architecture is **highly feasible** because every core building block relies on mature, well-documented open-source technologies. MQTT (via Eclipse Mosquitto and Paho) natively supports QoS 1/2 delivery handshakes, while pairing it with an application-layer SQLite store-and-forward queue and UUID deduplication directly solves MQTT's well-known limitations across multi-hop relays and multi-gateway failover. Linux network namespaces, `tc`/NetEm, and Mininet 2.3.0 are industry-standard academic tools proven to run reliably inside Ubuntu 24.04 virtual machines on student laptops.

### Resource & Tooling Availability
All required software—Python 3, Eclipse Mosquitto, Paho MQTT, SQLite, Linux `iproute2`/`tc`, Mininet, Wireshark, Pandas, and Matplotlib—is **100% free and open-source**, eliminating hardware procurement delays or budget constraints. The primary hardware requirement is at least one laptop per teammate capable of running an Ubuntu 24.04 VM with 4–8 GB allocated RAM and 2–4 CPU cores.

### Timeline Realism
Splitting execution across two 16-weeks for a three-member team is realistic and well-paced approach to achieve this project:
* **Semester 1** de-risks all core software logic on `127.0.0.1` and lightweight Linux namespaces before introducing Mininet complexity.
* **Semester 2** builds directly on already-tested Python nodes to scale into star, tree, and multi-gateway Mininet topologies and focus heavily on empirical benchmarking, statistical analysis, and final report writing.

### Potential Bottlenecks & Constraints
* **Mininet + Root Privileges & Process Cleanup:** Mininet scripts require `sudo`, and crashed runs can leave orphaned Mosquitto brokers or virtual interfaces (`mn -c` cleanup hooks must be built into every experiment script).
* **Clock Synchronization & Metric Accuracy:** Because all virtual nodes run on a single host OS kernel, they share one system clock—making latency and recovery-time measurements accurate without NTP drift—provided experiment scripts log high-resolution monotonic/UTC timestamps consistently.
* **Emulation Fidelity Limits:** Software emulation via `tc`/NetEm accurately models packet loss, delay, and partitions, but cannot replicate physical RF interference or sudden hardware power cuts; this boundary is explicitly documented in the project scope.

---

## 8. Roadmap Summary

* **Step 0 (Weeks 1–2):** Provision Ubuntu 24.04 lab environment; set up GitHub repo and Projects board; freeze JSON schema, `QueueStore` API, and telemetry CSV columns.
* **Step 1 (Semester 1 — Weeks 3–10):** Build virtual stations, forwarders, Mosquitto gateways, SQLite WAL queues + overflow policies, central tracker with UUID deduplication, and management dashboard on `127.0.0.1`.
* **Step 2 (Semester 1 — Weeks 11–16):** Isolate nodes in Linux network namespaces (`veth` pairs), run `tc`/NetEm delay/loss/blackout tests, and verify TCP/MQTT retransmissions in Wireshark.
* **Step 3 (Semester 2):** Automate Mininet star, tree, and multi-gateway failover topologies; run store-and-forward, deduplication, and partition-recovery benchmarks analyzed via Pandas and Matplotlib; complete Final Year Project report.