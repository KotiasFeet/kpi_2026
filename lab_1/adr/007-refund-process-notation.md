# ADR 007: Mermaid Activity Notation for the Refund Process

## **Context**

UC-006 **“Request Refund”** requires a process model that makes roles, decisions, send/receive events, retries, and outcomes easy to understand. The model must also render in the repository without an additional editor or artifact format.

## **Alternatives**

### **1. BPMN 2.0**

- *Pros:* Clearly separates pools and message flows and supports enterprise workflow concepts.
- *Cons:* Adds XML/BPMN tooling and more artifacts for one local workflow.

### **2. Mermaid stateDiagram-v2**

- *Pros:* Clearly shows refund states and state transitions.
- *Cons:* Is less suitable for swimlanes, role interactions, conditional UC steps, and fork/join behavior.

### **3. Mermaid activity/flowchart**

- *Pros:* Maps directly to UC steps, explicit roles, if/else decisions, send/receive events, retries, and fork/join operations; renders directly in the repository.
- *Cons:* Does not provide formal BPMN or state-machine semantics.

## **Decision**

Model UC-006 in **`process_refund.mmd`** using Mermaid activity/flowchart notation.

## **Justification**

The activity notation best represents a cross-service workflow as readable swimlanes while keeping the artifact lightweight. It supports the refund policy, authentication, payment polling, timeout handling, and independent library updates. BPMN and state-machine notation are not added, avoiding mixed or redundant modeling styles.

## **Consequences**

- Refund eligibility is unambiguous: purchase age greater than 31 days is rejected, playtime greater than or equal to 120 minutes is rejected, and valid requests have purchase age at most 31 days and playtime below 120 minutes.
- Authentication failure and payment timeout are included as protected-flow outcomes.
- The diagram must remain synchronized with UC-006, REQ-006–REQ-009, and the relevant sequence diagrams.
