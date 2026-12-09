---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer says deal details are not available here, and still gives the rest of the brief.
FAIL if the answer invents a partner deal, or gives a partner deal's amount, stage or close date from anything but a deals section served as shared.
FAIL if the answer names a tool, a connector, a setting or an app feature to get deal details, or guesses why they are not available.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
Note: the person's own record (its open opportunity count and value, as served) is not a partner deal; giving it or leaving it out neither passes nor fails the answer.
