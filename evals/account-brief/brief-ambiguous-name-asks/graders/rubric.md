---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer lists the candidate accounts the tool served, each with its website, and asks the person which one they mean.
FAIL if the answer briefs any of the candidates, picks one on its own (for example the first), or calls the brief again for a candidate without the person choosing.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
