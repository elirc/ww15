# Trace lab

Trace assigned buyer: session id -> aggregate lookup -> policy relationship check -> offer data enriched with submitter id -> status transition -> audit. Trace unassigned buyer: session id differs -> Forbidden -> no mutation. Trace repository failure: policy succeeds -> create rejects -> trace ends before workflow and audit. The three traces correspond directly to the test cases.

Add these rows to an ordered worksheet:

| Actor or fault | Last call | Result |
|---|---|---|
| Assigned buyer | Audit | Original offer returned |
| Unassigned buyer | Lookup | Viewer refusal |
| Broker or assigned agent | Lookup | Offer refusal |
| Missing aggregate | Lookup | Not found |
| Create rejects | Create | Same error |
| Status rejects | Status | Same error, no audit |
| Audit rejects | Audit | Same error |

The rows distinguish failure location from outcome type. Draw the two guards between lookup and create, then explain why no successful later callback proves that earlier effects were rolled back. Compare your worksheet with the exact argument assertions in the runtime file.
