# AI Copywriting Workflow for Client Reactivation Campaigns

A Python workflow for turning client intake data, brand voice, audience context, and reusable campaign templates into reviewed reactivation copy.

## Summary

This project supports customer reactivation and retention campaigns for local service businesses. It was designed to make copy generation more consistent, more auditable, and easier to adapt across clients without starting from a blank prompt every time.

## What I Built

- A CLI-based client intake workflow
- Structured client folders for brand voice and target audience context
- Reusable templates for SMS, email, and image-ad copy
- A Claude-powered generation workflow
- A second-pass audit step that checks output against quality constraints
- Deterministic SMS checks for CTA language, opt-out language, and character limits
- A repeatable system for saving campaign-ready drafts

## Workflow

```text
Client Intake
    |
    v
Brand Voice + Audience Profile
    |
    v
Campaign Template Selection
    |
    v
Claude Generation
    |
    v
Quality Audit + Deterministic Checks
    |
    v
Campaign Draft Output
```

## Technical Highlights

- Python CLI tools for intake and generation
- Markdown-based templates and reusable framework files
- Environment-based API key handling
- Structured output saving by client/task
- Deterministic validation for SMS-specific constraints
- Privacy-aware separation between public example data and real client work

## Why This Matters

AI copy tools often fail because they rely on one-off prompting. This project treats copy generation like a workflow: intake, context, template, generation, audit, and saved output. That makes the process easier to reuse and easier to improve over time.

## Skills Demonstrated

- Python
- Claude API
- Prompt engineering
- CLI design
- Workflow automation
- Client operations
- Quality-control systems

## Status

Actively used internally for Parallel Agency workflows.

Real client data, generated campaign outputs, and private strategy files are not included in this public portfolio repository.
