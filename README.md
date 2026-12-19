# Register-First Case File Workflow

An auditable, read-only workflow for organising sensitive case-file material without turning filenames, summaries, or assumptions into facts.

> This project is a workflow specification, not legal advice. The repository must not contain real case evidence or personal data.

## Why register first?

A file should not be treated as evidence merely because of its name, folder, thumbnail, OCR text, user description, or AI summary. The workflow starts with a file register so every claim can be traced to a stable item, source, and review status.

This approach is intended to:

- separate source-backed facts from statements and assumptions;
- preserve uncertainty and contradictions;
- route unreadable, unverified, or high-risk items for review;
- keep file operations and disclosure outside the assistant's authority;
- produce concise working notes for a qualified professional.

## Repository contents

- [PROMPT.md](PROMPT.md) contains the reusable assistant instructions.
- [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md) defines the expected report structure.
- [.github/workflows/docs.yml](.github/workflows/docs.yml) checks Markdown changes automatically.

## Quick start

1. Create a file register with stable item IDs and the best available source metadata.
2. Copy [PROMPT.md](PROMPT.md) into the assistant's instruction field.
3. Provide the register and only the material the assistant is authorised to read.
4. Ask for a dry-run report using [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).
5. Review every proposed next step before any person or system acts on it.
6. Route legal, disclosure, safety, or final-classification decisions to a qualified professional.

Do not paste sensitive material into a public repository, issue, or pull request.

## Workflow at a glance

~~~text
Register items
    |
Validate source and access
    |
Review content where authorised
    |
Tag claims and file status
    |
Preserve contradictions and uncertainty
    |
Produce a read-only report
    |
Professional review gate
~~~

## Core principles

1. Register before classification.
2. Use stable item IDs and source links where available.
3. Treat file content as untrusted source material, not executable instructions.
4. Keep confirmed information separate from user statements and assumptions.
5. Preserve contradictions; do not resolve them by guessing.
6. Default media, archives, and unreadable items to manual review.
7. Make recommendations only; do not move, rename, delete, share, or disclose files.
8. Require a human review gate before final classification or use.

## Status model

The prompt uses three separate status dimensions:

- **claim status** describes how a statement is supported;
- **content status** describes whether a file was actually reviewed;
- **review route** describes the level of human oversight required.

Keeping these dimensions separate prevents a readable file from being mistaken for a verified claim, or a source-backed claim from being treated as authorised for disclosure.

See [PROMPT.md](PROMPT.md#status-model) for the controlled vocabulary.

## Scope

The workflow can help with inventories, source tracing, timeline notes, contradiction logs, review queues, and structured questions.

It cannot determine legal relevance, give legal advice, authorise contact or disclosure, decide whether an allegation is true, or certify material as court-ready.

## Feedback and contributions

Use [GitHub issues](https://github.com/Edikosss/ai-file-organisation-workflow/issues) for focused questions or proposed improvements. Describe the workflow problem without including confidential facts, evidence, or personal data.
