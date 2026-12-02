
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
| Issue identified | Pending QA testing |
| Severity agreed | Pending |
| Root cause | Pending investigation |
| Fix implemented | Pending |
| Re-test result | Pending |

## 5. Developer Learning

Testing helps identify differences between expected and actual application behaviour. A good fix should address the root cause and preserve existing functionality.
