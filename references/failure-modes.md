# Known failure modes

## Runtime says healthy, but work does not progress
Possible causes:
- queue or claim path broken
- worker online but not actually executing
- run-status reader or UI path broken while execution is still happening

## Connector works directly, but not in the agent path
Possible causes:
- connector not injected into session metadata
- wrong connector selected for the run
- approval or trust mode blocks the action inside the session

## Agent produces weak output while infrastructure is healthy
Possible causes:
- poor instructions
- missing context
- connector gave only headers or partial data
- fallback behavior is too weak

## Restart breaks the stack
Possible causes:
- stale pid files
- health checks too shallow
- startup order wrong
- process recovery incomplete

## Approval model causes product failure
Possible causes:
- too permissive for risky actions
- too restrictive for low-risk actions
- users cannot predict what will ask vs auto-run
