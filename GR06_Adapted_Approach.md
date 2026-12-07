
# Adapted Approach: ForestGuard

## 1. Group Metadata

| Field | Value |
| :--- | :--- |
| Course Code | 1DV603 Software Design |
| Academic Term | Autumn 2026 |
| Group ID | 06 |
| Student Names | Alen Smlatic, Bogdan Sorinescu |
| Primary AI Model | GPT-6.2|
| AI Interface | Codex |

---

## 2. Better Together Methodology

### 2.1 Understanding the Approach
The Better Together approach is a methodology where a human architect works together with an LLM  to design a software architecture by following the ADD process.
Instead of generating the entire architecture with one prompt, the AI follows a structured process where the human architect can review and guide the AI throughout the design process.


### 2.2 Benefits of the Approach
The Better Together approach can reduce mistakes since the AI works together with the human architect. By dividing a complex problem into smaller parts, it becomes easier to identify and correct problems during the design process. Instead of providing one long prompt, the architect guides the AI one step at a time, making it easier to maintain context and identify potential 	hallucinations. This also relates to the divide and conquer principle taught in 1DV603.


---

## 3. Attribute-Driven Design (ADD 3.0)

### 3.1 ADD Process

The seven steps follow Cervantes and Kazman (2024, §4.2). The progressive prompting workflow and human reviews are adapted from Cervantes, Kazman, and Cai (2026, Sections III–IV).

| Step | Description |
| :--- | :--- |
| Step 1 | Review the architectural drivers |
| Step 2 | Establish the iteration goal by selecting relevant architectural drivers |
| Step 3 | Select architectural elements to refine |
| Step 4 | Choose suitable architectural patterns, design concepts and tactics |
| Step 5 | Define the architectural elements, assign their responsibilities and describe how they communicate through interfaces |
| Step 6 | Sketch architectural views and record design decisions |
| Step 7 | Evaluate the design and decide whether further iterations are needed |

Step 1 is performed before the design iterations begin, while Steps 2–7 are repeated during each iteration.

### 3.2 Importance of Architectural Drivers
The first step is important since it helps us understand what is needed before selecting architectural patterns and technologies. We first need to understand the requirements and then select suitable technologies and patterns based on those requirements.

### 3.3 Evaluation of Each Iteration
Evaluating the architectural at the end of each iteration makes it easier to identify and correct mistakes before moving on. Since the design steps depends on each other, correcting mistakes early can prevent problems in later iterations. 


---

## 4. Methodological Adaptation
The Better Together paper uses C4 representations to describe the software architecture. To align the approach with 1DV603, we will instead use UML views.

### 4.1 C4 vs. UML

| C4 Representation | Course-Aligned Representation |
| :--- | :--- |
| Context | System boundary and external actors|
| Container | UML component and deployment diagrams |
| Component | UML component diagrams with provided and required interfaces |
| Dynamic | UML sequence diagrams |


### 4.2 Component Diagram
A component diagram shows the different software components, their responsibilities, interfaces and dependencies. This makes it easier to understand how the system is structured and how the components communicate with each other.


### 4.3 Deployment Diagram
A deployment diagram shows how and where software elements are deployed across different devices. This makes it easier to understand the infrastructure requirements and where each software element should be deployed.


### 4.4 Sequence Diagram
A sequence diagram show the dynamic view of the system by representing how different participants communicate and interact over time. In comparison, component and deployment diagrams represent the static structure of the system.


### 4.5 Justification of Adaptation
The ADD process from the the Better together paper will be maintained. While the architectural views and documentation will follow the modeling practice taught in 1DV603. Using UML component, deployment and sequence diagrams allows us to describe the structure, deployment and interactions of ForestGuard.


---

## 5. Prompt Guidelines and Rules

### 5.1 Prompting Strategy
The AI will be provided with the necessary information to improve its understanding of the system the chance of receiving relevant response. Specific instructions will also be provided about what the AI is allowed and not allowed. The AI will act as an architectural design assistant, while the human is responsible for making the final decision.


### 5.2 AI Rules

| ID | Rule |
| :--- | :--- |
| PR1 |Follow the defined architectural drivers and constraints |
| PR2 | Execute one ADD step at a time |
| PR3 | Justify architectural proposals based on the requirements. |
| PR4 | Do not introduce unsupported requirements or assumptions without identifying them |
| PR5 | Use course-aligned UML diagrams instead of C4 diagrams|
| PR6 | Wait for human approval before proceeding to the next ADD step|
| PR7 |Maintain consistency with previous architectural decisions |
| PR8 |Do not modify previously approved architectural decisions without human approval|
| PR9 | Present alternative design solutions and explain their advantages, disadvantages and trade-offs during ADD Step 4 and when requested |
| PR10 | Do not claim measured satisfaction of quality attribute requirements without testing or measurement. Identify assumptions, risks and remaining validation needs |

### 5.3 Human-in-the-Loop Steering
The human architect is liable for accepting, rejecting or modifying architectural ideas. The AI must not change approved decisions without human approval. The human reviews the AI output after each ADD step and provides feedback when needed. Accepted ideas must also be verified.

---

## 6. Architecture Documentation

