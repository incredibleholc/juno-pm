# AI PRD · Juno

## Problem & user

Juno drafts a ranked list, triggered at 6:00 PM Mountain time, following DST automatically, which summarizes the PEQs created and Slack thread discussions.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Slack threads and PEQs, plus The Product Strategy One-Pager to contextualize rankings.|
| 02 Tools | It can draft a PEQ digest, summarizing the past 24 hours requests, and surface that draft in a channel called: #daily-PEQ-digest. It will have access to Jira and Slack. |
| 03 Loop | One pass per batch of signals.|
| 04 Memory | Nothing survives currently. It will reset with every 24 hour batch.|
| 05 Permissions | Drafting is automatic. It can also send me, a PM, as a private, direct, Slack message ping to notify me that the draft is ready for human review.|
| 06 Verification | Nothing is going to be checked currently.

 |

## 01 Context · Data Requirements

- **Required sources:** _name actual systems and documents, not "internal docs."_
- **Deliberate exclusions:** _what you left out, and why._
- **How fresh it must be:** _how fast a change in a source becomes a change in the answer._
- **When a source is unreachable:** _fail loudly, or degrade how?_

## 02 Tools · System Capabilities

- **The verb list:** _every function Juno may call, with its side-effect class (read / draft / write / send)._
- **Deliberate omissions:** _the tools you did not build, and why. Name at least one._

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** _e.g. 5 turns per request._
- **Escalation trigger:** _what makes it stop and hand back to a human._
- **Latency and cost target:** _e.g. most requests finish in under 8 seconds, under $0.12 per task._

## 04 Memory · Data Requirements

- **What persists, at what scope:** _turn, session, user, or team._
- **How long it keeps it:** _a time limit for each fact._
- **Write rules:** _who outranks the model when a human disagrees._

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | _auto / confirm / blocked_ |
| draft | _auto / confirm / blocked_ |
| write | _auto / confirm / blocked_ |
| send | _auto / confirm / blocked_ |

**Justification:** _blast radius and recoverability for each non-obvious tier._

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** _what is checked, against what bar._
- **Failure behavior:** _what happens when the check fails. Silently dropping the output is never the answer._

## Out of scope

_Any capability not in the verb list, and any action tiered `blocked`. Both are decisions on the record, not omissions._
