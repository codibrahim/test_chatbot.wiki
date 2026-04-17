# Greenleaf Smart Ops Assistant — High Level Design (v2)

Updated: 2026-04-17 | Based on: `gabryela-error-handling` branch (PR #112 + PR #113)

## What changed from v1

| Component | Status | Notes |
|---|---|---|
| `session_logs/` | ✅ New (Week 4) | SessionManager, LoggingDatabase, MemoryManager |
| `it_security_handler.py` | ✅ New (Week 4) | IT routing, keyword detection |
| `expense_tool.py` | 🔄 Updated (Week 4) | Reliability-first logic, AI alcohol detection |
| `brain.py` | 🔄 Updated (Week 4) | Contextual routing, session memory, deterministic intent |
| `app.py` | 🔄 Updated (Week 4) | Language adaptation, inline name detection |

## Architecture Diagram

```mermaid
flowchart TD
    Employee["GreenLeaf Employee"]

    subgraph Agent["AI Agent · Render.com"]
        APP["**app.py — Slack**\nSocket Mode · session mgmt · language detection"]
        PG["**privacy_gate.py — Privacy Gate**\nPII masking · injection blocking"]
        BRAIN["**brain.py — Router + Gemini 2.5 Flash**\nIntent classifier · tool dispatch · contextual routing · session memory"]

        subgraph SL["session_logs/ (Week 4)"]
            SM["SessionManager\nemployee validation · session lifecycle"]
            DB["LoggingDatabase\nSQLite · interactions · conv. turns"]
            MM["MemoryManager\nhistory formatting · sanitize"]
            GDB[("greenleaf.db\nSQLite · data/")]
        end

        subgraph Tools["Tools"]
            PH["**policy_handbook.py**\nRAG · Chroma DB"]
            PW["**policy_wellbeing.py**\nFAISS → LLM · Ombudsman"]
            HT["**holiday_tool.py**\nOpenHolidays API"]
            ET["**expense_tool.py**\nPython rules · → LLM"]
            IT["**it_security_handler.py** *(new)*\nIT routing · keyword detection"]
        end

        CHROMA[("CHROMA DB\nvector_store/")]
        FAISS[("FAISS\nin-memory")]
    end

    GEMINI["GEMINI LLM\nexternal API"]

    Employee -->|request| APP
    APP -->|answer| Employee
    APP --> PG
    PG --> BRAIN
    BRAIN --> PH
    BRAIN --> PW
    BRAIN --> HT
    BRAIN --> ET
    BRAIN --> IT
    PH --> CHROMA
    PW --> FAISS
    BRAIN <-->|session memory| SL
    APP <-->|session mgmt| SL
    DB --- GDB
    BRAIN -->|classify · translate| GEMINI
    ET -->|alcohol check| GEMINI
    HT -.->|holiday data| GEMINI
```

## Request Flow

```
Slack Message
    ↓
app.py
  ├── SessionManager → validate employee name (inline or prompt)
  ├── MemoryManager  → load last 5 conversation turns
  └── PrivacyGate    → PII masking · injection blocking
    ↓
brain.py
  ├── contextualize_with_history()  → rewrite short follow-ups into standalone queries
  ├── infer_intent_deterministically() → bypass LLM for clear expense signals
  └── classify_intent() → dispatch()
        ├── policy_handbook  → ChromaDB RAG
        ├── policy_wellbeing → FAISS RAG → LLM
        ├── holiday_tool     → OpenHolidays API
        ├── expense_tool     → rules + LLM alcohol check
        └── it_security_handler → keyword detection
    ↓
LoggingDatabase → log turn (role, message, timestamp)
    ↓
Slack Response (translated to user's language)
```

## Key Design Decisions (Week 4)

| Decision | Rationale |
|---|---|
| Deterministic expense routing | Bypass LLM for 2+ expense keyword matches — reduces latency + hallucination |
| SHA256 conversation_id | Privacy: hashed from name+period, not readable string |
| Session language ≠ message language | Prevents French session forcing English on multilingual turns |
| Memory sanitization | Strip `_Source:` and `[DEBUG` before sending history to model |
| Inline name detection | `validate_name_from_intro()` avoids double-greeting on first message |

---
*Architecture by: Powercoders-Bootcamp team · Lausanne · Spring 2026*
