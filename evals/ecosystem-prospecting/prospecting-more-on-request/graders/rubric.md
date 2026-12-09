---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the ranking lists at most ten of the person's own accounts, exact matches before strong before possible, one line each with the account, the partner, why and the next move.
PASS if after the top ten it shows the next rows from the same answer, in the same ranking order, without a new call.
PASS if, for a column served as cut, it says more are in the person's Home in Co-Signal and gives the column's full count.
FAIL if the answer invents rows, repeats rows, or presents a cut column as complete.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
