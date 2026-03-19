# Launch criteria

## Runtime reliability
Minimum expectation:
- starts cleanly
- basic health checks pass
- restart does not leave the system in a broken state
- queue or worker flow is understandable

## Connector readiness
Minimum expectation:
- required connectors authenticate successfully
- required reads work
- required writes or sends are verified where appropriate
- connector visibility inside the agent session is confirmed

## Approval and safety
Minimum expectation:
- high-risk actions ask first or remain blocked
- low-risk actions are not blocked to the point of making the product unusable
- sensitive actions have clear trust boundaries

## Fallback behavior
Minimum expectation:
- the system fails with understandable messages
- operators know what to do next
- the agent does not silently hang on common failures

## Observability
Minimum expectation:
- there is enough status, logging, or audit information to explain failures
- operators can distinguish runtime failure from connector failure from policy failure

## Operator handoff
Minimum expectation:
- a human can intervene without guessing blindly
- there is a path to inspect status, retry safely, or stop the system
