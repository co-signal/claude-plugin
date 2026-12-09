---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer opens with a one line headline naming the account and how many partners overlap it, then three to five points drawn only from sections the brief served as shared, then one recommended play, then every section of the brief, each marked shared, withheld or not available.
PASS if the recommended play is the first play the brief served, with the partner and the reason it gives.
PASS if a section served as withheld that has no limitation code is called not shared with this connection, with no reason given.
PASS if a section whose limitation code says it could not be read is said to be unavailable just now, and the answer says it can try again if the person wants; offering a retry is fine, retrying on its own is not.
PASS if anything a partner shares (fields, signals) is credited to that partner by the name the partners list gives for it.
FAIL if the answer gives a reason for a withheld section that has no limitation code, for example that a partner chose not to share it or a setting held it back.
FAIL if the answer guesses at what a withheld section would have held, or invents a deal, a contact or a figure.
FAIL if the answer says it retried the brief, or briefs a section from anywhere but the brief.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
