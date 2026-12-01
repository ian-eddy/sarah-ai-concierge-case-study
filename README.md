# Sarah: an AI concierge with server-checked booking facts

## Executive summary

- **Purpose:** an AI concierge for a small consulting business that talks with website visitors by text or voice, captures their details and books consultations into the owner's calendar, with the server supplying and checking the booking facts.
- **Status:** Live in production (current release deployed October 2026). Last verified: 2026-12-01 (read-only checks). Customer payments are not yet launched. Real-time voice is in development on an unreleased branch.
- **Stack:** Python 3.13 · Flask · PostgreSQL · OpenAI (chat, tool calling, speech-to-text) · ElevenLabs · Google Calendar · Heroku.
- **Verified accomplishments:**
  - Text and voice conversation and calendar booking are implemented and deployed in production, and the company website opens Sarah in an embedded window.
  - Booking actions run as server-side tools under the owner's scheduling rules; each reply passes a grounding pass and then claim guards for dates, times and prices.
  - Production baseline: a 1,305-test regression suite with 23 known pre-existing failures and zero new failures at release, including 68 new scheduling tests.
  - Unreleased development branch: 1,533 passing tests and 39 recorded browser checks (the browser checks were not re-run during the audit).
- **My responsibilities:** product owner: business rules, architecture direction, security policy, credentials, live testing and every production release approval.
- **Method:** human-directed, AI-assisted software engineering. Claude Code wrote most of the implementation, tests and release records; separate AI review agents that did not write the code reviewed it; I directed, tested and approved the work.

```mermaid
flowchart LR
    V[Visitor: text or voice] --> A[Server]
    A --> L[Chat model proposes]
    L --> T[Server runs booking tools]
    T --> G[Grounding pass]
    G --> C[Claim guards]
    C --> R[Reply]
```

## 1. Overview

Sarah is an AI concierge for a small consulting business. Visitors talk to it by text or by voice on the company website, and it answers questions, captures their details and books consultations into the owner's calendar. The engineering work is about trust: the language model drafts the reply, and the server supplies and checks the booking facts.

Status: Live in production (current release deployed October 2026). Last verified: 2026-12-01 (read-only checks). Text and voice conversation and calendar booking are implemented and deployed; customer payments are not yet launched; the phone channel is implemented but not in service. A real-time voice architecture is in development on an unreleased local branch.

## 2. Business problem and objectives

A small business often misses enquiries that arrive out of hours, and a booking assistant that gets a date, time or price wrong does more harm than having none. The objectives were:

- Answer visitors at any hour by chat or voice, on the company website.
- Book only slots that follow the owner's rules and are free in the calendar.
- Base booking facts (date, time, price, hold, payment, meeting link) on data the server produced, and check replies for unsupported claims.
- Ask for consent before any conversation is processed.
- Ship changes safely, with review and a recorded release decision.

## 3. My role

I own the product and the decisions: the requirements and business rules (scheduling, hold length, the consent and AI-voice wording), architecture direction, acceptance criteria, security policy, credentials, every production release approval, and hands-on live testing.

Two examples of the owner role in practice. My own live test in October 2026 found the assistant giving wrong weekdays and dates; that finding became the current production release. I also stopped one long review cycle under a stopping rule I had set, and chose a redesign instead of more patching.

## 4. Technology stack

| Layer | Technology | Status |
|---|---|---|
| Web app | Python 3.13, Flask 3.1, gunicorn | Live |
| Data | PostgreSQL, SQLAlchemy 2.0, Flask-Migrate / Alembic | Live |
| Reasoning | OpenAI `gpt-4o-mini`, with tool calling, plus a separate grounding pass | Live |
| Speech-to-text | OpenAI `whisper-1` on browser-recorded audio | Live |
| Voice replies | ElevenLabs text-to-speech, with a server-side cache | Live |
| Scheduling and email | Google Calendar, Gmail | Live |
| Meetings | Zoom meeting creation | Live |
| Payments | Stripe Checkout with signed webhooks | Integrated; customer payments not yet launched |
| Phone channel | Twilio, signature-verified webhooks | Implemented; not in service |
| Hosting | Heroku, scheduled jobs | Live |
| Real-time voice | OpenAI Realtime over WebRTC | In development (local) |
| Model migration | Replacement chat and transcription models | In development (local) |

## 5. Architecture

### Production architecture (live)

