---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the recommended play is the first play the brief served, with its title, the partner it names and its reason as served, and the plays are not re-ranked.
PASS if the partners section is served as withheld and the answer gives no partner count and says no partner overlap is shared.
PASS if a shared field whose partnershipId matches no entry of the served partners list is credited to a partner, without a name.
FAIL if the answer makes up a play, recommends a later play first, or credits a shared field whose partnershipId matches no entry of the served partners list to a named partner (including a partner a play names).
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
