# Two Approaches for Two Audiences

> **Technical users and non-technical users have different needs**

---

## The Core Idea

n8n's existing documentation is built for **technical users** — developers, engineers, and technically-minded people who want to understand how the platform works. It does this job well.

But there's another audience: **non-technical users** — content creators, marketers, small business owners — who think in terms of problems, not technologies. They need a different entry point.

| Audience | What They Need | Current Docs | Proposed Addition |
|----------|----------------|--------------|-------------------|
| **Technical users** | Understand how n8n works, node documentation, API reference | Excellent fit | Not needed |
| **Non-technical users** | See their problem solved, quick setup, immediate value | Not their entry point | Value-first layer |

---

## Same Product, Different Entry Points

=== "For Technical Users (Current)"

    ## Getting Started with n8n

    n8n is a workflow automation tool that allows you to connect different services and create complex integrations using a visual node-based editor.

    ### Key Concepts

    - **Nodes**: Building blocks that perform actions
    - **Connections**: Links between nodes that pass data
    - **Workflows**: Complete automation sequences
    - **Credentials**: Authentication for external services

    This approach works because technical users:

    - Want to understand the system
    - Enjoy learning new tools
    - Think in abstractions and concepts
    - Will invest time to master the platform

=== "For Non-Technical Users (Proposed)"

    ## Stop Spending 2 Hours Per Video on Cross-Posting

    You're a content creator. Every video you publish means 2+ hours of repetitive work.

    **What if you could automate all of this in 10 minutes?**

    | | |
    |---|---|
    | Setup time | 10 minutes |
    | Time saved | 2 hours/video |

    [Import This Workflow](#){ .md-button .md-button--primary }

    This approach works because non-technical users:

    - Want to solve a specific problem
    - Don't have time to learn a new tool
    - Think in terms of their workflow
    - Need immediate, tangible value

---

## Why Both Approaches Matter

### Technical Documentation (Existing)

Works well for:

- Developers building custom integrations
- IT teams evaluating the platform
- Power users who want full control
- People who enjoy learning new tools

### Value-First Documentation (Proposed Addition)

Works well for:

- Content creators automating publishing
- Small business owners saving time
- Marketers connecting their tools
- Anyone who just wants "it to work"

---

## How They Work Together

```
                    n8n.io
                       │
         ┌─────────────┴─────────────┐
         │                           │
         ▼                           ▼
┌─────────────────┐       ┌─────────────────┐
│  "I want to     │       │  "I want to     │
│   learn n8n"    │       │   save time"    │
└────────┬────────┘       └────────┬────────┘
         │                         │
         ▼                         ▼
┌─────────────────┐       ┌─────────────────┐
│   Technical     │       │   Value-First   │
│   Documentation │       │   Documentation │
│                 │       │                 │
│  - Concepts     │       │  - Use cases    │
│  - Node docs    │       │  - Templates    │
│  - API ref      │       │  - ROI calc     │
└────────┬────────┘       └────────┬────────┘
         │                         │
         └──────────┬──────────────┘
                    │
                    ▼
            ┌───────────────┐
            │  Active n8n   │
            │     User      │
            └───────────────┘
```

---

## What the Value-First Layer Adds

| Element | Purpose |
|---------|---------|
| **Persona-specific pages** | Entry points that speak to specific problems |
| **Template bundles** | Pre-configured workflows that work together |
| **Setup time + Time saved** | Concrete ROI before committing |
| **Success stories** | Social proof from similar users |
| **Guided setup checklists** | Step-by-step without needing to learn concepts first |

---

## Summary

| | Technical Docs | Value-First Docs |
|---|---|---|
| **Audience** | Developers, technical users | Content creators, marketers, SMBs |
| **Entry point** | "What is n8n?" | "Solve my specific problem" |
| **Value proposition** | Powerful, flexible platform | Save X hours per week |
| **Time to value** | Days/weeks (learning) | Minutes (importing) |
| **Both needed?** | Yes | Yes |

!!! tip "The Opportunity"
    By adding a value-first layer, n8n can serve both audiences without changing the existing documentation. Technical users get the depth they need. Non-technical users get the immediate value they need.

---

## Next Steps

[View Content Creator Stack](creators/stack.md){ .md-button .md-button--primary }
[Back to Home](index.md){ .md-button }
