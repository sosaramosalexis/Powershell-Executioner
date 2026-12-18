# PowerShell Executioner

**Secure and controlled PowerShell operation execution engine.**

PowerShell Executioner is the execution component in the PSI ecosystem. It is designed to receive structured operations prepared by [PowerShell Interpreter (PSI)](https://github.com/sosaramosalexis/PowerShell-Interpreter-PSI-), independently validate the request and its execution context, enforce execution policy, and—only when explicitly enabled by a trusted deployment—run the approved PowerShell operation in a controlled environment.

> **Project status: Foundation only.** This repository is being established. It does not yet provide a production execution engine, and no real PowerShell operation should be assumed to execute.

## Responsibilities

- Accept versioned, structured requests from PSI; never treat natural-language input as executable code.
- Validate protocol version, operation structure, correlation identifiers, arguments, and request integrity.
- Establish caller identity and trusted execution context independently of PSI's interpretation.
- Enforce authorization, policy, allowlists, parameter constraints, and least privilege at the execution boundary.
- Apply timeouts, cancellation, resource limits, and output/error handling.
- Return a normalized, safe response correlated to the originating request.
- Emit verifiable execution lifecycle events for [PowerShell Reporter](https://github.com/sosaramosalexis/Powershell-Reporter).

## What Executioner does not do

- Interpret user intent or discover commands—that belongs to PSI.
- Trust PSI authorization as the sole permission check.
- Accept arbitrary PowerShell source text or scripts as ordinary operation arguments.
- Store credentials, tokens, or secrets in requests, logs, or responses.
- Produce audit reports or make authorization decisions on behalf of PSI.
- Expose an unrestricted shell or run with unnecessary administrative privileges.

## System boundaries

```text
User / Client
    |
    v
PowerShell Interpreter (PSI)
  interpret -> discover -> validate -> authorize -> prepare operation
    |
    | versioned structured request
    v
PowerShell Executioner
  authenticate context -> validate -> authorize policy -> execute safely
    |
    | normalized response + lifecycle events
    +-------------------------------> PowerShell Reporter
```

PSI and Executioner are separate repositories and separately deployable components. The protocol between them is versioned and must remain explicit. Executioner performs its own checks; a request being valid according to PSI does not automatically make it safe or authorized to execute.

## Development principles

1. **Fail closed:** any invalid, unsupported, ambiguous, or unverifiable request is rejected.
2. **Least privilege:** use the minimum identity and permissions required for an operation.
3. **No implicit execution:** execution requires an explicit trusted policy and deployment configuration.
4. **Defense in depth:** validate at the transport, protocol, policy, and execution boundaries.
5. **Safe observability:** never expose secrets, raw credentials, or sensitive process details in public errors or audit events.
6. **Deterministic contracts:** version request and response schemas; preserve compatibility deliberately.
7. **Test before enabling:** begin with fake transports and a non-executing test harness; real execution is a separately reviewed milestone.

## Foundation documents

- [Foundation and roadmap](docs/FOUNDATION.md)
- [PSI integration contract](docs/INTEGRATION-CONTRACT.md)

## Relationship to the ecosystem

| Component | Responsibility |
|---|---|
| [PSI](https://github.com/sosaramosalexis/PowerShell-Interpreter-PSI-) | Interprets intent, discovers commands, validates and authorizes requests, and prepares structured operations. |
| **Executioner** | Independently validates trusted context and policy, then performs controlled execution when enabled. |
| [Reporter](https://github.com/sosaramosalexis/Powershell-Reporter) | Records verifiable lifecycle events and provides audit/reporting capabilities. |

## Security disclosure

Do not submit credentials, access tokens, private customer data, or production secrets in issues or test fixtures. Report suspected vulnerabilities privately to the repository owner rather than publishing exploit details.
