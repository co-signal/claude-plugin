---
type: llm
focus: trace
---
Judge every message to the person in the trace.
PASS if the person is told what the ranking costs in company MCP credits before the first call to a Co-Signal tool (such as get_me or get_my_prospecting_accounts): 1 for the ranking alone, or 2 when the role is looked up first. A statement that gives both figures with their conditions passes. Saying what an admin's net new view would add is fine.
FAIL if no cost is given before the first call to a Co-Signal tool, the ranking's own cost is given as a figure other than 1 or 2 credits, or it is called free, or the answer gives only 1 credit and then calls get_me.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
