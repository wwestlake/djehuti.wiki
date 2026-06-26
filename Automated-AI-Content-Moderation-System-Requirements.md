# System Requirements: Automated AI Content Moderation Module

This technical specification defines the architecture, payload schemas, and execution logic for an automated content moderation module. Operating as a routine background process, this module utilizes a Large Language Model (LLM) to evaluate newly submitted user content against a strict set of community guidelines and automatically route posts to the appropriate database states.

---

## 1. Execution Architecture & Trigger Logic

The moderation module functions as a decoupled background worker executed during the standard system heartbeat.

**Execution Phase:** Triggered as a fixed routine job during **Phase 1 (Pre-Run)** of the heartbeat execution sequence.

**Data Ingestion:** The worker queries the database for Post and Thread entities that meet either of the following conditions:

- `State == Pending` — New user submissions requiring initial clearance.
- `CreatedAt > LastSuccessfulScanTimestamp AND State == Published` — Standard live auditing of already-published content.

**Batch Constraints:** To adhere to LLM context window limits, the worker must chunk retrieved records into strictly sized arrays (maximum **50 posts per API call**).

---

## 2. API Payload & Data Schema

The system must interact with the external LLM provider using a strict, structured JSON payload to ensure deterministic, machine-readable outputs.

### Request Payload Structure

| Field | Type | Description |
|-------|------|-------------|
| `SystemPrompt` | String | The absolute rules of the forum (see Section 4). |
| `ContentBatch` | Array | JSON objects each containing `PostID` and `TextContent`. |

### Expected Output Schema

The LLM must be configured to return a JSON array corresponding to the input batch, formatted exactly as follows:

| Field Name | Data Type | Constraint | Description |
|------------|-----------|------------|-------------|
| `PostID` | String (UUID) | Required | Must exactly match the input ID for database relational mapping. |
| `IsViolation` | Boolean | Required | `true` if the text violates the system prompt rules, `false` otherwise. |
| `Category` | String | Nullable | The exact rule category violated. `null` if `IsViolation` is `false`. |
| `ConfidenceScore` | Float | 0.0 – 1.0 | The LLM's calculated certainty regarding the violation classification. |

---

## 3. State Transition Routing Rules

Upon receiving the parsed JSON response from the LLM, the backend worker must immediately update the database state of the evaluated posts based on the following threshold logic:

### Clearance (Pass)
- **Condition:** `IsViolation == false`
- **Action:** If the post was `Pending`, its state updates to `Published`. If already `Published`, the state remains unchanged.

### Manual Review Required (Low Confidence Flag)
- **Condition:** `IsViolation == true` AND `ConfidenceScore < 0.85`
- **Action:** The post state updates to `Flagged`. The post remains visible to standard users, but a notification is generated in the administrative dashboard for human moderator verification.

### Immediate Action (High Confidence Flag)
- **Condition:** `IsViolation == true` AND `ConfidenceScore >= 0.85`
- **Action:** The post state immediately updates to `Quarantined`. The content is hidden from the public interface, and a high-priority alert is sent to the moderation team.

---

## 4. LLM System Directives (Community Guidelines)

The `SystemPrompt` injected into the API call must contain explicit, non-ambiguous instructions to prevent hallucinated moderation.

### Directive

> You are an automated content moderation system. Your sole function is to evaluate the provided array of forum posts against the strict violation categories listed below. You must operate with absolute objectivity. Evaluate the text exactly as written. Do not infer intent.

### Violation Categories

| # | Category | Definition |
|---|----------|------------|
| 1 | **Harassment** | Direct insults, derogatory language aimed at another user, or targeted harassment campaigns. |
| 2 | **Hate Speech** | Slurs or attacks based on race, religion, ethnicity, sexual orientation, gender identity, or disability. |
| 3 | **Spam / Malicious Links** | Nonsensical repetitive text, unsolicited commercial advertisements, or links to phishing/malware domains. |
| 4 | **PII (Doxxing)** | Unredacted private information including phone numbers, physical addresses, or personal financial data. |
| 5 | **Illegal Content** | Text planning, encouraging, or instructing the commission of crimes. |

### Evaluation Constraint

> If the text is combative but remains strictly focused on the topic (debate) rather than personal attacks, it is **NOT** a violation. If a violation is found, set `IsViolation` to `true` and specify the category. Output strictly in the requested JSON schema.

---

## Related Pages

- [[Forum-Post-Lifecycle-State-Management-Specification]]
- [[Forum-AI-Personas-Plan]]
- [[Heartbeat-Task-Dispatch-Architecture]]
