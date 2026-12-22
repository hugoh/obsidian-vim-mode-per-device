# Contributing

Issues and pull requests are welcome. PR titles must follow
[Conventional Commits](https://www.conventionalcommits.org) (`feat: …`,
`fix: …`), which CI checks. PRs are squash-merged, so the title becomes the
commit message and the changelog entry.

## Development

Tooling is managed by [mise](https://mise.jdx.dev) (Bun, hk and the linters):

```sh
mise install
bun install
bun run dev      # rebuild main.js on change
bun test
bun run lint     # eslint-plugin-obsidianmd, the rules the plugin review applies
bun run build    # typecheck + production bundle
hk check --all   # everything CI runs
```

To try a build, symlink or copy `main.js` and `manifest.json` into a test vault's
`.obsidian/plugins/vim-mode-per-device/`.

CI runs `hk check`, which includes the official
[`eslint-plugin-obsidianmd`](https://github.com/obsidianmd/eslint-plugin)
linter, TypeScript and the tests.

## Releasing

Obsidian requires the release tag to equal `manifest.json`'s `version` (with no
`v` prefix), and it reads that version from the default branch. Merging a
`feat`, `fix`, `perf` or breaking change into `main` releases it. In
`.github/workflows/ci.yml`, `version` picks the number, `build` builds the
assets, `tag` commits `manifest.json` and `package.json` and tags that commit,
and `publish` attests and uploads `main.js` and `manifest.json`. They are separate
so that no dependency runs in a job that can push or sign.

`tag` uses the `release` environment, limited to `main`, and its secret
`OBSIDIAN_RELEASE_PRIVATE_KEY`, the key of the app allowed to push there.

`versions.json` maps plugin versions to the oldest Obsidian they support. Add
an entry only when you raise `minAppVersion` in `manifest.json`, in the same
PR. The `obsidian_lint` step flags any API newer than `minAppVersion`.
