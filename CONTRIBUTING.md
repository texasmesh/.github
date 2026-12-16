# Contributing to texasmesh

Thanks for helping. This guide covers every repository in
[github.com/texasmesh](https://github.com/texasmesh): the OpenBot,
openCatalog, Mesh Lens, Mesh Bridge, Channel Archive and Advisor plugins, the
plugin starter, meshkit, and the catalogue. A repository can add its own rules
on top of these in its README or `AGENTS.md`.

## People and AI are both welcome

You can write a change by hand, with an AI assistant, or by describing what you
want and letting an AI write all of it ("vibecoding"). All three are welcome.
We would rather have a well-tested change that an AI wrote than no change.

Every change is held to the same bar, whoever or whatever wrote it:

- **You own what you submit.** The person who opens the pull request answers
  for it: what it does, why, and how it was tested. "The AI wrote it" is not an
  answer to a reviewer's question.
- **It has tests, and they pass.** See [Tests](#tests). This is the rule we
  don't bend: tests are how anyone, you included, can trust code nobody read
  line by line.
- **It is kind to the mesh.** These plugins run on repeaters that share
  airtime with everyone nearby. Anything that sends packets needs a reason,
  a limit, and a test that shows the limit holds.

## Our standards

We already write our standards down. Follow them, whether you write the code
yourself or an AI writes it:

| Standard | Where | Covers |
|---|---|---|
| **openHop plugin facts** | [`docs/GUIDE.md`](https://github.com/texasmesh/openhop-plugin-starter/blob/main/docs/GUIDE.md) in the plugin starter | The ten rules every plugin follows: no sandbox, saving the whole config, the plugin-manager socket, stopping on SIGTERM, the page sharing openHop's origin (`textContent`, never `innerHTML`; a strict CSP), treating API tokens as administrator credentials, the wheel layout, the openHop theme, version ordering. |
| **The plugin's contract** | `docs/CONTRACT.md` in the repository, where it has one | The shapes of `config.json`, the `_cmd` mailbox and `runtime.json`. Change them only with a migration and an Upgrade note. |
| **The plugin's design** | `docs/DESIGN.md` in the repository, where it has one | What the plugin is for, what it must never do, and its threat model. A change that goes against it starts with an issue, and updates DESIGN.md in the same PR. |
| **What leaves the repeater** | `docs/ATTRIBUTION.md`, `about/about.toml` (where the repository has one) and [`docs/ABOUT.md`](https://github.com/texasmesh/openhop-plugin-starter/blob/main/docs/ABOUT.md) | Every service the plugin talks to, what it sends and when; licenses and third-party code. A new destination, dependency, font or icon updates them in the same PR. |
| **User docs** | [`docs/SITE.md`](https://github.com/texasmesh/openhop-plugin-starter/blob/main/docs/SITE.md) in the plugin starter | Writing for someone running a repeater, and the rules for pages published on openbot.party. |
| **Catalogue listings** | [`docs/CATALOGUE.md`](https://github.com/texasmesh/openhop-plugin-starter/blob/main/docs/CATALOGUE.md) and the [catalogue's README](https://github.com/texasmesh/opencatalog#listing-a-plugin) | Releasing, `catalogue-entry.json`, pinned entries. |
| **meshkit** | [meshkit's README](https://github.com/texasmesh/openhop-meshkit#readme) and its module docstrings | The shared library plugins vendor into `<package>/_vendor/meshkit`. Never edit a vendored copy; change meshkit, then re-vendor with its `scripts/vendor_into.py`. Its safety rules (token handling, the read-only API client, hostile-text defusing) don't get weaker. |
| **Code style** | `pyproject.toml` (`[tool.ruff]`) and the code around yours | Formatting and lint rules. Match the patterns the repository already uses. |

A repository's own docs win where they differ from the starter's. Not every
repository meets every standard yet: OpenBot, for example, was written before
the starter. Don't fix that in passing in an unrelated PR; mention it in the
PR or open an issue.

## Before you start

- **Small fix?** Open a pull request.
- **New feature or a big change?** Open an issue first and say what you want
  to do. A short conversation saves you rewriting it later.
- **A security problem?** Don't open an issue. See [SECURITY.md](SECURITY.md).
- **Listing a plugin in the catalogue?** Follow
  [Listing a plugin](https://github.com/texasmesh/opencatalog#listing-a-plugin)
  in the catalogue's README; it has its own checklist and PR template. A
  catalogue PR changes `catalogue.json` only, so the code steps below (tests,
  CHANGELOG) don't apply to it. Changes to the catalogue's own tooling follow
  this guide, with its `scripts/validate_catalogue.py` and tests as the checks.
- **Working on meshkit?** It's a library with no releases: its
  [`AGENTS.md`](https://github.com/texasmesh/openhop-meshkit/blob/main/AGENTS.md)
  has its checks. Skip the CHANGELOG step and describe the change in the PR.

## Submitting work

1. **Fork and branch** from `main`. One change per pull request: a fix and an
   unrelated cleanup are two PRs.
2. **Set up:** `python -m pip install -e ".[dev]"` (Python 3.10 or later).
3. **Write the tests with the change,** not after. See [Tests](#tests).
4. **Run the checks** before you push. Every plugin repository uses:

   ```sh
   python -m ruff check .
   python -m pytest -q
   python scripts/check_site_docs.py   # if the repo has docs/site.json
   ```

   The repository's `AGENTS.md` lists any others it runs in CI.
5. **Update the docs** a user would read: the README, the pages in `docs/`, and
   `docs/site.json` if you add a page that should appear on
   [openbot.party](https://openbot.party).
6. **Add a CHANGELOG entry**, if the repository has a `CHANGELOG.md`, under
   a `## Unreleased` heading at the top (add the heading if it isn't there;
   maintainers turn it into the version's section when they release). Say what changed for the person running the plugin, and add
   an **Upgrade note** if anything changes on update. Don't bump the version;
   maintainers do that when they release.
7. **Open the pull request** and fill in the template, including how you
   tested it and how AI was used.

### Things never to commit

- Secrets of any kind: API keys, tokens, channel secrets, private keys.
- Real people's data: node names, positions, message text, or callsigns
  copied from a live mesh. In examples and tests, use `N0CALL` as the callsign
  and made-up node names.
- Generated files the build makes for you, unless the repository says to
  commit them (some commit `ui/about.json`; CI warns when it is stale).

## Tests

Every change that changes behaviour comes with tests. In practice:

- **A bug fix starts with a test that fails without the fix.** Say in the PR
  that you saw it fail.
- **A new feature has tests for what it does,** including the edges: empty
  input, bad input, limits and cooldowns, and what happens when a service is
  down.
- **Tests run offline and give the same answer every time.** No real network
  (fake GitHub, NOAA, CoreScope and the rest), no real radio, no sleeping on
  the clock: pass the time in. A test that sometimes fails is a broken test.
- **Anything that transmits has a test that shows its limit,** such as the
  hourly budget, the cooldown or the cap.
- **Don't delete, skip or loosen a test to make CI pass.** If a test is wrong,
  fix it in the same PR and explain why in the description.
- **Test what the code does, not how it's written.** A test that only repeats
  the implementation passes when the code is wrong.
- **Docs-only changes** need `scripts/check_site_docs.py` to pass; no other
  tests.

Changes to the web UI should include a screenshot in the pull request, and a
test for any logic the UI relies on.

## Using AI

AI-assisted and AI-written work follows every rule above, plus these:

- **Say how AI was used** in the pull request: none, assisted (it suggested,
  you wrote or edited), or generated (it wrote most of it). This isn't a
  judgement; it tells reviewers where to look harder.
- **Run it yourself.** Run the checks and, where you can, the plugin on a
  repeater or the dev UI, before asking for review. Don't submit code you
  haven't run.
- **Read the tests closely,** even if you skimmed the code. AI often writes
  tests that pass without checking anything. Make sure each test would fail if
  the code were wrong.
- **Keep the diff to what you asked for.** Revert unrelated rewrites,
  reformatting and "improvements" the tool made on the way.
- **Check facts it states.** Commands, settings, library functions and
  protocol details in code or docs must be real. Don't add a dependency
  because an AI suggested it without checking it exists and is maintained.
- **Keep private data out of AI tools.** Don't paste secrets, private keys or
  other people's mesh data into a prompt.
- **Point your AI at our standards.** Tell it to follow
  [Our standards](#our-standards), and to match the code already in the
  repository rather than its own habits.
- **AI agents working in a repository** should read its `AGENTS.md` first. It
  has the exact commands, the standards that apply, and the rules for that
  repository.

## Reviewing

Anyone can review, and AI reviews are welcome too. A maintainer approves and
merges; an AI review is input to that, not an approval.

Check, in this order:

1. **Does it do what it says,** and only that? Unrelated changes go in
   another PR.
2. **Standards:** does it follow [our standards](#our-standards)? In
   particular the page rules in GUIDE.md (no `innerHTML`, no inline script,
   no new outside origins), the contract in CONTRACT.md, and DESIGN.md.
3. **Tests:** is there a test for each behaviour change? Would it fail if the
   change were reverted? For a bug fix, does a test reproduce the bug? Are the
   tests offline and the same every run?
4. **The mesh:** does it send anything new? Is it limited, and is the limit
   tested? Does it respect the airtime budget and the channels people chose?
5. **Privacy and safety:** does any data leave the repeater that didn't
   before? Is it in `docs/ATTRIBUTION.md` and `about/about.toml`?
   Any secrets, injected input, or new dependencies?
6. **Upgrades:** does an existing install keep working after updating? Are
   settings migrated? Is there an Upgrade note in the CHANGELOG?
7. **Docs:** would someone running the plugin know about the change?

When you review:

- Say which comments must be fixed before merging and which are suggestions.
- Ask questions rather than guess. The author, not their AI, should be able
  to answer them.
- If you used AI to review, check what it found before posting. Don't paste
  its output unread.

## Releases

Maintainers release the plugins. They bump the version with
`scripts/set_version.py`, turn `## Unreleased` into the version's section,
and tag it. CI builds the wheel
and the catalogue entry, and the catalogue is updated in a separate pull
request to [texasmesh/opencatalog](https://github.com/texasmesh/opencatalog).
meshkit has no releases: plugins pick up a change by re-vendoring it.

## License

By contributing, you agree your contribution is released under the license of
the repository you contribute to.
