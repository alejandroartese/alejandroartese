# AI Project Status Demo

This portfolio demo shows how a technical project manager can turn structured weekly updates into a status report that is ready for human review. The project, roles, and data are fictional. The report is a reference example.

## Try the workflow

1. Open [sample_input.json](sample_input.json) and review the weekly updates for a fictional customer portal.
2. In an AI chat, paste [prompt.md](prompt.md), then paste the JSON under a heading called Project data.
3. Compare the draft with [sample_output.md](sample_output.md) and run the checks below. Wording can vary.
4. Verify status, ownership, and dates against the input before sharing. Resolve missing information with the project team.

## Acceptance checks

| Check | Expected behavior |
| --- | --- |
| M-102 has no target date | Show Target date pending. |
| B-201 is resolved | Mention the resolution under Progress and omit it from Active blockers. |
| R-301 has no owner | Show Owner pending and flag it for PM review. |

Change one field at a time and rerun the prompt to check that the output reflects the change. The workflow produces a draft and has no automated publishing step.
