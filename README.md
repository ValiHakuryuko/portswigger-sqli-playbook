# PortSwigger SQLi Playbook

This repo is the GitHub version of my PortSwigger SQL injection writeups. Instead of long-form article flow, this version is organized for fast review: lab coverage, workflow, evidence expectations, and reusable note templates.

It is designed for authorized lab use and training environments only.

## What This Repo Shows

- I can move from theory to repeatable lab methodology
- I document each lab in a structured way instead of treating it like a one-off solve
- I understand how manual validation should guide automation
- I can explain the difference between in-band, blind, and time-based SQLi clearly

## Coverage

The repo covers the first 14 PortSwigger SQL injection labs and groups them into technique families:

- filter bypass and login bypass
- UNION-based discovery and extraction
- database fingerprinting
- schema enumeration
- boolean-based blind workflows
- error-based blind workflows
- time-based confirmation and extraction

## Repo Structure

```text
docs/
  lab-matrix.md
  manual-first-workflow.md
templates/
  lab-note-template.md
```

## Why This Works Better On GitHub Than A Blog Post

On the blog, the value is narrative and explanation.
On GitHub, the value is structure:

- a hiring manager can scan the coverage quickly
- a technical reviewer can judge methodology
- I can keep adding notes, screenshots, and refinements as new commits

## Recommended Next Commits

- add one markdown note per lab under `notes/`
- add sanitized Burp screenshots for the strongest three labs
- add a short changelog showing what I improved after first publishing
- add a section comparing manual reasoning vs automation tradeoffs

## Read More

If you want the full long-form walkthrough, payload reasoning, and article version of this work, read more on my website:

- `https://valihakuryuko.github.io/blog/sqli-labs.html`
