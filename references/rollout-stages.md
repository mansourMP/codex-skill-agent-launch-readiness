# Rollout stages

## Private builder testing
Acceptable:
- known rough edges
- manual recovery steps
- partial observability

Not acceptable:
- unsafe destructive actions
- completely opaque failures

## Internal team pilot
Acceptable:
- some tracked issues
- documented operator workarounds
- narrower connector support

Not acceptable:
- frequent unrecoverable failures
- approvals that confuse normal internal users

## First external users
Acceptable:
- stable core workflow
- clear approval model
- understandable fallback behavior
- operators can respond to incidents

Not acceptable:
- core connector failures
- unclear go/no-go boundaries
- no operator handoff path

## Broader public launch
Acceptable:
- repeated successful use in smaller rollout stages
- reliable observability
- predictable approvals and failure handling

Not acceptable:
- internal-only assumptions
- hidden operational complexity that normal users will hit immediately
