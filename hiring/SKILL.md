---
name: hiring
description: "Run hiring in Economico from Claude: define the hiring pipeline, track candidates and offers, close an accepted hire with its arrangement and headcount, and track hiring targets."
---

# Hiring

Follow the `economico` skill for choosing the business, evidence, UTC `effective_at` and stable
`idempotency_key` values. Describe each command with `catalog {action: "describe", name}`
before running it with `commands`.

1. **Pipeline.** Check `subjects {action: "list", type: "pipeline"}`. If there is no `hiring`
   pipeline, define one with `pipelines.define` (`settlementKinds: ["people_arrangement"]` and
   ordered stages with `weightBps`).
2. **Candidates.** Create each candidate without categories (`parties.create`), open the pursuit
   with `opportunities.open` (`pipelineKey: "hiring"`, labelled by `role`, `owner` or `source`,
   with the estimated annual cost or `null`), move stages with `opportunities.stage` and record
   declined or withdrawn candidates with `opportunities.lose`.
3. **Close an accepted hire.** Record `people.record_arrangement` and `people.set_membership`
   together. The arrangement wins the person's single open pursuit; with several open, link the
   right one with `opportunities.link`.
4. **Verify.** Show the pipeline and people costs reports and any hiring targets
   (`targets {action: "read", id}`). Ongoing payroll belongs to `manage-people`.
