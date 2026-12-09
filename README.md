# 🔐 NeuroForge — Agentic Identity & Access Management

**AI-Assisted Employee Lifecycle Management with Human-in-the-Loop Access Control**

NeuroForge is an intelligent Identity and Access Management (IAM) platform designed to automate and simplify employee access management across an organisation.

It combines AI-assisted request interpretation, permission analysis, role-based access control, dual human approvals, and audit tracking into a unified workflow.

Instead of relying on manual access updates, NeuroForge helps HR teams generate structured access plans for employee role changes and offboarding. Every proposed change is reviewed by two distinct approvers before HR can apply it.

> 🛡️ **Core Principle:** AI assists in planning access changes, while humans retain control over approval and execution.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [System Architecture](#-system-architecture)
- [Core Workflow](#-core-workflow)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
- [AI Planning Service](#-ai-planning-service)
- [API Reference](#-api-reference)
- [Testing and Validation](#-testing-and-validation)
- [Project Structure](#-project-structure)
- [Security and Access Control](#-security-and-access-control)
- [Current Limitations](#-current-limitations)
- [Documentation](#-documentation)

---

## 🌐 Overview

Employee lifecycle changes such as promotions, department transfers, and offboarding require corresponding updates to application permissions.

Traditional access management processes can involve multiple manual steps, making it difficult to maintain consistency, prevent excessive permissions, and track changes.

NeuroForge addresses this through an AI-assisted workflow that:

- Interprets employee access requests.
- Retrieves employee and role information.
- Compares existing permissions with required permissions.
- Generates structured Grant, Revoke, and Retain operations.
- Identifies missing information and potential conflicts.
- Suggests access risk levels.
- Requires approval from two different approvers.
- Allows HR to apply approved changes.
- Maintains a persistent audit trail.

The platform also provides employee-facing demo applications that reflect permission changes made through the IAM workflow.

---

## 🎯 Problem Statement

Organisations need a reliable way to manage employee access throughout the employee lifecycle.

Manual access management creates challenges such as:

- Employees retaining permissions they no longer require.
- Delays in updating access after role changes.
- Inconsistent permission assignments.
- Insufficient visibility into approval decisions.
- Difficulty tracking who approved or applied an access change.

**NeuroForge aims to make employee access management structured, transparent, and controlled through AI-assisted planning and human approvals.**

---

## 🏗️ System Architecture

NeuroForge follows a modular architecture with separate frontend, backend, database, and AI planning services.

<details>
<summary><strong>Architecture Overview</strong></summary>

```text
                 HR / APPROVER / EMPLOYEE
                           |
                           ▼
                  REACT FRONTEND
                   (Vite + TypeScript)
                           |
                           ▼
                 SPRING BOOT BACKEND
                       (Java 21)
                           |
             ┌─────────────┼─────────────┐
             |             |             |
             ▼             ▼             ▼
          AUTH &        EMPLOYEE       APPROVAL
        SECURITY        SERVICES       SERVICES
             |             |             |
             └─────────────┼─────────────┘
                           |
                           ▼
                       MySQL
              Requests / Permissions /
                Approvals / Audit Logs
                           |
                           ▼
                   FASTAPI SERVICE
                           |
                           ▼
                    LANGGRAPH AGENT
                           |
             ┌─────────────┼─────────────┐
             |             |             |
             ▼             ▼             ▼
         INTERPRET      RETRIEVE      COMPARE
          REQUEST       EMPLOYEE     PERMISSIONS
             |             |             |
             └─────────────┼─────────────┘
                           |
                           ▼
                    ACCESS PLAN
                           |
                           ▼
                BACKEND VALIDATION
                           |
                           ▼
                 HUMAN APPROVALS
                       (2/2)
                           |
                           ▼
                    HR APPLIES
                           |
                           ▼
                 AUDIT LOG + EMPLOYEE
                   PERMISSION UPDATES
```

</details>

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | Provides HR, Approver, and Employee portals. |
| Spring Boot Backend | Handles authentication, authorization, requests, approvals, and access changes. |
| FastAPI Service | Exposes the AI-assisted planning functionality. |
| LangGraph | Coordinates request interpretation and access planning. |
| MySQL | Stores employee information, permissions, requests, approvals, and audit events. |
| Groq / OpenAI | Optional language model providers for natural-language request interpretation. |

### Service Ports

| Service | Port |
|---|---|
| React Portals served through Spring Boot | `8081` |
| Spring Boot Backend | `8081` |
| Integrated FastAPI AI Service | `8012` |
| Standalone Python Planner Demo | `8002` |

---

## 🔄 Core Workflow

NeuroForge follows a controlled employee access lifecycle.

### 1. Request Creation

HR initiates an employee access request by selecting a request type:

- Role Change
- Offboarding

The request includes employee information, justification, effective date, reporting manager, and assignment type.

### 2. AI-Assisted Planning

The LangGraph-based planner interprets the request and retrieves the relevant employee information.

It compares the employee's current permissions with the permissions required for the target role.

### 3. Permission Calculation

The system generates three permission categories:

| Operation | Meaning |
|---|---|
| Grant | Permissions that need to be added. |
| Revoke | Permissions that need to be removed. |
| Retain | Permissions that remain unchanged. |

These lists are calculated using Python set operations.

### 4. Validation and Risk Assessment

The system checks for:

- Missing request information.
- Unsupported or ambiguous details.
- Employee and policy conflicts.
- Required effective dates.
- Justification and manager information.
- Assignment-type validity.

It also provides advisory risk suggestions with explanations.

### 5. Dual Approval

The generated plan is submitted for review.

Two different approvers must approve the request before it can proceed.

Approval progression:

`0/2 → 1/2 → 2/2`

### 6. HR Applies the Approved Change

After both approvals are received, HR can apply the request, subject to the effective-date check.

### 7. Audit and Employee Updates

The system records the request and its approval/application activity.

Employees can view their updated permissions through the five demo applications.

---

## ✨ Key Features

### 1. 👥 Employee Lifecycle Management

Supports structured access planning for:

- Promotions.
- Demotions.
- Employee role changes.
- Offboarding.
- No-change requests.

Offboarding plans calculate the revocation of all current permissions.

### 2. 🤖 AI-Assisted Request Interpretation

Users can describe an access request in natural language.

Example:

`Could you give EF-1001 the MANAGER role?`

The AI service extracts relevant information into structured fields.

Features include:
- Natural-language request interpretation.
- Structured JSON output.
- Missing-detail detection.
- Clarification questions.
- Conflict detection.
- Local validation of extracted information.

The AI model assists with interpretation but does not directly modify employee permissions.

### 3. 🔑 Intelligent Permission Planning

NeuroForge calculates permission differences between the employee's current role and the requested role.

The result is divided into:

- Grant permissions.
- Revoke permissions.
- Retain permissions.

The planning engine uses Python set operations to calculate these differences.

### 4. ⚠️ Risk Assessment

The system provides advisory risk suggestions with clear reasons.

Risk classification helps reviewers understand the potential impact of an access change.

However, risk suggestions do not replace human approval. Every applicable change still requires two approvals.

### 5. 📝 Guided Request Creation

HR can create requests using a regular form without requiring an AI provider key.

The request interface supports:

- Employee selection.
- Request title.
- Priority.
- Requester reference.
- Business unit.
- Effective date.
- Justification.
- Reporting manager.
- Assignment type.
- Draft review and activity steps.

Employee role and department information are displayed as read-only fields.

### 6. 👨‍⚖️ Dual Human Approval

Every submitted access request follows a two-approver workflow.

- Two distinct approvers review the request.
- Approval progress is tracked.
- HR can apply the change only after both approvals.
- Effective-date validation is performed during Apply.

### 7. 📜 Audit Logging

The Java backend maintains persistent audit records for request and approval activity.

This provides traceability into the access management process.

### 8. 🖥️ Employee Demo Applications

Employees can observe how their permissions affect access to different organisational applications.

NeuroForge includes five employee-facing demo applications:

| Application | Purpose |
|---|---|
| Code Repository | Demonstrates repository access permissions. |
| Project Tracker | Demonstrates project management access. |
| Team Directory | Demonstrates employee directory permissions. |
| HR Portal | Demonstrates HR-related access. |
| Finance & Expense | Demonstrates finance application access. |

Each application compares its required permission with the signed-in employee's current permissions.

The screens refresh approximately every seven seconds to reflect permission changes.

---

## 🧠 AI Planning Engine

The AI planning service is built using FastAPI and LangGraph.

Its workflow follows:

```text
Interpret Request
       |
       ▼
Retrieve Employee
       |
       ▼
Compare Permissions
       |
       ▼
Generate Access Plan
       |
       ▼
Validate and Return Draft
```

### LangGraph Responsibilities

| Stage | Responsibility |
|---|---|
| Interpret | Understand the requested employee action and target role. |
| Retrieve Employee | Obtain relevant employee information. |
| Compare Permissions | Calculate Grant, Revoke, and Retain operations. |
| Create Plan | Generate the structured access plan. |

The graph requests clarification when the employee, action, or target role is ambiguous or required records and policies are unavailable.

### Model Integration

- **Groq:** Used for natural-language interpretation.
- **OpenAI:** Supported as an optional alternative.
- **Rule-Based Processing:** Supports direct role changes and offboarding without requiring a model call.

Provider selection is explicit. The system does not silently fall back to another provider.

---

## 🧰 Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, TypeScript |
| Backend | Java 21, Spring Boot |
| AI Service | Python, FastAPI |
| Agent Framework | LangGraph |
| Database | MySQL |
| Authentication | JWT-based authentication |
| AI Providers | Groq, OpenAI (optional) |
| Build Tools | Maven, npm, pip |
| Testing | Python unittest, JavaScript syntax checks, live smoke tests |

---

## 🚀 Getting Started

NeuroForge supports three starting scenarios depending on the current development environment.

### 📋 Prerequisites

- Java 21.
- Python 3.13 (tested version).
- Node.js and npm.
- MySQL.
- Maven.
- Git.

### 1. First-Time Setup

For a new laptop or a fresh repository clone:

1. Clone the repository.
2. Install Python dependencies in `ai-service/.venv`.
3. Initialise an empty MySQL database using:
   - `database/schema.sql`
   - `database/seed.sql`
4. Build the React frontend.
5. Package the Java backend.
6. Run the portal launcher.

```bash
python start-portals.py --setup
```

Refer to the detailed [First-Time Setup Guide](START_HERE.md#first-time-setup) for the complete procedure.

### 2. Updating an Existing Installation

If you already have a working installation:

1. Stop the portal launcher.
2. Pull the latest repository changes.
3. Rebuild React.
4. Rebuild the backend JAR.
5. Restart the launcher using the saved service password.

Refer to [Update an Existing Installation](START_HERE.md#update-an-existing-installation).

### 3. Running the Portals

Once the application is installed and built, start the launcher and access the three login portals:

- HR Portal.
- Approver Portal.
- Employee Portal.

Refer to [Run the Three Login Portals](START_HERE.md#run-the-three-login-portals).

---

## 🧪 Standalone Python Planning Demo

The repository also includes a standalone Python planning form for AI planner development.

This is separate from the complete signed-in Java/MySQL workflow.

### Setup

Navigate to `ai-service/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock.txt
python -m uvicorn app.main:app --reload --port 8002
```

On Windows:

```powershell
.venv\Scripts\activate
```

Open:

- Request Form: `http://127.0.0.1:8002/`
- Interactive API Documentation: `http://127.0.0.1:8002/docs`

### Mock Mode

The default configuration uses:

`BACKEND_MODE=mock`

Mock mode:
- Uses seven synthetic employees.
- Supports manual request entry and deterministic planning.
- Does not submit, approve, apply, or persist access changes.
- Does not require an API key for regular form usage.

The standalone form does not provide production login or authentication.

---

## 🔌 API Reference

The Python planning service exposes the following endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Service status and non-secret model configuration. |
| GET | `/agent/form-options` | Employee and role choices. |
| POST | `/agent/role-change` | Generate a role-change draft. |
| POST | `/agent/offboard` | Generate an offboarding draft. |
| POST | `/agent/plan` | Interpret a message and generate a draft. |
| POST | `/agent/submit` | Revalidate a reviewed plan and request Java persistence. |

### Example: Role-Change Request

```json
{
  "employee_code": "EF-1001",
  "target_role": "MANAGER",
  "request_context": {
    "request_title": "Engineering leadership transition",
    "priority": "NORMAL",
    "requester_reference": "HR Operations (demo)",
    "business_unit": "Engineering"
  },
  "details": {
    "effective_date": "2026-11-23",
    "justification": "Leading the engineering team.",
    "manager": "EF-1002",
    "assignment_type": "PERMANENT"
  }
}
```

### Example: Natural-Language Request

```json
{
  "message": "Could you give EF-1001 the MANAGER role?",
  "use_model": true
}
```

`use_model` defaults to `false`. Set it to `true` to invoke the configured model provider.

### Submission and Validation

The `/agent/submit` endpoint accepts a reviewed plan:

```json
{
  "plan": "<reviewed plan>"
}
```

Submission also requires an `Idempotency-Key` UUID header.

Before forwarding a request to Java, the Python service:
- Fetches fresh employee and permission records.
- Recomputes the access plan.
- Validates request details.
- Checks record versions and permission changes.
- Blocks incomplete, stale, or modified plans.
- Accepts only a matching `PENDING_APPROVAL` receipt with zero of two approvals.

Java remains responsible for final authorization, atomic version checks, durable idempotency, and persistence.

---

## 🔒 Security and Access Control

NeuroForge separates AI-assisted planning from the actual execution of access changes.

### Security Responsibilities

| Component | Responsibility |
|---|---|
| Java Backend | Authentication, authorization, employee and policy data. |
| Approval Service | Two distinct approval decisions. |
| Python Planner | Interpretation, planning, and validation. |
| MySQL | Persistent requests, approvals, and audit records. |
| HR Portal | Applying approved access changes. |

### Important Security Design Decisions

- AI does not directly modify employee permissions.
- Every access change requires two human approvals.
- The authenticated requester is derived from the backend token, not from the descriptive `requester_reference` field.
- Model-generated fields undergo local validation.
- Submission revalidates the reviewed plan against fresh records.
- Provider API keys remain in the server environment.
- No real API keys should be committed to the repository.

---

## 🧪 Testing and Validation

The project includes automated tests and synthetic live model validation.

<details>
<summary><strong>Validation Results</strong></summary>

| Test | Result |
|---|---|
| Automated Python tests | 68 passed |
| Synthetic live Groq cases | 8 passed in the final run |
| JavaScript syntax check | Included in validation workflow |
| OpenAPI export | Included in validation workflow |

The live Groq cases are synthetic smoke tests, not proof of perfect natural-language understanding.

</details>

### Run Planner Tests

From `ai-service/` with the virtual environment activated:

```bash
python -m unittest discover -s tests -v
```

### Check Frontend JavaScript

```bash
node --check app/static/app.js
```

### Export OpenAPI Specification

```bash
python scripts/export_openapi.py
```

### Run Live Smoke Tests

```bash
python scripts/live_smoke.py --run
```

This runs eight synthetic fixtures through Groq using the local mock server.

Without `--run`, the script only prints the test cases.

---

## 📂 Project Structure

```text
NeuroForge/
│
├── backend/
│   ├── src/main/java/com/neuroforge/
│   │   ├── config/
│   │   ├── entity/
│   │   ├── repository/
│   │   ├── dto/
│   │   ├── service/
│   │   ├── controller/
│   │   ├── security/
│   │   └── exception/
│   │
│   ├── src/main/resources/
│   └── pom.xml
│
├── ai-service/
│   ├── app/
│   │   ├── main.py
│   │   ├── agent/
│   │   ├── services/
│   │   ├── models/
│   │   └── static/
│   │
│   ├── tests/
│   ├── scripts/
│   └── requirements.lock.txt
│
├── frontend/
│   └── src/
│       ├── api/
│       ├── components/
│       ├── pages/
│       ├── context/
│       └── types/
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── docs/
│   ├── HANDOFF.md
│   ├── BACKEND_CONTRACT.md
│   ├── BACKEND_SETUP.md
│   ├── GROQ_SETUP.md
│   ├── MODEL_SETUP.md
│   ├── live-smoke-results.json
│   └── ai-service.openapi.json
│
├── START_HERE.md
├── start-portals.py
└── README.md
```

---

## 📚 Documentation

Additional documentation is available inside the `docs/` directory.

| Document | Description |
|---|---|
| `START_HERE.md` | Initial setup, updates, and portal startup. |
| `docs/HANDOFF.md` | Project progress and teammate responsibilities. |
| `docs/BACKEND_SETUP.md` | Backend integration setup. |
| `docs/BACKEND_CONTRACT.md` | Planner-to-Java integration contract. |
| `docs/GROQ_SETUP.md` | Groq API configuration. |
| `docs/MODEL_SETUP.md` | OpenAI configuration. |
| `docs/ai-service.openapi.json` | Python service API specification. |
| `docs/live-smoke-results.json` | Saved synthetic model test results. |

---

## ⚠️ Current Limitations and Future Scope

NeuroForge is a working prototype, and some enterprise capabilities remain outside the current implementation.

| Area | Current Status |
|---|---|
| Role-change planning | Working |
| Offboarding planning | Working |
| Permission comparison | Working |
| Dual approval | Working |
| HR Apply workflow | Working |
| Audit history | Working |
| Employee demo applications | Working |
| Natural-language interpretation | Supported through configured model providers |
| Gmail notification delivery | Pending |
| Production SSO | Future work |
| Scheduled Apply | Future work |
| External IAM integrations | Future work |
| Temporary access expiry | Not implemented; temporary assignments remain draft-only |

### Additional Constraints

- ARCHIVE requests require clarification because record-retention and access semantics are not yet defined.
- The system does not maintain server-side conversation history.
- Risk classifications are demo heuristics, not an approved enterprise security policy.
- Role permission lists are treated as complete policies; separately granted entitlements and exceptions are not modelled.
- Groq availability and rate limits depend on the provider account.

---

<p align="center">
  <strong>🔐 NeuroForge</strong><br/>
  <i>Intelligent Access Management. Human-Controlled Decisions.</i><br/><br/>
  Built to make employee access changes smarter, safer, and more transparent. 🚀
</p>
