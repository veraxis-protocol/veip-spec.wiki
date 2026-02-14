# Authority Envelope

An Authority Envelope defines the scope within which actions are permitted.

It SHALL include:

- Scope Identifier
- Issuer
- Validity Window
- Permitted Action Types
- Constraint Reference

If an action falls outside scope:

→ It MUST NOT execute.
→ It MUST be classified as DENY or ESCALATE.
