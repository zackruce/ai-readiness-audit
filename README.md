<div align="center">

<img src="assets/banner.svg" alt="AI Readiness Audit — where AI helps, where a human stays in charge" width="100%" />

<br />

[![Status: building](https://img.shields.io/badge/Status-Building-10b981?style=for-the-badge)](#the-measurement)
[![Industry: creator / media ops](https://img.shields.io/badge/Industry-Creator_%2F_Media_Ops-8957e5?style=for-the-badge)](#the-problem)
[![Cisco AIBIZ in progress](https://img.shields.io/badge/Cisco_AIBIZ-In_Progress-049fd9?style=for-the-badge&logo=cisco&logoColor=white)](#the-build)
[![Assumed vs measured](https://img.shields.io/badge/Numbers-Assumed_vs_Measured-f59e0b?style=for-the-badge)](#the-measurement)

</div>

# AI Readiness Audit — a one-person operation

**Industry:** Creator / media ops · **Status:** building · **Course module applied:** Cisco AIBIZ (in progress)

## The problem

A solo operator running YouTube channels, a music catalogue and a job search
by hand. Where does the week actually go, which parts should AI take, which
parts must stay human — and what is each hour worth? This audit answers that
with the operator's own workflow data before any tool is recommended.

## Who would pay

Solo creators and one-person businesses who are their own bottleneck. The
cost today is operator hours spent on repeatable work — titles, upload
checklists, analytics summaries, catalogue admin — instead of making things.

## The design

- Inputs: a workflow map of every recurring task, with time per task
- What the AI does alone: drafting, summarising, checklist generation
- What needs a human in the loop: publishing, spending, anything public
- What must never be automated: account credentials, payments, final
  creative and business decisions
- Failure modes: confident wrong output, silent drift — caught by human
  review before anything ships

```mermaid
flowchart TD
    I["📥 Inputs<br/>workflow map · time per task"] --> Q{"🧭 Who owns this step?"}
    Q -->|"AI alone"| AI["🤖 Drafting · summarising<br/>checklist generation"]
    Q -->|"human in the loop"| H["👤 Publishing · spending<br/>anything public"]
    Q -->|"never automated"| N["🔒 Credentials · payments<br/>final creative & business decisions"]
    AI --> R["✅ Human review<br/>before anything ships"]
    H --> R
    R --> M["📏 Measurement<br/>baseline vs after"]
    style I fill:#1f6feb,color:#fff
    style Q fill:#8957e5,color:#fff
    style AI fill:#10b981,color:#fff
    style H fill:#f59e0b,color:#161b3d
    style N fill:#d93f0b,color:#fff
    style R fill:#db61a2,color:#fff
    style M fill:#0e8a16,color:#fff
```


## The build

No-code / agent-built. The operator owns problem definition, the business
case and testing; builds are delegated and reviewed. Artefacts from the
audit land in this repo as they are produced.

## The measurement

Baseline first: hours per recurring task, measured before changes.
Before vs after reported here as the lab progresses. Assumed numbers are
labelled assumed; nothing here is claimed ahead of measurement.

## What I learned

In progress — updated as the audit runs.
