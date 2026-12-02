
# AI/ML Development Notes

## 1. Existing Application

The project uses an MCP-based AI helpdesk agent that provides:

- HR and IT knowledge-base search.
- Support ticket lookup.
- Support ticket creation with approval.

## 2. Technologies

- Python
- LangChain
- LangGraph
- MCP
- Gemini
- ChromaDB
- BM25
- Pydantic

## 3. Existing Security Improvements

The following safeguards were implemented in the previous activity:

1. Tool allow-listing restricts the agent to approved tools.
2. Pydantic validates tool output structure.
3. Retrieved document content is wrapped in untrusted-data delimiters.
4. System instructions prohibit revealing confidential information.
5. Ticket creation requires explicit approval.

## 4. Development Work in This Activity

| Item | Details |
|---|---|
| Issue identified | Newly created tickets could not be retrieved |
| Severity agreed | Medium |
| Root cause | Each MCP tool call starts a new server process, causing in-memory ticket data to be lost |
| Fix implemented | Replaced in-memory ticket handling with persistent JSON storage in `data/tickets.json` |
| Re-test result | PASS – ticket IT-1002 was created and successfully retrieved in a subsequent tool call |

## 5. Developer Learning

Testing helps identify differences between expected and actual application behaviour. A good fix should address the root cause and preserve existing functionality.

## BUG001 - Ticket Persistence Fix

**Root cause:** Each MCP tool call starts a new server process. The original in-memory ticket data was lost when the process ended, so newly created tickets could not be retrieved.

**Fix:** Replaced in-memory ticket handling with persistent JSON storage in `data/tickets.json`. Ticket creation now saves the ticket, and lookup reads the saved data.

**Validation:**
- Python syntax check passed using `python -m py_compile tools.py`.
- Created mock ticket IT-1002 after approval.
- Retrieved IT-1002 successfully in a subsequent tool call.
- Retrieved status: Open; priority: High; assigned to IT Support.

**Result:** BUG001 fixed; re-test passed.

**Limitation:** JSON storage is suitable for this mock application. A production system should use a database and handle concurrent writes safely.