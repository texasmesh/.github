## What and why

<!-- What changes for the person running the plugin, and why. Link the issue: "Fixes #12". -->

## How it was tested

<!-- The tests you added or changed, and what you ran. For a bug fix: did the new test fail before the fix?
     UI changes: add a screenshot. -->

## AI use

<!-- Pick one and say briefly how: none / assisted (it suggested, I wrote or edited) / generated (it wrote most of it). -->

## Checklist

- [ ] Tests cover each behaviour change, and would fail without it
- [ ] `ruff check .` and `pytest -q` pass locally (and `scripts/check_site_docs.py`, if the repo has `docs/site.json`)
- [ ] No tests were deleted, skipped or loosened to make this pass (or the PR explains why)
- [ ] Anything that sends packets is limited, and a test shows the limit holds
- [ ] Follows our standards (GUIDE.md, and the repo's CONTRACT.md and DESIGN.md where it has them); anything new leaving the repeater is in ATTRIBUTION.md
- [ ] Docs updated, and a CHANGELOG entry under `## Unreleased` if the repo has a CHANGELOG (with an Upgrade note if updating changes anything)
- [ ] No secrets, keys or real people's mesh data; examples use `N0CALL`
- [ ] I've read the whole diff and can answer questions about it
