# Agent instructions

Use `pnpm` to install dependencies and run package scripts.

## Code style

- Use kebab-case for CLI flags, such as `--auto-connect`.
- Use [`cli/src/color.rs`](cli/src/color.rs) for CLI colors so output respects `NO_COLOR`.
- Avoid emojis in code, output, and documentation. Symbols such as ✓, ✗, →, and ⚠ are fine.
- Rephrase prose that uses double hyphens or em dashes as punctuation. Let editors and renderers wrap Markdown and MDX prose.

## User-facing changes

Use the [technical-writer skill](.agents/skills/technical-writer/SKILL.md) when editing prose, including documentation, changelogs, and contributor-facing messages.

Update these locations when a change affects human users or agents:

1. CLI help in [`cli/src/output.rs`](cli/src/output.rs) and relevant source comments.
2. The README when installation, the quick start, or the command groups change. Link to the docs site for details.
3. The relevant [core skill reference](skill-data/core/references/) and, for workflow changes, [`skill-data/core/SKILL.md`](skill-data/core/SKILL.md). Keep the core skill focused on the browser loop, refs, waits, common tasks, troubleshooting, safety, and reference routing. Add a routing row for each new reference. Reserve [`skills/agent-browser/SKILL.md`](skills/agent-browser/SKILL.md) for discovery through `npx skills add`.
4. The corresponding MDX page under [`docs/content/docs/`](docs/content/docs/).

Keep MCP tools in [`cli/src/mcp.rs`](cli/src/mcp.rs) aligned with CLI commands, flags, behaviors, output, environment variables, and parser semantics. Add a dedicated tool for a CLI command or document why it is omitted. Delegate through the canonical CLI parser where possible and test parity.

## Documentation site

Use HTML `<table>` in MDX and put page titles and descriptions in frontmatter. Render each title once.

For docs site changes, run the docs checks in [CI](.github/workflows/ci.yml) and update frozen route fixtures only for deliberate changes to the public contract. The route suite starts a production server.

Vercel builds from `docs/` with **Include source files outside of the Root Directory in the Build Step** enabled. Keep the docs and root package-manager pins aligned and use the frozen Corepack commands in [`docs/vercel.json`](docs/vercel.json) with the shared workspace, lockfile, and patches.

## Dashboard

Use shadcn dialogs in place of native browser dialogs. Name files and directories in kebab-case.

## Releases

Prepare releases in one PR. Write the changelog by hand in the maintainer’s voice and format.

1. Bump `package.json` and run `pnpm version:sync`.
2. Add the new version to [`CHANGELOG.md`](CHANGELOG.md). Review commits since the last tag, group changes under descriptive headings, cite PR numbers, and include a `### Contributors` section with GitHub usernames. Keep the `<!-- release:start -->` and `<!-- release:end -->` markers around only the current release notes, after the version heading.
3. Add a matching entry at the top of the [docs changelog](docs/content/docs/changelog.mdx). Follow its `v` version prefix, full date, and separator format.
4. Merge the release PR to `main`. The [release workflow](.github/workflows/release.yml) checks for the corresponding GitHub release and, if absent, builds the fork's current binary matrix and extracts the marked changelog text.

## Architecture and tests

The Rust browser daemon lives in [`cli/src/native/`](cli/src/native/). Follow the [README development checks](README.md#development) for formatting, lint, unit tests, and serial browser E2E tests. Install Chrome for the Chrome E2E tests. Those tests are ignored by normal `cargo test`.

For Obscura, run `cargo test --locked -j 2 obscura -- --test-threads=1` from `cli/` for the engine-independent checks. To verify the browser, run `OBSCURA_BIN=/absolute/path/to/obscura cargo test --locked -j 2 e2e_obscura -- --ignored --test-threads=1`. This command requires a launchable local binary. See the [fixture and coverage](cli/src/native/e2e_tests.rs) for how the tests isolate the browser and what they verify.

<!-- opensrc:start -->

## Source Code Reference

Source code for dependencies is available in `opensrc/` for deeper understanding of implementation details.

See `opensrc/sources.json` for the list of available packages and their versions.

Use this source code when you need to understand how a package works internally, not just its types/interface.

### Fetching Additional Source Code

To fetch source code for a package or repository you need to understand, run:

```bash
npx opensrc <package>           # npm package (e.g., npx opensrc zod)
npx opensrc pypi:<package>      # Python package (e.g., npx opensrc pypi:requests)
npx opensrc crates:<package>    # Rust crate (e.g., npx opensrc crates:serde)
npx opensrc <owner>/<repo>      # GitHub repo (e.g., npx opensrc vercel/ai)
```

<!-- opensrc:end -->
