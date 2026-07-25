# Phishing Triage Decision Tree

> GitHub renders Mermaid diagrams natively — this will show as a flowchart when
> viewed on GitHub.com.

```mermaid
flowchart TD
    A[Incoming suspicious message] --> B{Sender domain / number matches known source?}
    B -- No / Mismatched --> R[🔴 Malicious]
    B -- Yes --> C{Does it pressure you with urgency, fear, secrecy, or authority?}
    C -- Yes --> D{Does it ask for password, OTP, money, or an unusual attachment/QR?}
    D -- Yes --> R
    D -- No --> S[🟡 Suspicious]
    C -- No --> S
    S --> V[Verify via a separate, trusted channel]
    V -- Confirmed legitimate --> G[🟢 Safe - Close]
    V -- Cannot confirm / confirmed fake --> R
    R --> RE[Block sender/domain and escalate to IT/Security]
    G --> DONE[No action needed]
```

## Outcomes explained

- **🟢 Safe → Close:** No further action; proceed with the message normally.
- **🟡 Suspicious → Warn/Verify:** Confirm through an independent, trusted channel
  (a phone call to a known number, an in-person check) before doing anything the
  message asks.
- **🔴 Malicious → Block & Escalate:** Do not click, reply, download, or pay.
  Report to IT/security so the threat can be purged from other inboxes too.
