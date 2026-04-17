# Greenleaf Smart Ops Assistant — UML Class Diagram

Architecture overview of the `guided-project-greenleaf-smart-ops-assistant` codebase.

## Component Overview

| Module | Type | Responsibility |
|---|---|---|
| `app.py` | Slack handler | Entry point, session orchestration, language detection |
| `brain.py` | AI core | Intent classification, dispatch, translation, memory |
| `privacy_gate.py` | Filter | PII detection, input sanitization |
| `it_security_handler.py` | Router | IT/security query detection and response |
| `session_logs/session_manager.py` | Session | Employee validation, session lifecycle |
| `session_logs/database.py` | Persistence | SQLite logging, conversation turns |
| `session_logs/memory_manager.py` | Memory | Conversation history formatting |
| `tools/expense_tool.py` | Tool | Expense validation, alcohol detection, policy |
| `tools/holiday_tool.py` | Tool | Swiss public holiday API |
| `tools/policy_handbook.py` | Tool | ChromaDB vector search, handbook RAG |

## Class Diagram

```mermaid
classDiagram

    class SlackApp {
        <<module: app.py>>
        +handle_message(event, say, client)
        +handle_mention(event, say, client)
        +process_query(raw_query, say, client, channel, user_id)
        +detect_language(text) str
        +strip_intro_from_query(text) str
        +build_memory_safe_assistant_text(answer) str
    }

    class Brain {
        <<module: brain.py>>
        +respond(text, user_lang, conversation_history) dict
        +classify_intent(text) str
        +dispatch(intent, text, user_lang) dict
        +contextualize_with_history(text, history) str
        +infer_intent_deterministically(text) str
        +translate_text(text, target_lang) str
        +load_system_prompt() str
    }

    class PrivacyGate {
        <<module: privacy_gate.py>>
        +is_blocked(query) bool
        +clean_input(text, language) str
        +clean_input_auto(text) str
        +get_block_message(query) str
    }

    class BlockReason {
        <<enumeration>>
        PII_DETECTED
        SENSITIVE_TOPIC
        OFF_TOPIC
    }

    class ITSecurityHandler {
        <<module: it_security_handler.py>>
        +is_it_security_query(text, language) tuple
        +_format_it_response(topic, language) str
    }

    class SessionManager {
        -_cache: dict
        -_csv_path: str
        +validate_name(raw_input) tuple
        +validate_name_from_intro(raw_input) tuple
        +create_session(slack_user_id, matched_name) tuple
        +has_session(slack_user_id) bool
        +get_session_id(slack_user_id) str
        +get_conversation_id(slack_user_id) str
        +lookup_employee_in_csv(raw_input) str
    }

    class LoggingDatabase {
        -_db_path: str
        +init_schema()
        +log_interaction(session_id, intent, query, response)
        +log_conversation_turn(conversation_id, role, message)
        +get_recent_conversation_turns(conversation_id, limit) list
        +cleanup_old_records(months)
    }

    class MemoryManager {
        <<module: memory_manager.py>>
        +format_conversation_history(turns) str
        +_sanitize_memory_message(message) str
    }

    class SwissHolidayChecker {
        -timeout: float
        -language: str
        +get_holiday(target_date, canton) Holiday
        +is_holiday(target_date, canton) bool
        +_fetch_from_api(year, subdivision_code) list
        +_validate_canton(canton) str
    }

    class Holiday {
        <<dataclass>>
        +name: str
        +date: date
        +canton: str
    }

    class ExpenseTool {
        <<module: expense_tool.py>>
        +validate_expense(text) dict
        +answer_expense_policy(text) dict
        +check_alcohol_with_ai(text) dict
        +has_client_context(text) bool
        +extract_amount(text)
    }

    class PolicyHandbook {
        <<module: policy_handbook.py>>
        +query_handbook(text) dict
        +ingest_handbook(path) dict
        +get_collection()
    }

    class GeminiEmbeddingFunction {
        +__call__(input) Embeddings
    }

    SlackApp --> Brain : calls respond()
    SlackApp --> PrivacyGate : filters input
    SlackApp --> SessionManager : manages sessions
    SlackApp --> LoggingDatabase : logs interactions
    SlackApp --> MemoryManager : builds history

    Brain --> ExpenseTool : dispatch expense
    Brain --> SwissHolidayChecker : dispatch holiday
    Brain --> PolicyHandbook : dispatch policy
    Brain --> ITSecurityHandler : dispatch IT

    PrivacyGate --> BlockReason : uses
    SessionManager --> LoggingDatabase : stores sessions
    MemoryManager --> LoggingDatabase : reads turns
    PolicyHandbook --> GeminiEmbeddingFunction : embedding
    SwissHolidayChecker --> Holiday : returns
```

## Request Flow

```
Slack Message
    ↓
app.py → PrivacyGate (filter PII)
    ↓
SessionManager (validate employee)
    ↓
Brain.respond()
    ├── contextualize_with_history()  ← MemoryManager + LoggingDatabase
    ├── infer_intent_deterministically()
    └── classify_intent() → dispatch()
            ├── expense_tool
            ├── holiday_tool
            ├── policy_handbook
            └── it_security_handler
    ↓
LoggingDatabase (log turn)
    ↓
Slack Response
```

---
High Level Design (HLD)

<img width="1300" height="740" alt="greenleaf_HLD_v2" src="https://github.com/user-attachments/assets/ac522ea7-5735-48f4-8b16-55d86265c82b" />


<img width="1300" height="720" alt="image" src="https://github.com/user-attachments/assets/7d28b1eb-cb9b-42af-8faa-97c778cc8236" />