### 6.1 Documentation Strategy
Using one Markdown file makes it easier for both the human and the AI to keep track of previous decisions and maintain consistency throughout the iterations. Git will also be used to track changes. Prompts, AI responses, and human decision will be written in GR06_Prompt_Log.md.

### 6.2 Architecture Document Template

| Section | Purpose |
| :--- | :--- |
| Introduction| Purpose and scope of ForestGuard. |
| Architectural Drivers | Requirements, quality attributes and constraints|
| Architectural Overview | Overall system structure and selected patterns|
| Component View | Components, responsibilities, interfaces and dependencies|
| Deployment View | Where software elements are deployed|
| Dynamic View | Interactions between elements using sequence diagrams|
| Architectural Decision Records (ADRs) |Decisions, alternatives, reasoning and trade-offs |
| Architectural Driver Traceability | How the architecture addresses the drivers|
| Risks and Validation Needs |  Assumptions, risks and remaining validation needs|

### 6.3 Architectural Decision Template

| Field | Description |
| :--- | :--- |
| Decision ID | Unique identifier|
| Related Architectural Drivers |Drivers affected by the decision |
| Selected Solution | Chosen architectural solution|
| Alternative Solutions | Other solutions considered|
| Justification |  Why the solution was chosen|
| Trade-offs | Advantages and disadvantages|
| Risks and Validation Needs |  Remaining risks and validation needs|

---

## 7. ADD Step 1 – Input Review

### 7.1 Design Purpose
The purpose is to design an architecture for ForestGuard that supports early wildfire detections, investigation and emergency response in remote environments.


### 7.2 Review of Functional Requirements
The 5 selected use cases in GR06_ArchitecturalDrivers.md cover all 6 functional requirements from Assignment RE.


### 7.3 Review of Quality Attributes

| ID | Quality Attribute | Response Measure | Priority |
| :--- | :--- | :--- | :---: |
| QA1 | Performance | Alert monitoring operators within 10 seconds after receiving abnormal observations, with a stable network connection and a maximum load of 100 observations per second. | (H, H) |
| QA2 | Reliability | Recover at least 98% of observations collected during a network failure lasting up to 30 minutes, within 5 minutes after the connection is restored. | (H, H) |




### 7.4 Review of Constraints and Architectural Concerns

The architecture must follow the technical constraints (TC1-TC6). Organizational constraint (OC1) and architectural concerns (AC1-AC3) define in GR06_ArchitecturalDrivers.md 


### 7.5 Assumptions and Validation Needs

The numerical targets require customer validation. Available storage capacity, network bandwidth and hardware capabilities have not been specified. Quality attribute requirements cannot be satisfied without testing or measurement.


---

## 8. Domain Model

### 8.1 Conceptual Classes

| Conceptual Class | Description |
| :--- | :--- |
| Sensor | Collects environmental observations |
| SensorObservation | Represents a collected  environmental observation, source, location, and observation time. |
| Location | Represent a geographical location |
| WildfireAlert | Represent a potential wildfire and its status|
| MonitoringOperator | Investigates and confirms or rejects alerts |
| Drone | Collects additional observations |
| Inspection | Represents an inspection of an affected area |
| EmergencyResponsePersonnel | Receives notifications of confirmed alerts |
| Notification | Represents a notification and its delivery and acknowledgment status |

### 8.2 Relationships Between Conceptual Classes
| Conceptual Classes | Relationship |
| :--- | :--- |
| Sensor – SensorObservation | Collects observations. |
| Drone – SensorObservation | Collects additional observations. |
| SensorObservation – Location | Is associated with a location. |
| SensorObservation – WildfireAlert | Provides evidence for an alert. |
| WildfireAlert – Location | Is associated with an estimated location. |
| MonitoringOperator – WildfireAlert | Investigates and confirms or rejects alerts. |
| WildfireAlert – Inspection | May lead to a recommended inspection. |
| WildfireAlert – Notification | Triggers a notification when confirmed. |
| Notification – EmergencyResponsePersonnel | Is received by emergency response personnel. |
---

## 9. Iteration Plan

| Iteration | Goal | Driver IDs | Status |
| :--- | :--- | :--- | :--- |
| 1 | Establish the overall system structure and assign responsibilities | UC1-UC5, TC1-TC6, OC1 | Completed |
| 2 | Refine the architecture to support rapid wildfire detection. | QA1, AC1, AC3 | Completed |
| 3 |Refine the architecture to support reliable data recovery during network failures | QA2, AC2, AC3 | Completed |

### 9.1 Justification of Iteration Plan

The structure-first plan follows the Better Together iteration-planning guidance. [Paper](https://doi.org/10.1109/TSE.2026.3706446) · [Companion examples](https://github.com/otrebmuh/ADD_AI)

Performance and reliability are equally important since both have high business value and architectural impact. The first iteration establishes the overall structure. While the following iterations focus on the quality attributes. Each iteration follows ADD step 2-7.

---

## 10. AI Usage Disclosure

ChatGPT was used to discuss and understand the Better Together methodology, create the structure of the Markdown file, grammar correction, and technical explanations. 
---

## 11. References
- Assignment RE – Requirements Engineering, ForestGuard.
- Assignment AD – 1DV603 Software Design.
- Better Together: An LLM-Assisted Approach to Designing Software Architectures Using Attribute-Driven Design (2026).
- Design for Quality – 1DV603 Software Design.

