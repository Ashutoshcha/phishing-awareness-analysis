# Phishing Awareness Analysis

**DecodeLabs Cybersecurity Virtual Internship — Project 3**
**Role simulated:** Cybersecurity Analyst (Detection Phase)
**Author:** Ashutosh Chauhan | B.Tech CSE, IPEC Ghaziabad (AKTU)

## Objective

Real attackers don't need to break a firewall if they can convince a human to click a
link, open a file, or hand over a password. This project studies that "human layer"
of security. I analyzed sample phishing/smishing messages, tagged every suspicious
element, and turned my findings into a reusable **non-expert triage checklist** and
**decision tree** that anyone — not just security engineers — can use to judge whether
a message is safe, suspicious, or malicious.

## What's in this repo

```
phishing-awareness-analysis/
├── README.md                          
├── samples/                           # 5 sample messages (fictional, self-written)
│   ├── sample_01_password_reset.txt
│   ├── sample_02_ceo_wire_transfer.txt
│   ├── sample_03_smishing_delivery.txt
│   ├── sample_04_qr_quishing.txt
│   └── sample_05_legit_email.txt      # a genuine email, used as a control case
├── analysis/
│   ├── phishing_analysis.md           # line-by-line red-flag breakdown of each sample
│   └── triage_checklist.md            # the reusable non-expert checklist
└── assets/
    └── decision_tree.md               # Mermaid flowchart: Safe / Suspicious / Malicious
```

## Method

1. **Collect** — wrote 5 realistic sample messages covering the most common attack
   channels: email credential phishing, executive/BEC wire fraud, SMS smishing, and
   QR-code quishing. One legitimate email was included as a control, so the checklist
   proves it doesn't just flag *everything* as dangerous.
2. **Dissect** — for each sample, checked the sender address vs. display name, the
   actual destination of any link (not just the link text), urgency/fear/authority
   language, spelling and formatting, and any request for credentials, OTPs, or money.
3. **Classify** — every sample ends in one of three verdicts: **Safe**, **Suspicious**,
   or **Malicious**, matching the same triage categories a real SOC (Security
   Operations Center) analyst uses.
4. **Generalize** — the patterns found were distilled into a single checklist
   (`triage_checklist.md`) and flowchart (`decision_tree.md`) that don't require any
   security background to use.

## Key red flags I looked for

| Category | What to check |
|---|---|
| Sender identity | Does the display name match the actual email domain? |
| Link destination | Does the visible text match where the link *actually* goes? |
| Urgency/fear | Is there a countdown, threat, or "act now" pressure? |
| Requests | Is it asking for a password, OTP, bank detail, or wire transfer? |
| Spelling/branding | Odd logos, broken grammar, generic greetings ("Dear User")? |
| Channel mismatch | Did a "bank" text you, or a "CEO" message you on personal WhatsApp? |

## Why this matters

Industry data consistently shows that the majority of breaches start with a phishing
message, not a technical exploit — because it's far cheaper for an attacker to trick
one employee than to break enterprise-grade defenses. This project treats humans as
the first line of defense ("the human firewall") and gives them a simple, repeatable
process: **Pause → Verify → Report.**

## Disclaimer

All sample messages in this repository are fictional and written by me for
educational/portfolio purposes. No real company, person, or brand is targeted, and
no working malicious links or code are included anywhere in this repo.

## Skills demonstrated

`Threat analysis` · `Social engineering awareness` · `Email header/URL inspection` ·
`Security documentation` · `Decision-tree design`

---
*Part of my ongoing cybersecurity portfolio — see my other DecodeLabs, CodeAlpha, and
Commonwealth Bank (Forage) projects on my [GitHub](https://github.com/Ashutoshcha).*
