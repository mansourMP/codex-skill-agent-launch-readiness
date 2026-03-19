# Review examples

## Example: GO WITH FIXES TRACKED
Decision:
- `GO WITH FIXES TRACKED`

Reasoning:
- runtime is stable for the intended internal pilot
- required connectors work in session
- approvals are safe enough
- logging exists
- there are known UI rough edges, but they are not launch blockers for the limited rollout

Tracked fixes:
- improve status clarity
- reduce onboarding confusion
- improve one non-critical connector path

## Example: NO-GO
Decision:
- `NO-GO`

Reasoning:
- runtime health is inconsistent after restart
- one required connector works directly but fails inside the session
- no clear operator handoff exists when runs stall
- intended launch scope is first external users, which is too broad for the current state

## Example: GO
Decision:
- `GO`

Reasoning:
- runtime is stable for the intended launch scope
- required connectors work end-to-end
- approvals are coherent
- fallback behavior is understandable
- operators can inspect, retry, and intervene without guesswork
