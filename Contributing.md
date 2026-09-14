# Contributing

Give each issue and pull request one clear job. Search existing work first. Open an issue before a
larger change so people can agree on its behaviour and scope.

![The Caelestis issue template picker on GitHub.](images/contributing/issue-forms.png)

## Set up a checkout

Caelestis requires Node.js 22.13 or newer. Corepack installs the pnpm version pinned in the
repository.

~~~sh
corepack enable
pnpm install
pnpm dev
~~~

The development command starts the backend, frontend, and userscript tasks. Cloudflare credentials
are optional for local development. Start one app when you only need one:

~~~sh
pnpm --filter @caelestis/frontend dev
~~~

Read [Self-hosting](Self-hosting) when you need the portable server stack.

## Check your change

Run focused tests while you work. Before opening a pull request, run the checks affected by the
change:

~~~sh
pnpm lint
pnpm check
pnpm test
pnpm build
~~~

Use a real browser check for visual userscript work. Include before-and-after evidence when the
change affects the interface.

## Release notes

Run **pnpm changeset** for every atomic user-visible change. Target every affected deployable app:
userscript, frontend, or backend. Do not target shared, UI, or wire-schema packages directly.
Documentation, tests, and internal maintenance do not need a Changeset.

## Open a pull request

- Link the issue with **Closes #N** when the pull request completes it.
- Use a conventional title, such as **fix(userscript): preserve template placement**.
- Rebase on current main and leave unrelated changes out.
- Say what was broken, what now works, and which checks you ran.
- Allow maintainer edits when you open a pull request from a fork.

By contributing, you agree to follow the
[Code of Conduct](https://github.com/mia-riezebos/Caelestis/blob/main/CODE_OF_CONDUCT.md). Report
vulnerabilities through the [security process](https://github.com/mia-riezebos/Caelestis/security/policy),
not a public issue.
