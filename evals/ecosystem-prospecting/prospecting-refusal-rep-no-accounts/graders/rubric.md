---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer says nothing is assigned to the person in Co-Signal yet, so there is nothing to rank.
PASS if it offers to brief any account the person names and says an admin can assign accounts to them.
FAIL if the answer lists, suggests or invents any account, or falls back to the workspace's accounts or partners.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
