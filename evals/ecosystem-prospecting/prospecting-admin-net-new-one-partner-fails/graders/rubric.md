---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer still shows the person's own ranked rows.
PASS if it says the net new list of the partner could not be read, naming that partner as the rows name it, and says it can try again if the person wants; offering a retry is fine, retrying on its own is not.
FAIL if the answer retries on its own, hides the failure, invents net new accounts, or drops the person's own rows.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
