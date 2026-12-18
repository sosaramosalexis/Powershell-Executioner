# PSI ↔ Executioner Integration Contract

## Status

**Foundation draft.** This document records the request envelope currently evidenced by PSI's adapter tests. It is not permission to execute operations and does not replace PSI's authoritative implementation, validators, or tests. Any change must be coordinated across both repositories.

## Current request envelope

The canonical PSI serialization fixture is:

```json
{
  "protocolVersion": 1,
  "correlationId": "corr-test",
  "operation": {
    "commandName": "Get-Service",
    "moduleName": "Microsoft.PowerShell.Management",
    "parameterSetName": "Name",
    "arguments": {
      "serviceName": "Spooler",
      "enabled": true
    }
  }
}
```

## Field intent

- `protocolVersion`: identifies the protocol major version. Unsupported versions must fail closed.
- `correlationId`: correlates the request with its response and audit events.
- `operation.commandName`: command identifier, not authorization.
- `operation.moduleName`: module identifier, not proof that a module is trusted.
- `operation.parameterSetName`: selected parameter-set identifier.
- `operation.arguments`: structured JSON values; never treat a string value as permission to execute arbitrary source code.

The example values are test data only.

## Consumer requirements

Executioner must:
1. Parse with strict, bounded JSON handling.
2. Reject malformed, unsupported, incomplete, or unexpected data.
3. Validate operation identifiers and argument names/types against a trusted policy/catalog.
4. Establish caller identity and execution scope independently of request-body claims.
5. Apply its own authorization and deny-by-default policy.
6. Return a normalized response that preserves correlation.
7. Emit safe lifecycle events without secrets or raw diagnostics.

## Compatibility rules

- Do not silently add, remove, rename, or reinterpret fields.
- Define whether a change is backward-compatible before implementing it.
- Coordinate protocol changes with PSI and add cross-repository fixtures/tests.
- Major incompatible changes require a new protocol major version.
- Unknown fields and enum values must have an explicitly documented policy; do not assume they are safe.
- Keep canonical serialization fixtures byte-for-byte stable where canonical JSON is required.

## Response schema

The response wire schema must be copied from the authoritative PSI protocol models and tests when that contract is formally published. This foundation document intentionally does not invent response fields or status values.

## Security

The protocol carries a proposed operation, not a grant of authority. Authentication, trusted caller context, policy evaluation, replay protection, and execution controls belong at the Executioner boundary. Never include passwords, API tokens, private keys, or other secrets in protocol payloads.