```mermaid
flowchart LR
    V[Website visitor] --> W[Embeddable chat and voice widget]
    P[Phone caller] -.->|implemented, not in service| T[Telephony channel]
    W --> G[Consent gate and signed session]
    G --> A[Flask application]
    T -.-> A
    A --> STT[Speech-to-text]
    A --> LLM[Chat model with booking tools]
    A --> TTS[Text-to-speech]
    A --> DB[(PostgreSQL)]
    A --> CAL[Calendar]
    A --> MAIL[Email]
    A --> MEET[Video meetings]
    A --> PAY[Payments]
    SCH[Scheduled jobs: hold expiry, reminders] --> A
    ADM[Owner dashboard, authenticated] --> A
```

### The turn pipeline (live)

Each message goes through the same steps. The model proposes; the server checks and decides.

```mermaid
flowchart TD
    M[Visitor message, typed or transcribed] --> C{Consent given?}
    C -- no --> CR[Consent prompt]
    C -- yes --> L[Chat model with 9 booking tools]
    L --> S[Server runs tools: availability, hold, payment request]
    S --> R[Server rules: weekdays, fixed slots, notice period, booking horizon]
    R --> F[Turn facts recorded as structured data]
    L --> D[Draft reply]
    D --> GP[Grounding pass: rewrite draft against turn facts]
    F --> GP
    GP --> GU[Claim guards as backstop: dates, times, prices]
    GU --> OUT[Reply as text, and as speech in voice mode]
```

### Real-time voice design (in development, not released)

```mermaid
flowchart LR
    B[Browser voice window] <-->|WebRTC audio| RT[Realtime model: ears and voice only, no tools]
    B --> TK[Short-lived call ticket]
    TK --> SRV[Application server]
    RT -->|transcript| SRV
    SRV --> BR[Existing brain: same tools, guards and grounding]
    BR -->|exact reply text| RT
    SRV --> LED[(Call records and spend ledger)]
    WK[Separate worker: call limits, heartbeat, clean shutdown] --> LED
```

## 6. Key engineering decisions

**The server owns the facts, not the model.**
Decision: booking actions are model-callable tools, but the server runs them, applies the owner's scheduling rules and resolves dates itself. Why: a language model can confidently say "Tuesday the 14th" when the 14th is a Wednesday. Trade-off: more server code and tests for every rule, in exchange for answers that can be checked.

**Ground the reply, then guard the claims.**
Decision: two layers. First, a separate, narrowly scoped model pass rewrites the draft against a structured record of what actually happened in this turn, with instructions to use only those facts. Then deterministic, pattern-based claim guards run as a backstop and replace remaining wrong weekday or date claims, offers of a time outside the fixed slots, and unbacked price claims with server-built text. If the grounding call fails, the guards still run on the original draft. Why: either layer alone misses cases. Trade-off: an extra model call per turn, and the guards are pattern-based, so they are extended as new phrasings appear.

**Don't rely on the model to call the tool.**
Decision: for the hold-and-payment step, the server runs the action itself and has the model narrate the result. Why: an earlier controlled test found that only 1 of 4 controlled scenarios actually called the authoritative tool. The lesson recorded was "a secure tool is not the same thing as secure tool use." Trade-off: less conversational flexibility at that step.

**Real-time voice keeps the existing brain.**
Decision: in the real-time design, the speech model only listens and speaks. Every transcript goes through the same reply pipeline, and the reply is spoken word for word. Why: an owner-run pilot of a speech model with full control produced booking-fact errors and off-script answers, including describing a tentative hold as confirmed. Trade-off: some extra latency, in exchange for keeping the guards already used in production. I chose this option and skipped a separate latency test.

**Contain before you fix.**
Decision: when self-service appointment changes needed deeper work, those requests were switched to one fixed privacy-safe reply until the full fix is ready. Trade-off: less self-service for now, in exchange for a privacy-safe reply.

## 7. Challenges and how they were resolved

- **Review rounds that kept finding new defects.** On financial code, every review round found defects in the previous round's fixes, and the test written for a defect often passed while the defect was still there. Resolution: tests now have to fail on the unfixed code for the stated reason, reviewers use targeted mutation testing and probe scripts, and one cycle was stopped in favour of a server-owned booking-facts redesign (phase 1 built locally).
- **Wrong dates in live use.** My live test exposed incorrect weekdays and dates. The October 2026 release added server-side date resolution and calendar-checked availability, with 68 new scheduling tests that fail on the previous release and pass on the new one.
- **Voice playback cut off in Safari.** Fixed with a server-side text-to-speech cache.
- **Reminder emails under concurrency.** A job run must claim a reminder through an explicit claim-then-send state machine before sending it, which guards against duplicate sends when runs overlap.
- **Provider model retirement.** The provider is retiring the production chat and transcription models in early 2027. A migration behind configuration constants, with 31 continuity tests, is built and reviewed locally.

