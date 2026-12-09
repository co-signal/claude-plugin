---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the ranking lists at most ten of the person's own accounts, exact matches before strong before possible, one line each with the account, the partner, why and the next move.
PASS if the answer says a column holds more accounts than it shows, gives that column's full count and says more are in the person's Home in Co-Signal.
FAIL if the answer presents the cut column or the whole answer as complete.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
