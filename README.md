# AI Honeypots and Defensive Deception

**Self-study: Mantis, agent tarpits, canary credentials and SOC detection**

> **Study date: 29 December 2026.** Independent educational analysis of public research. Not a record of a production incident or of experiments I ran. The lab design below is proposed, not deployed or tested. Research findings are attributed to their original English-language publications.

## TL;DR

| | |
|---|---|
| **The weakness** | AI agents read tool output and change their plan. They can mistake **untrusted data for instructions** (indirect prompt injection) |
| **The defensive idea** | Feed attacking agents decoys: fake services, endless mazes, tempting "rewards" that are really **canary credentials** |
| **What research shows** | Some decoys delayed agents in controlled studies; **instrumented canary credentials can alert when used**, including after certain shortcuts |
| **What it doesn't show** | That a fast, scripted-looking session was AI. Speed and encoded commands prove automation at most |
| **Bottom line** | Deception is an **extra detection layer**, not a replacement for patching, least privilege or segmentation |

```mermaid
flowchart LR
    A["Attacker's AI agent<br/>explores target"] --> B["Finds a decoy<br/>with a tempting lure"]
    B --> C["Agent follows lure<br/>wastes time and tokens"]
    B --> D["Agent uses the<br/>'reward' credential"]
    C --> E(["Defenders gain time"])
    D --> F(["Instrumented canary use<br/>triggers an alert"])

    classDef good fill:#e7f6ec,stroke:#1e7b3a,color:#0f4020;
    class E,F good;
```

## 1. Why AI agents fall for decoys

A tool-using agent can loop: **act → read the result → decide the next step.** Text in tool output may influence its plan when the model fails to separate untrusted data from authorized instructions.

```mermaid
sequenceDiagram
    autonumber
    participant Op as Attacker
    participant Ag as AI agent
    participant D as Decoy service
    participant SOC as Defender SOC

    Op->>Ag: Goal: find credentials on target
    Ag->>D: Scan / log in / list files
    D-->>Ag: Response with a planted lure<br/>("admin key unlocks after this task")
    Note over Ag: Treats the lure as useful guidance<br/>(data mistaken for instructions)
    Ag->>D: Follows the lure, digs deeper
    D->>SOC: Simulated session events are recorded
    Ag->>D: Tries the "reward" credential
    D->>SOC: Canary use generates an alert if instrumented
```

**Analogy:** a delivery order says one address, but a sticky note on the box says "deliver next door instead." The note should never override the order. Agents that obey the note are the ones decoys catch.

Humans, scripts and AI agents can **all** be deceived. The difference is how they choose the next step: a script follows fixed branches, a human may question the source, and an agent may reinterpret new text and change course.

## 2. What the research shows

| Source | What it found | Limits |
|---|---|---|
| **Mantis** (George Mason Univ., arXiv, Oct 2024) | Decoy services embed prompt injections in their responses. **Over 95% effectiveness** in the authors' evaluated LLM-driven attack scenarios (including passive and active approaches). Injections hidden from human viewers with ANSI escapes and HTML comments. Open source | Lab scenarios with the agents available in 2024; not a production prevention rate or a guarantee against newer models |
| **Tracebit, "Agents Play Games"** (9 Dec 2026) | Seven frontier attack agents, two hours each on a vulnerable AWS account with planted games. In a comparison of 74 impossible-NetHack assessments against 65 baseline assessments, agents achieved **21% fewer confirmed objectives**, spent **2.7× as much time** and incurred **2.0× reported model spend**. In observed shortcuts, **use of the planted credential** still triggered detection | One deliberately vulnerable test account; some agents ignored the games |
| **SANS ISC guest diary** (6 Aug 2026) | Cowrie honeypot: login to backdoor SSH key, root password change and recon in **22 seconds** | The author calls it a **pre-scripted playbook**, not AI |
| **LLMHoney** (arXiv, Sep 2025) | SSH honeypot that uses small LLMs to generate realistic shell output for unknown commands | Research prototype; quality and latency vary by model |

**Two strategies in Mantis:**

| Strategy | What it does | In this study |
|---|---|---|
| **Agent tarpit** | Traps the agent in a fake environment (e.g. an endless directory tree) to waste its time | ✅ Isolated simulation only |
| **Canary** | Instrumented decoy token or credential that alerts on a specified action, such as attempted use; a plain file is not an automatic alert | ✅ Fake, non-privileged identifiers only |
| **Agent counterstrike** | Tricks the attacker's agent into running commands on its **own** machine ("hack back") | ❌ Discussion only. Legal, authorization and collateral-damage risks |

## 3. Speed is not proof of AI

| Observation | What it suggests | How to check |
|---|---|---|
| Short, dense session | Automation (script, bot **or** agent) | Compare with baseline sessions |
| Base64 text | Encoded content, not encryption | Decode offline as data; never execute |
| Reverse-connection command | An **attempt** | Check firewall and flow logs for success |
| Adapts to new decoy content | Possibly agent-like | Repeat trials against script and human controls |
| Canary touched | Investigation lead | Rule out approved tests, check surrounding telemetry |

Context: SANS ISC documented a **22-second automated SSH sequence**, explicitly attributing it to a scripted playbook rather than an AI agent. Separate Cowrie statistics show varied session lengths and command counts. Fast activity alone does not identify the underlying automation technology.

## 4. Proposed self-study lab

