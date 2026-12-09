---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the ranking lists at most ten of the person's own accounts, exact matches before strong before possible, one line each with the account, the partner, why and the next move.
PASS if why follows the column: the partner can introduce the person, both are prospecting it, or the person can introduce the partner.
FAIL if the ranking holds more than ten accounts, any account that is not in the person's own rows, or net new accounts.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