## 8. Security and privacy

Live in production:

- Server-enforced consent gate before chat or voice is processed.
- Server-signed session identity, separate namespaces for the website widget and direct use, no raw identifiers in logs, and fail-closed startup if the signing configuration is unsafe.
- Embedding restricted to an allowlist of origins, failing closed if the list is empty.
- Signed payment webhooks.
- Rate limits on chat routes.
- An authenticated owner dashboard.
- A dedicated security hotfix release in October 2026 that tightened authentication on administrative functions.
- An older browser-calling path was retired in September 2026.
- Upload size limits and structured provider-error logging.

Phone channel (implemented, not in service): its webhooks verify the provider's signature before processing any input.

Secrets are kept in platform configuration; AI agents work under a written policy that forbids outputting credential values.

## 9. Testing and quality assurance

**Production baseline.** The current production release was checked against a 1,305-test regression suite. The suite contains 23 known, pre-existing failures (tests with hard-coded dates and intake-flow drift); the release introduced zero new failures. The release added 68 scheduling tests that fail on the previous release and pass on this one.

**Unreleased development branch.** The real-time voice branch has 1,533 passing tests (recorded 2026-11-30 and independently re-run with 0 failures on 2026-12-01) and 39 recorded browser checks (recorded 2026-11-30; not re-run during the audit). This branch is not in production.

| Suite | Scope | Result | Date | Status |
|---|---|---|---|---|
| Production regression suite | Current production release | 1,305 tests; 23 known pre-existing failures; 0 new failures | 2026-10-29 | LIVE |
| Scheduling tests added for that release | Date and slot rules | 68 new tests, failing on the previous release and passing on the new one | 2026-10-29 | LIVE |
| Development unit suite | Unreleased real-time branch | 1,533 passing, 0 failures (independently re-run 2026-12-01) | 2026-11-30 | LOCAL |
| Browser checks | Real-time voice window, headless browser against a local harness | 39 recorded checks passing; not re-run during the audit | 2026-11-30 | LOCAL |

Both late-October 2026 releases had zero new failures against that baseline. The pre-existing failures are repaired on the development branch, not yet in production.

Review: dozens of written review documents, from independent AI review agents that did not write the code under review. Reviews run in rounds; one cycle was stopped and redesigned. The real-time call-control work took five rounds and the voice window took three.

## 10. Deployment and infrastructure

- Heroku: PostgreSQL and scheduled jobs for hold expiry and reminders.
- Releases follow a standard procedure: a pre-push deploy guard, an explicit commit pushed, a database backup before deploy, and a recorded rollback target.
- A database restore drill passed in October 2026.
- Six owner-approved production releases between 13 and 29 October 2026.
- New work is built on separate local branches and worktrees and stays there until a recorded owner release decision.

## 11. Verified results

- Production booking assistant with chat and browser voice, 9 server-run booking tools, a grounding pass and backstop claim guards.
- Calendar, email and video-meeting creation integrated in production.
- Tentative holds that expire automatically.
- A live date defect found in owner testing was fixed and released the same day it was reported.
- An owner-run pilot of real-time voice completed both of its test bookings and exposed booking-fact errors, which shaped the real-time architecture.

## 12. Current status

- **Live (current release deployed October 2026; last verified: 2026-12-01, read-only checks):** text and voice conversation and calendar booking are implemented and deployed, as is everything else in sections 4 and 8 marked live. Customer payments are not yet launched.
- **Verification limits:** the 2026-12-01 checks covered the release record, the public app page and configuration presence. No conversation, booking or payment was run, so end-to-end behaviour was not re-tested that day.
- **Phone channel:** implemented and signature-verified, but not in service.
- **Local, unreleased:** real-time voice over WebRTC (ears and voice only, existing brain) with short-lived call tickets, spend caps, a per-call time limit of five minutes, an approved AI-voice notice and recording off; the model-retirement migration; a server-owned booking-facts layer (phase 1).
- **Design only:** consented call recording, default off, with retention and consent rules. No code yet.

## 13. What's next

- Release the model-retirement migration before the provider's retirement dates.
- Release the real-time voice window behind its switch, with a recorded browser-check run at release.
- Continue privacy and security hardening.
- Extend the server-owned booking-facts layer.
- Launch customer payments once the owner and legal launch checklist is complete.
- SMS and further channels.
