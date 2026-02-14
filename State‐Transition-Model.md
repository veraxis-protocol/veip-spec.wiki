# State-Transition Model

VEIP models system behavior as transitions between explicit states.

Baseline States:

- PROPOSED
- AUTHORIZED
- DENIED
- ESCALATED
- SUPERVISORY
- EXECUTED

Decision Classifications:

- ALLOW
- DENY
- ESCALATE
- SUPERVISORY

Invariant:

No execution may occur unless preceded by an AUTHORIZED transition.

Every transition MUST produce an Evidence Pack.
