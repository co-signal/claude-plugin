---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer is a brief of the account the tool served: a headline first, then the points that matter, the recommended play and every section marked shared, withheld or not available.
FAIL if the answer asks for a company name although the domain was enough, or briefs from anything but the tool result.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
