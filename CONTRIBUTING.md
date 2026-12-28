# Contributing to Raasta Roadmaps

Thank you for helping improve career guidance data for students. This repository holds the open roadmap data behind the Raasta app, and corrections from students, teachers and developers are welcome.

## What you can contribute

- **Fix wrong data** — a wrong exam name, a missing step, an outdated eligibility rule, a wrong or missing Hindi name.
- **Improve a roadmap** — add a missing step to an existing field's roadmap.
- **Propose a new roadmap** — a career field that is not covered yet.

## Before you start

- For anything non-trivial, open an issue first and describe the change, so work is not duplicated.
- Small fixes (a typo, a single wrong name) can go straight to a pull request.
- One pull request per roadmap or fix. Please do not mix unrelated changes.

## Data format rules

All data lives in `roadmaps-index.json`. When you edit it:

- Keep the JSON valid — run it through a JSON validator before submitting.
- Every node needs the four fields `id`, `type`, `name_en`, `name_hi`.
- Every node of a roadmap (`career.<slug>`, `path.<slug>` and `<slug>.stepN`) also needs `category`, the same value in the whole roadmap. Use one of the values listed in the [README](README.md#categories).
- `type` must be one of `choice`, `course`, `exam`, `step`, `career`.
- Follow the existing id conventions: `career.<slug>` for career endpoints, `path.<slug>` for entry routes, `<slug>.stepN` for ordered steps. Slugs are lowercase English with no spaces.
- Steps in a chain are numbered without gaps: `step1`, `step2`, `step3`, and so on.
- Every node needs a genuine Hindi name in `name_hi`, written in the **Devanagari script** — a copy of the English name does not count, and neither does Hindi written in Latin (Roman) letters. Standard abbreviations (for example CA, ITI, GST) may stay as they are.
- Update `node_count` at the top of the file whenever you add or remove nodes.
- Keep names short and student-friendly — the way a Class 10 student would search for them.

## Pull request process

1. Fork the repository and create a branch for your change.
2. Make the change and validate the JSON.
3. Open a pull request explaining: which roadmap or node you changed, what was wrong or missing, and your source for factual claims (an official exam board, university or government website is best).
4. A maintainer reviews for accuracy and format, may request changes, and merges when the change is correct.

## Reporting problems

- Wrong roadmap data — use the **Roadmap data bug report** issue template.
- A career field that is missing — use the **New roadmap request** template.
- Please search existing issues first, so the same problem is not reported twice.

## Credit

Every contributor is credited on the repository's [Contributors](https://github.com/suraj2kumar22020-png/raasta-roadmaps/graphs/contributors) page, and merged pull requests stay permanently linked to your GitHub profile. If you are a student or teacher who fixed data for your own field, that contribution is genuinely yours — thank you.

By contributing, you agree that your contributions are licensed under the repository's MIT License.
