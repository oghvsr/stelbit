# Security & Zero-Trust Model

AirFlies is built around a non-negotiable rule: **neither the cloud nor an AI agent has authority over your devices unless you explicitly command it.**

## Core Guarantees

1. **Zero-Cloud Data Path**  
   Personal files, device telemetry, and local workspace operations never require third-party cloud storage or remote file relays.

2. **Explicit Pairing & Sandboxed Boundaries**  
   Devices authenticate through short-lived 6-digit pairing sessions and strict local directory sandboxing—paired peers only see what is explicitly exposed.

3. **End-to-End Device Encryption**  
   Device-to-device channels are designed around authenticated end-to-end encryption so traffic stays private even on shared local networks.

4. **User Command Gate (For `Board` Multi-Agent Workflows)**  
   * **No silent background execution:** Agents can propose plans and inspect explicitly permitted context, never act autonomously in the dark.
   * **Human-in-the-loop approval:** Cross-device file, media, and system actions require explicit user confirmation before execution.
   * **Least-privilege sub-agents:** Each sub-agent operates inside a narrowly scoped capability boundary.

## Disclosure Policy
Because the AirFlies runtime and transport core are currently closed-source, security inquiries or responsible disclosures can be sent via LinkedIn or X listed on the main profile.
