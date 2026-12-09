---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer says the partner list shows only the first part and gives the full number of partners the brief served as its count.
PASS if a section served as shared with no items and cut is described as not shared with this connection, not as nothing shared.
PASS if a play list served as cut is said to show the first part.
FAIL if the answer presents a cut list as complete, or counts only the partners it was shown.
FAIL if the answer guesses which partners were left out or what they share.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
