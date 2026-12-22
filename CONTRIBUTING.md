# Contributing a plugin

Anyone can propose a plugin by pull request. Maintainers review every one (see
[CODEOWNERS](.github/CODEOWNERS)). The README explains the two forms an entry can take; this page
is the checklist.

## Before you open a PR

- Your plugin works: `claude plugin validate <your-plugin-dir>` passes.
- It has a README and a LICENSE, and contains no secrets, `.env` files, key files or keystores.
- Everything in it is meant to be public. This repository is.
- To report a vulnerability or a malicious plugin, don't open a PR: follow [SECURITY.md](SECURITY.md).

## Form 1: add the plugin to this repository

1. Fork the repository and create a branch.
2. Copy the plugin to `plugins/<name>/`. `.claude-plugin/plugin.json` must have `"name": "<name>"`
   and a semver `"version"`.
3. Add one object to `plugins` in `.claude-plugin/marketplace.json`:
   `{ "name": "<name>", "source": "./plugins/<name>", "description": "…" }`.
4. Run `node scripts/validate-marketplace.mjs .` and `claude plugin validate .`.

To update the plugin later, replace the folder's contents and **bump `version`**. Users only receive
an update when it changes, and CI fails a PR that changes the folder without raising it. If the
folder is generated from another repository, say so in the PR description, and make changes in that
repository.

## Form 2: pin a plugin from your own repository

1. Fork the repository and create a branch.
2. Add one object to `plugins` in `.claude-plugin/marketplace.json` using a `github`, `url` or
   `git-subdir` source. Set `ref` to the release tag, and `sha` to the full 40-character commit that
   tag points to.
3. Run `node scripts/validate-marketplace.mjs . --check-remote`. The repository must be public.

To update the plugin later, tag a new release and open a PR that changes `ref` and `sha`.

## Plugins that ship vendored packages or native binaries

Some plugins commit npm packages under `vendor/` or `node_modules/`, including native `*.node`
libraries. For those:

- Every vendored package must be an unmodified npm release: its `package.json` and files from its npm
  tarball, byte for byte. A `*.node` build the package itself lacks must come unchanged from one of
  its optional platform packages, for example `keyring.darwin-arm64.node` from
  `@napi-rs/keyring-darwin-arm64`. You may leave files out, and add a `LICENSE`, `README` or
  `THIRD_PARTY_NOTICES` the package lacks.
- Packages with a `preinstall`, `install` or `postinstall` script are not accepted. A compiled
  binary outside a vendored package fails: `.node`, `.so`, `.dylib`, `.dll`, `.exe`, `.wasm`, or
  any ELF, Mach-O, Windows or WebAssembly file. So does a folder under `vendor/` or `node_modules/`
  that isn't an npm package.
- CI compares every vendored package with registry.npmjs.org and lists each one, with its npm
  maintainers, in the job summary. That proves the files are the npm release, not that the package
  is the one you meant, so reviewers check each name and its maintainers. Run the same check with
  `node scripts/verify-vendored.mjs .`.
- Do not ignore `vendor/` or `node_modules/` under `plugins/` in any `.gitignore`.
- Do not use Git LFS. Clones do not download LFS files, so users would get pointer files.
- Put one `THIRD_PARTY_NOTICES` file at the plugin root. It must cover every bundled package's licence,
  the compiled libraries inside the `.node` files, and any third-party JS you bundled.

## Plugin security policy

Hooks, MCP and LSP servers and monitors may run files that ship inside the plugin, for example
`node`, `npx` or `uvx` with a path inside the plugin, relative to its root or under
`${CLAUDE_PLUGIN_ROOT}`. Remote MCP servers are allowed.

CI rejects a hook, MCP server, LSP server or monitor command that:

- pipes downloaded content to a shell or interpreter (`curl … | sh`, `wget … | python3`)
- runs downloaded content through `$(curl …)`, backticks or `<(curl …)`
- saves downloaded content to a file (`curl -o`, `wget` without `-O -`, `-OutFile`, `> file`,
  `| tee`, `| Out-File`), since a later command or hook could run it
- pipes base64-decoded content to a shell or interpreter (`base64 -d … | sh`)
- gives inline code to node, bun, deno, tsx, ts-node, python, perl, ruby, php, pwsh, powershell
  or osascript (`node -e`, `python3 -c`, `perl -e`, `php -r`, `pwsh -Command`, `deno eval`, or a
  program read from `-`, a pipe or a heredoc). Put the code in a file in the plugin, where reviewers
  read it as code. `sh -c` and `bash -c` are fine: their text is shell, which these checks read.
- uses `sudo`
- uses an absolute path, a path under `~` or `$HOME`, or a relative path that leaves the plugin

Environment variable values are not checked, so a data folder under `~` is fine.

CI lists everything a plugin can run or show the model in the pull request's job summary, so
reviewers see it without reading the whole diff: MCP and LSP servers, hooks (commands and prompts),
monitors, `bin/` files, scripts named in skills and HTML comments in Markdown. Each command also
shows the plugin files it uses, and a new or changed file that a command uses, or a new or changed
`bin/` file, is highlighted at the top.

### What CI does not check

These checks are a tripwire, not a sandbox. Code-owner review is the gate for what they miss:

- **What plugin files do.** A command that runs `bin/setup.sh` or `servers/a.mjs` passes whatever
  that file does, including downloading and running code. No static check can read every script,
  language and binary, so reviewers read the files the summary highlights.
- **Packages fetched at run time.** `npx`, `uvx` and similar tools install a registry package when
  the command runs. Pin an exact version; reviewers check the package.
- **Indirection.** The checks read shell text and don't run a shell parser, so a command built at
  run time (`$n -e …`, `eval "$(…)"`), an alias, or an environment value such as `NODE_OPTIONS`
  gets through. Other languages with inline code (`awk`, `sed`, `jq`) are not covered either. For
  this reason the summary lists every command, and the environment variable names of each MCP
  server.

## In the pull request

- Title in [Conventional Commits](https://www.conventionalcommits.org/) form, for example
  `feat(my-plugin): add my-plugin`.
- Every commit signed off for the DCO: `git commit -s`.
- A link to the plugin's source repository, and what changed since the last version.