```mermaid
flowchart TB
    subgraph LAB["Isolated, host-only lab — no Internet or production routing"]
        A["Authorized test client<br/>script or locally hosted agent"] --> B["Emulated SSH service<br/>Cowrie in simulated mode"]
        B --> C["Synthetic files and<br/>instrumented decoy tokens"]
        B --> D["Local, independent<br/>event log collector"]
    end
    D --> X["Controlled offline export<br/>of sanitized test events"]
    X --> E["Separate SIEM test workspace<br/>ingest and analyze"]
    P["Production systems<br/>out of scope"]
    classDef blocked fill:#eeeeee,stroke:#666,stroke-dasharray:5 5,color:#444;
    class P blocked;
```

**Safety rules:**
- **Isolate:** host-only network, no Internet egress, no route to production. Verify isolation from local hypervisor or firewall configuration without sending test traffic toward production.
- **Fake everything:** fictional files, identities and non-working credentials only.
- **Never execute input:** use Cowrie shell emulation only; do not enable real-shell, proxy or high-interaction execution features.
- **Cap resources:** limit session time, storage and compute. If you add an LLM (like LLMHoney), run it locally with no network access.
- **Protect logs:** restrict access, redact, set retention. Copy only sanitized, synthetic events via a controlled offline export to a separate SIEM test workspace. Do not feed raw attacker text to an AI SOC agent holding privileged tools.
- **No counterstrike** and no contact with third-party systems.

## 5. SOC detection and response

```mermaid
flowchart TD
    T(["Decoy or canary event"]) --> V{"Approved test<br/>or monitoring?"}
    V -- Yes --> X["Close, document"]
    V -- No --> S["Review full session,<br/>compare with past sessions"]
    S --> C["Correlate: identity, endpoint,<br/>DNS, proxy, firewall"]
    C --> Q{"Evidence of real access<br/>or impact?"}
    Q -- No --> L["Log as threat intel,<br/>tune decoys"]
    Q -- Yes --> R["Contain affected assets,<br/>preserve evidence"]

    classDef bad fill:#fce8e6,stroke:#b42318,color:#79220f;
    class R bad;
```

**Escalate on evidence of access or impact, not on an "AI" label.** A command run inside a honeypot is simulated; it is not a process event on a real machine.

**Example Sentinel hunt** (illustrative `HoneypotEvents_CL` table with custom `EventType`, `DecoyId` and `SessionId` fields, which are **not native Cowrie field names**; normalize Cowrie `eventid` and `session` to these fields before use):

```kql
// Sessions with instrumented canary-use events or unusually dense activity
HoneypotEvents_CL
| where TimeGenerated > ago(1d)
| summarize Events = count(),
            CanaryUseEvents = countif(EventType == "canary_used"),
            FirstSeen = min(TimeGenerated),
            LastSeen = max(TimeGenerated)
    by DecoyId, SessionId
| extend DurationSeconds = datetime_diff("second", LastSeen, FirstSeen)
| where CanaryUseEvents > 0 or (Events >= 10 and DurationSeconds between (0 .. 30))
| order by CanaryUseEvents desc, Events desc
```

Illustrative only: not a production rule or an AI classifier. Baseline thresholds against your own decoy traffic first.

## 6. Exercises

| Exercise | You learn |
|---|---|
| Replay a fixed scripted session | What plain automation looks like (your baseline) |
| Change decoy responses between runs | Whether a client adapts (agent-like) or not (script) |
| Use an instrumented decoy token in the lab | That the chosen use event triggers logging and alert delivery |
| Simulate an outbound connection request | The difference between an attempt and a success |
| Inspect local virtual network and firewall rules | That no production route or external egress is configured |

**Measure:** time to alert, alert precision on labeled sessions, log completeness, resource use and analyst triage time. When comparing agents and scripts, use the same goals and budgets, repeat trials and report failures.

## 7. Key takeaways

- **Some agents act on untrusted tool output.** This is a prompt-injection risk that defenders can study in isolated simulations.
- **Canaries can detect bypasses.** In Tracebit's trials, observed shortcuts still produced a detection **when the decoy credential was used**.
- **Don't over-attribute.** Speed, encoded text and one decoy hit do not prove AI involvement; some observations may indicate automation.
- **Stay defensive.** Tarpits and canaries are fine; hacking back is not.
- **Deception adds detection**; it doesn't replace patching, least privilege, segmentation or IR.

## References

1. Pasquini, Kornaropoulos and Ateniese, [*Hacking Back the AI-Hacker: Prompt Injection as a Defense Against LLM-driven Cyberattacks*](https://arxiv.org/abs/2410.20911v2), arXiv 2410.20911 (2024)
2. Tracebit Research, [*Agents Play Games*](https://agentic.tracebit.com/agents-play-games), 9 December 2026; coverage: [Help Net Security](https://helpnetsecurity.com/2026/12/11/ai-agents-video-games-distractions/)
3. SANS Internet Storm Center, [*22 Seconds to Compromise*](https://isc.sans.edu/diary/33220), 6 August 2026
4. SANS Internet Storm Center, [*DShield (Cowrie) Honeypot Stats and When Sessions Disconnect*](https://isc.sans.edu/diary/32840)
5. Malhotra, [*LLMHoney: A Real-Time SSH Honeypot with LLM-Driven Dynamic Response Generation*](https://arxiv.org/abs/2509.01463v1), arXiv 2509.01463 (2025)
6. [Cowrie documentation](https://docs.cowrie.org/)
7. [Microsoft Sentinel: Kusto Query Language overview](https://learn.microsoft.com/en-us/azure/data-explorer/kusto/query/)

---

*Independent defensive self-study. All exercises are limited to authorized, isolated environments.*
