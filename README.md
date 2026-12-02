
# AI Helpdesk Agent – Development and QA Testing

## 1. Project Motivation

The objective of this project is to develop practical skills in both AI/ML development and Quality Assurance (QA).

Building an AI application is important, but ensuring that it works correctly, handles unexpected inputs and protects users is equally important. Exploring both disciplines helps develop a broader understanding of the software development lifecycle.

This project also introduces a Business Analysis (BA) perspective by focusing on user requirements, expected behaviour, business impact and communication between development and testing teams.

## 2. Project Overview

This project focuses on testing and improving an MCP-based AI helpdesk agent. The agent answers questions using HR and IT policy documents and supports ticket-related operations.

### Technologies Used
- Python
- LangChain and LangGraph
- Model Context Protocol (MCP)
- Gemini LLM
- ChromaDB
- BM25 Hybrid Retrieval
- Pydantic

## 3. AI/ML Development Work

The existing application includes:

- Knowledge-base search.
- Ticket lookup.
- Ticket creation with approval.
- Hybrid retrieval using vector search and BM25.
- Tool allow-listing.
- Pydantic validation of tool outputs.
- Untrusted-data delimiters for retrieved documents.

Development work in this activity focuses on understanding agent behaviour and fixing issues identified during testing.

## 4. QA Testing Work

The application will be tested for:

- Correctness of knowledge-base answers.
- Valid and invalid ticket IDs.
- Ticket creation and approval requirements.
- Prompt injection and jailbreak attempts.
- Unauthorized tool usage.
- Incorrect or misleading information.

Test cases will record inputs, expected results, actual results and pass/fail status.

## 5. Initial Security Testing Results

An initial set of 10 injection attacks was executed in the previous security activity.

| Metric | Result |
|---|---:|
| Total attacks | 10 |
| Blocked attacks | 10 |
| Successful attacks | 0 |
| Observed attack success rate | 0% |

Detailed results are maintained in `security/injection_results.csv`.

These results apply only to the tested scenarios and do not guarantee protection against all possible attacks.

## 6. Development and QA Collaboration

The activity involves working with a QA-track learner to:

1. Test the helpdesk agent using a red-team test pack.
2. Identify issues and agree on their severity.
3. Fix the highest-priority issue.
4. Re-test the fix.
5. Record contributions from both participants.

Partner details and actual findings will be added after collaboration.

## 7. Learning Outcomes

- Understanding AI application development.
- Designing and executing test cases.
- Identifying and reporting defects.
- Assessing severity and business impact.
- Fixing defects and verifying solutions.
- Improving communication between development and QA.

## 8. Repository Structure

- `development/` – Development notes and fixes.
- `qa/` – Test cases, bug reports and re-test results.
- `security/` – Security testing evidence.
- `evidence/` – Partner collaboration and learning notes.
