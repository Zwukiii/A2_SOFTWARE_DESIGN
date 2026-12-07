
# Architectural Drivers: ForestGuard

## 1. Group Metadata

| Field | Value |
| :--- | :--- |
| Course Code | 1DV603 Software Design |
| Academic Term | Autumn 2026 |
| Group ID | 06 |
| Student Names | Alen Smlatic, Bogdan Sorinescu |

---

## 2. Primary Functional Requirements

| ID | Use Case | Requirement Traceability |
| :--- | :--- | :--- |
| UC1 | Detect potential wildfires from available environmental observations. Associate each sensor observation with its source, location, and observation time. | FR2, FR3 |
| UC2 | Investigate potential wildfire alerts and review the estimated wildfire likelihood and location based on the available observations. If the available evidence is insufficient, the monitoring operator can request additional observations from nearby sensors or request deployment of an available drone. ForestGuard does not directly control drones (TC6). | FR3, FR4, [RE1 Task 3](Assignment%20RE.pdf#page=3) |
| UC3 | Confirm or reject wildfire alerts after the monitoring operator investigates the available evidence. | FR4 |
| UC4 | Notify relevant emergency response personnel after a wildfire alert is confirmed. Store the notification delivery and acknowledgement status. | FR1, FR5 |
| UC5 | Recommend drone inspection | FR6 |

### Selection and Justification

Detection and investigation of potential wildfires have been separated into two use cases since detection is an automated process. While investigation needs the monitoring operator to check the available evidence. The selected use cases cover all six functional requirements defined in Assignment RE1.


---

## 3. Quality Attribute Utility Tree

### 3.1 Utility Tree

The utility tree and six-part quality attribute scenarios follow Cervantes and Kazman (2024, §2.4).

```
Utility
├── Performance
│   └── Response time
│       └── QA1: Alert monitoring operators
│           within 10 seconds (H, H)
│
└── Reliability
    └── Recoverability
        └── QA2: Recover at least 98% of sensor
            observations within 5 minutes (H, H)
```



### 3.2 QA1 – Performance

| Scenario Element | Description |
| :--- | :--- |
| Source | Environmental sensor system |
| Stimulus | Sensor observations showing abnormal Environmental conditions.  |
| Environment | Normal operation with a stable network connection and a maximum load of 100 sensor observations per second  |
| Artifact | ForestGuards wildfire detection functionality |
| Response | Detect a potential wildfire and alert the monitoring operator |
| Response Measure | Alert the monitoring operator within a maximum of 10 seconds after receiving observations showing abnormal environmental conditions|

The suggested numerical target requires customer validation to make sure that it is realistic.

### 3.3 QA2 – Reliability

| Scenario Element | Description |
| :--- | :--- |
| Source | Wireless communication network|
| Stimulus | A temporary network failure interrupts the transmission of sensor observations |
| Environment | A temporary network failure lasting up to 30 minutes |
| Artifact | ForestGuards sensor observation collection and recovery functionality |
| Response | Recover sensor observations after the network connection is restored |
| Response Measure | Recover at least 98% of the sensor observations collected during the network failure within a maximum of 5 minutes after the connection is restored |

The suggested numerical target requires customer validation to make sure that it is realistic.


---

## 4. Prioritization of Architectural Drivers

| ID | Quality Attribute | Business Value | Architectural Impact |
| :--- | :--- | :---: | :---: |
| QA1 | Performance | H | H |
| QA2 |Reliability | H | H |

### 4.1 QA1 – Performance

**Business Value:**
Rapid detection of potential wildfires allows monitoring operator and emergency response personnel to react faster, minimizing damage to important facilities, infrastructure, and the surrounding environment.

**Architectural Impact:**
The architecture must support efficient processing of sensor observations and minimize communication delays to make sure that monitoring operators are alerted within 10 seconds.


### 4.2 QA2 – Reliability

**Business Value:**
Recovering sensor observations after a temporary network failure is important for preserving evidence, allowing monitoring operators to investigate wildfire incidents, make informed decisions and improve future wildfire detection potentially making it easier to control wildfires and limit damage.

**Architectural Impact:**
The architecture must provide enough storage capacity to preserve sensor observations during temporary network failures and support efficient data recovery within 5 minutes after the connection is restored.

### 4.3 Selected Primary Architectural Drivers
Both QA1 and QA2 are selected as primary architectural drivers because of their high business value and major impact on architectural decisions.

Performance is important for rapid wildfire detection, while reliability is important for preserving sensor observations during temporary network failures.

---

## 5. Constraints

### 5.1 Technical Constraints

| ID | Description |
| :--- | :--- |
| TC1 | Limited network bandwidth |
| TC2 | Intermittent network connectivity |
| TC3 | Communication failures |
| TC4 | Unreliable power supply in remote environments |
| TC5 | The system consists of geographically distributed sensors, autonomous drones, edge computing devices and central monitoring infrastructure. |
| TC6 | No direct drone-control capability is assumed. |

### 5.2 Organizational Constraints

| ID | Description |
| :--- | :--- |
| OC1 | A monitoring operator must confirm or reject potential wildfire alerts. Emergency response personnel are notified only when an alert has been confirmed. |

---

## 6. Architectural Concerns

### AC1 – Detection Accuracy vs. Response Time
The Architecture must balance rapid wildfire detection with acceptable accuracy to minimize false alarms while meeting the 10 second response requirement.

### AC2 – Reliability vs. Resource Consumption
Preserving sensor observations during temporary network failures requires acceptable local storage capacity. Increasing storage capacity and performing data recovery may increase energy consumption. Which can be challenging in remote environments with unreliable power supplies.


### AC3 – Communication Overhead vs. Detection Accuracy
The Architecture must balance amount of transmitted sensor data with the limited network bandwidth. Transmitting large amounts of data can cause communication delays. While reducing the amount of transmitted data may affect wildfire detection accuracy.


---

## 7. AI Usage Disclosure
ChatGPT was used to discuss and reflect on architectural drivers, as well to create the structure of the Markdown file. AI was also used for grammar correction and technical explanations.

---

## 8. References
- Assignment RE - Requirements Engineering, ForestGuard.
- Assignment AD
- Humberto Cervantes and Rick Kazman. *Designing Software Architectures: A Practical Approach*. 2nd ed., Addison-Wesley Professional, 2024. ISBN 978-0-13-810802-1. Chapter 2, §2.4 covers architectural drivers, quality attribute scenarios, and the utility tree. [Publisher record](https://www.pearson.com/en-us/subject-catalog/p/designing-software-architectures/P200000010265/9780138108021)
