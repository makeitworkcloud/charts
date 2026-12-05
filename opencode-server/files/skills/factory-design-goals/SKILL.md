---
name: Factory Design Goals
description: Apply the shared software design rubric before submitting or independently reviewing a Make IT Work Cloud pull request.
---

Use the simplest design that meets the requirement. Every addition must earn its place. Ask what can be removed and what would be lost. Keep required behavior and safeguards; judge simplicity across the system, not by line count or file count.

## Comments and documentation

Make the code explain itself. Add a comment only as a last resort when necessary code remains counterintuitive and a maintainer needs the reason why. Do not narrate the code. Prefer documentation over a comment for guidance not tied to a specific line, but default to no new documentation. Use the appropriately scoped README.md for general guidance or AGENTS.md for agent instructions. Any repository may use docs/ when a feature needs an extended explanation that a short central summary cannot provide. Link rather than duplicate.

## Tests and workflows

Prefer zero net-new tests and workflows. Reuse existing validation or delivery machinery first. Name the requirement each addition serves and why existing coverage or workflows cannot serve it. Never add scripts that only check static entries in files. Verify the requirement using actual inputs, rendered behavior, or dynamic data from the owning source when feasible. Otherwise explain the limitation and use a targeted behavioral fixture; do not substitute a static entry check.

## Ownership and inputs

Verify the relevant producers and consumers across the organization before deciding which repository should own a change. Prefer shared-workflows for reusable workflow logic; keep bespoke workflows local only when a repository-specific need justifies them. Prefer shared Terraform/OpenTofu modules for resources managed in materially the same way, not merely similar syntax. Prefer dynamically sourced inputs from their canonical owner over copied constants. A deliberate interim static input may live in terraform.tfvars; identify its intended future dynamic source.
