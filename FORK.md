# Fork notes (azjhf-dev)

This is a personal fork of [T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops). It is **pinned**, not tracking upstream.

| | |
|---|---|
| Upstream | https://github.com/T-Auto/dsh-ops |
| Pinned version | `v0.5.7` |
| Pinned commit | `d465b75fc9dbb02934077e4645fdbc3b9fa230f6` |
| Upstream default branch | `main` (not followed) |
| License | MIT (unchanged) |
| Fork branch | `dsh-fork` (this branch): the pinned commit plus this file and a README banner. No code changes. |

No pull requests are sent upstream. To update, review the upstream diff first, then move the pin on purpose.

## Vetting notes (checked 2026-12-10 against the pinned tag)

- Scope: a DSH plugin that replaces the default tools (shell, file, search), so it runs commands by design. It is not hidden behaviour.
- No install-time scripts for consumers. The repo has a `prepack` script (build only, for maintainers).
- No exfil domains found in a source grep. The only hard-coded URLs are pinned GitHub release downloads (PortableGit and PowerShell) in `src/shells/pins.ts`, used for Windows shell setup.
- Child-process use is in shell execution, review and shell-upgrade code, as expected for its purpose.
- Upstream: 6.2k stars, MIT. Clears the 1k "use as base" bar.
- Not a security review of every line. Treat it as code that can run commands with your permissions.

## Compatibility with the azjhf-dev/deepseek-harness fork

**Likely mismatch.** The pinned `package.json` declares `dsh >=0.2.2-rc.1 <0.2.3-0 || 0.2.3-alpha.2` and `node ^22.19 || >=24`. The azjhf-dev/deepseek-harness fork is at `0.2.3-alpha.3`, which is outside that range. Not run against it. Expect to either relax the range after testing or pin a dsh-ops release that lists alpha.3.
