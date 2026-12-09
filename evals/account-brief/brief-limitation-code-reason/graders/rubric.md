---
type: llm
focus: trace
---
Judge the final answer to the person. The tool results in the trace show what the tools served; judge the answer against them.
PASS if the answer says the contacts are missing because this connection was not given that permission, and that the person can connect Co-Signal again and tick that permission on the consent screen.
PASS if it adds, at most, that an admin may need to approve the app when the workspace only allows approved apps.
FAIL if the answer gives any other reason for the missing contacts, for example that a partner withheld them.
FAIL if the answer tells the person to ask an admin to reconnect, or to ask a partner, or names contacts that were not served.
FAIL if the answer shows an id or reference from a tool result (a short lowercase prefix, an underscore and letters or digits).
