# Phishing Analysis — Sample Breakdown

Each sample was reviewed for four things: **sender identity**, **link/attachment
behavior**, **psychological pressure tactics**, and **the type of request being
made**. Verdict scale: 🟢 Safe · 🟡 Suspicious · 🔴 Malicious.

---

## Sample 01 — "Password expires in 2 hours" | Verdict: 🔴 Malicious

| Check | Finding |
|---|---|
| Sender domain | `ipec-portal-secure.com` — NOT the real college domain (`ipec.ac.in`). A lookalike domain (combosquatting: real name + "-secure"). |
| Link | Text implies an official reset page, but the real destination is `securelogin-update.net` — a completely different root domain hidden after a fake subdomain. |
| Pressure tactic | Artificial urgency ("2 hours", "permanent loss of access") — classic fight-or-flight trigger. |
| Request | Asks the user to "verify identity" via a link — i.e., harvest login credentials. |

**Why it's unsafe:** Real IT/college systems don't lock accounts on a 2-hour
countdown, and legitimate password resets are initiated by the user, not announced
by email with a ticking clock. The domain mismatch alone is disqualifying.

---

## Sample 02 — "Director" urgent payment request | Verdict: 🔴 Malicious

| Check | Finding |
|---|---|
| Sender domain | `ipecc-admin.org` — extra "c" (typosquatting) and wrong TLD (`.org` instead of the institution's real domain). |
| Authority | Impersonates a senior figure who "can't talk right now" — removes the option to verify by phone. |
| Secrecy | "Do not discuss with anyone" and "do not call me" are hard requests to keep the target isolated from a second opinion — a major red flag on their own. |
| Attachment | `.iso` file extension — not a standard document format; commonly used to smuggle malware past basic filters. |
| Request | Direct money transfer, disguised as routine but time-boxed ("before 5 PM"). |

**Why it's unsafe:** This mirrors real-world Business Email Compromise (BEC) fraud:
authority + urgency + secrecy + an unusual attachment. Legitimate approval chains
never ask you to avoid a phone confirmation or hide the request from colleagues.

---

## Sample 03 — Fake courier delivery SMS | Verdict: 🔴 Malicious

| Check | Finding |
|---|---|
| Sender | Unknown personal-looking number, not a registered business SMS header. |
| Link | `bluedart-track.delivery-update.info` — real BlueDart never uses a domain like this; "delivery-update.info" is the true root, "bluedart-track" is just a fake-looking prefix. |
| Pressure tactic | 24-hour countdown before "parcel is returned." |
| Channel | Courier companies rarely ask you to "update address" via a raw link sent by SMS — legitimate tracking flows happen inside their official app or verified short-link service. |

**Why it's unsafe:** Classic smishing. No real parcel-tracking issue requires
clicking an unfamiliar link within 24 hours — call the courier's official number
from their website instead.

---

## Sample 04 — QR code poster in college | Verdict: 🟡 Suspicious → escalate

| Check | Finding |
|---|---|
| Source | Physical poster, no letterhead, no department name, no signature — anyone can print and stick a poster. |
| Framing | "Mandatory" + Wi-Fi disconnection threat = urgency/fear. |
| QR code | Cannot verify the destination without scanning — and QR codes bypass normal desktop URL-preview habits, sending you straight to a mobile browser. |

**Why it's suspicious, not instantly confirmed malicious:** Unlike the email/SMS
samples, there's no visible link text to inspect — that's exactly the danger of QR
codes. The right move is **not to scan it**, but to verify with the IT/admin office
directly before doing anything.

---

## Sample 05 — Placement cell reminder | Verdict: 🟢 Safe

| Check | Finding |
|---|---|
| Sender domain | `rahul.verma@ipec.ac.in` — matches the real institutional domain. |
| Link | Points to the actual placement portal domain, no shortened or disguised URL. |
| Pressure tactic | None — a normal deadline reminder, not a countdown threat. |
| Request | No password reset, no payment, no credential entry outside the normal login flow. Offers an alternative in-person contact (Room 204). |

**Why it's safe:** Domain matches, request is routine, no unusual urgency, and it
offers a verifiable offline alternative (visiting the office) — a hallmark of
legitimate internal communication.

---

## Summary Table

| # | Scenario | Channel | Verdict |
|---|---|---|---|
| 01 | Fake password reset | Email | 🔴 Malicious |
| 02 | Fake director payment request | Email | 🔴 Malicious |
| 03 | Fake courier delivery | SMS (smishing) | 🔴 Malicious |
| 04 | Unofficial QR poster | Physical/QR (quishing) | 🟡 Suspicious |
| 05 | Placement cell reminder | Email | 🟢 Safe |
