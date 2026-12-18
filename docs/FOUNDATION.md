# Executioner Foundation

## 1. Mission

Build a separately deployable, secure PowerShell execution service that consumes structured operations prepared by PSI, independently verifies the request and execution context, applies policy, and executes only operations explicitly permitted by a trusted deployment.

Executioner is not a second interpreter. It is the controlled execution boundary.

## 2. Ecosystem architecture

- **PSI:** intent interpretation, command discovery, request validation, authorization at the interpretation layer, and creation of a structured operation.
- **Executioner:** independent request/context validation, execution policy enforcement, controlled PowerShell invocation, normalized result handling.
- **Reporter:** receives verifiable lifecycle events from PSI and Executioner and provides audit/search/reporting. Reporter does not execute or authorize operations.

Each component has its own repository, release lifecycle, tests, and deployment boundary. Integration happens through versioned contracts, not shared internal implementation.

## 3. Trust model

PSI is a trusted upstream component for interpretation, but its output is still untrusted input at the Executioner boundary. Executioner must independently establish:
- who is calling;
- which tenant, host, environment, and identity are in scope (where applicable);
- whether the caller is allowed to request this operation;
- whether the operation is enabled by local policy;
- whether arguments satisfy the command-specific policy;
- whether the request is fresh, correlated, and protected against replay where the transport requires it.

Never infer identity or privilege from a field supplied only inside an untrusted JSON body. Trust must be established by authenticated transport or another explicitly defined trusted mechanism.

## 4. Protocol baseline

The current PSI adapter constructs a versioned request with this canonical shape:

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

This is a protocol fixture demonstrating serialization, not a promise that every command or argument is permitted. The exact request and response schemas, validation rules, compatibility policy, and error semantics must be kept aligned with PSI's implementation and tests. Do not independently invent or silently change wire fields in this repository.

Initial protocol rules:
- Reject unsupported protocol versions.
- Reject malformed JSON, unexpected shapes, missing required fields, and invalid values.
- Treat command/module/parameter-set identifiers as data to validate against trusted catalog/policy, not as permission.
- Never accept arbitrary script text as a substitute for a structured operation.
- Preserve correlation identifiers through every response and event.
- Normalize public errors; do not leak stack traces, host paths, credentials, or raw exception details.

## 5. Execution safety model

Execution is disabled by default during foundation work. Build in layers:

1. **Protocol-only:** parse and validate requests; no process creation.
2. **Policy engine:** resolve operation allowlists, parameter constraints, environment scope, and authorization decisions; still no PowerShell execution.
3. **Fake executor:** exercise success, denial, timeout, cancellation, and failure paths through a deterministic fake.
4. **Isolated execution prototype:** only after threat modeling and explicit review; run a deliberately narrow allowlisted operation in a disposable test environment.
5. **Controlled deployment:** explicit opt-in, documented identity/privilege model, host restrictions, operational monitoring, rollback, and security review.

No milestone should silently turn on unrestricted command execution. Never run a request merely because it passed JSON parsing.

## 6. Required controls

- Authentication and trusted caller context.
- Independent authorization and policy evaluation.
- Command/module/parameter allowlists with safe argument validation.
- Least-privilege process identity; avoid running as administrator/root by default.
- Timeouts, cancellation, concurrency limits, and resource controls.
- Output size limits and safe serialization.
- Secret redaction and safe public error mapping.
- Replay/idempotency protections appropriate to the transport.
- Structured, correlated audit events.
- Secure configuration and secret injection; no secrets committed to Git.
- Explicit operational kill switch and execution-disabled mode.

## 7. Reporter integration

Executioner should emit lifecycle events for at least request received, validation rejected, policy denied, execution started, execution completed, execution failed, timeout, and cancellation. Events must include correlation and event identifiers, timestamps, component and protocol versions, and a safe outcome classification. Tenant/host/actor identifiers are included only when established by trusted context and permitted by privacy policy.

Reporter is a separate consumer. Reporter availability must not cause Executioner to bypass safety checks. The event delivery mechanism, schema, signing/integrity model, retention, and delivery guarantees remain design decisions to be specified in a shared versioned event contract before production integration.

## 8. Non-goals

- Natural-language interpretation or command discovery.
- A general-purpose remote shell.
- Arbitrary script upload and execution.
- Credential vault functionality.
- Audit dashboard/report generation.
- Automatic privilege escalation.
- Multi-tenant production support before tenant isolation and threat modeling are complete.

## 9. Initial roadmap

| Stage | Deliverable | Exit condition |
|---|---|---|
| E0 | Repository foundation and architecture | Scope, trust boundaries, protocol ownership, and security principles documented. |
| E1 | Protocol models and parser | Versioned request/response models; malformed input fails closed. |
| E2 | Policy and authorization boundary | Independent trusted-context and policy checks, tested with deny-by-default behavior. |
| E3 | Fake execution adapter | Deterministic success/failure/timeout/cancellation tests; no real shell. |
| E4 | Event contract and Reporter integration | Versioned event schema and verified delivery behavior. |
| E5 | Isolated execution prototype | Threat model, explicit approval, narrow allowlist, isolated test environment. |
| E6 | Operational hardening | Deployment, secrets, monitoring, recovery, and security review documented. |

## 10. Engineering workflow

- Work on feature branches; protect `main`.
- Require CI on every supported OS before declaring a checkpoint complete.
- Test the exact same commit SHA on Ubuntu and Windows where the code is cross-platform.
- Do not advance a checkpoint when any required job fails.
- Record completed checkpoints, evidence, and next scope in `docs/CHECKPOINTS.md`.
- Keep test fixtures synthetic and free of secrets.
- Document protocol changes and compatibility impact before implementation.

## 11. Open design decisions

These must be resolved deliberately before their corresponding implementation stages:
- Supported deployment model and transport.
- Trusted identity and tenant-context mechanism.
- Initial allowlisted command catalog and parameter policy format.
- PowerShell hosting model and supported PowerShell versions.
- Runtime/framework target and support lifecycle.
- Response schema alignment with PSI.
- Event delivery, integrity, retry, and retention model with Reporter.
- Whether and how isolated execution is enabled in a deployment.

## 12. Definition of foundation complete

The foundation is complete when repository scope, trust boundaries, versioned integration ownership, execution-disabled default, staged roadmap, and security requirements are documented and reviewed. This does not mean the engine is implemented or safe for production execution.
