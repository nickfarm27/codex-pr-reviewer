# Set up Nicholas PR Review

Install the private, report-only review skill at user scope on macOS or Linux. Installation never enables the scheduled dispatcher, creates review state, or modifies a project repository.

## Before you start

You need Codex, Claude Code, or another Agent Skills-compatible client, plus curl, Git, and the [GitHub CLI](https://cli.github.com/). On macOS with Homebrew:

```sh
brew install git gh
```

You also need access to the GitHub repositories being reviewed and the Linear workspace containing their related issues. Connect the Linear plugin inside Codex. The Claude Code installer can start Linear OAuth.

## Level 1 — one-command installation

The installer detects Codex and Claude Code, downloads the latest `peer-v*` release, verifies its SHA-256 checksum, installs the skill and runs diagnostics. For Claude Code it also configures the read-only Linear MCP server. Existing Linear connections keep their permissions.

```sh
/bin/bash <(curl -fsSL https://raw.githubusercontent.com/nickfarm27/codex-pr-reviewer/main/peer/install) --host auto
```

Use `--host codex` or `--host claude` to configure only one agent. The installer is safe to rerun and refuses to replace unrelated files, directories, skill links, or MCP configurations.

If the machine cannot open interactive OAuth during installation, add `--skip-oauth`, then run the printed setup or login command later. Codex setup does not add a Linear server or trigger Linear OAuth.

## Level 2 — ask your agent to install it

Open Codex or Claude Code and paste the instruction in [INSTALL_PROMPT.md](INSTALL_PROMPT.md). The agent first inspects the bootstrap script, runs the same one-command installation, pauses for your OAuth approvals, and reports the installed version and diagnostics.

This is the easiest option for someone who does not want to operate the terminal themselves. It performs the same installation as Level 1 and does not add files to their current project.

## Level 3 — manual installation and troubleshooting

Use this path when you want to inspect each step or need a custom agent location.

### 1. Authenticate GitHub

```sh
gh auth login
gh auth status
```

### 2. Download the peer package

Download the matching `.tar.gz` and `.sha256` files from the [latest GitHub Release](https://github.com/nickfarm27/codex-pr-reviewer/releases), then verify and extract them:

```sh
cd ~/Downloads
shasum -a 256 -c nickfarm27-pr-review-X.Y.Z.tar.gz.sha256
mkdir -p ~/.local/share
tar -xzf nickfarm27-pr-review-X.Y.Z.tar.gz -C ~/.local/share
```

Replace `X.Y.Z` with the release version. Keep the extracted directory in place because the installed skill links point to it.

Alternatively, use a repository checkout:

```sh
git clone --depth 1 https://github.com/nickfarm27/codex-pr-reviewer.git ~/.local/share/codex-pr-reviewer
```

### 3. Register the skill

For a peer-only release:

```sh
~/.local/share/nickfarm27-pr-review/setup --host auto --skip-doctor
```

For a repository checkout:

```sh
~/.local/share/codex-pr-reviewer/peer/setup --host auto --skip-doctor
```

Use `--host codex` or `--host claude` for one client. Codex is installed at user scope under `~/.agents/skills`; Claude Code uses `~/.claude/skills`.

For another Agent Skills-compatible client, provide its user-level skill directory:

```sh
~/.local/share/nickfarm27-pr-review/setup \
  --host custom \
  --skills-dir /path/to/agent/skills \
  --skip-doctor
```

### 4. Connect Linear

In Codex, connect the standard Linear plugin to the relevant workspaces. The reviewer matches the workspace URL, checks the linked issue, and uses that connection for all related reads. Include a direct issue link to disambiguate a key that exists in more than one workspace. The installer cannot inspect the plugin accounts, so access is verified when you invoke the skill.

The plugin can write. NPR's instructions allow only specific reads. If you require read-only permissions at the server, use a client without the plugin and configure the fallback below.

For Codex without the plugin:

```sh
codex mcp add nickfarm27-linear-readonly --url https://mcp.linear.app/mcp/readonly
```

For Claude Code:

```sh
claude mcp add --scope user --transport http nickfarm27-linear-readonly https://mcp.linear.app/mcp/readonly
claude mcp login nickfarm27-linear-readonly
```

Codex starts OAuth as part of `mcp add`; do not run a second login command. The native Claude plugin already declares this read-only server; approve its OAuth prompt when Claude first connects. For another client, add the same namespaced server and URL at user scope and complete OAuth.

The fallback does not replace any existing `linear` connection. Only the exact read-only MCP endpoint is accepted as a fallback.

### 5. Verify the installation

For a peer-only release:

```sh
~/.local/share/nickfarm27-pr-review/bin/doctor --host auto
```

For a repository checkout:

```sh
~/.local/share/codex-pr-reviewer/peer/bin/doctor --host auto
```

Use the corresponding single-host or custom-host arguments when appropriate. Restart or reload the agent if the skill does not immediately appear.

### Native Claude Code plugin alternative

Claude Code can install directly from the repository marketplace:

```sh
claude plugin marketplace add nickfarm27/codex-pr-reviewer
claude plugin install nickfarm27-pr-review@nickfarm27-tools --scope user
```

## Run the first review

Open the repository containing the pull-request branch and invoke the skill explicitly:

```text
$nickfarm27-pr-review Review https://github.com/owner/repository/pull/123
```

Before reviewing code, the skill checks its installed release, resolves the exact GitHub pull request, and reads a trustworthy related Linear issue. The result stays in the conversation; it does not modify or comment on the pull request.

## Update or remove it

For the one-command or peer-release installation:

```sh
~/.local/share/nickfarm27-pr-review/upgrade
~/.local/share/nickfarm27-pr-review/uninstall --host auto
```

For a repository checkout:

```sh
~/.local/share/codex-pr-reviewer/peer/upgrade
~/.local/share/codex-pr-reviewer/peer/uninstall --host auto
```

For the native Claude plugin:

```sh
claude plugin update nickfarm27-pr-review@nickfarm27-tools
claude plugin uninstall nickfarm27-pr-review@nickfarm27-tools
```

Reload the agent after an update.

## Common blockers

- **A prerequisite is missing:** install the command named by the bootstrapper, then rerun the same command.
- **GitHub cannot be read:** run `gh auth login` and confirm access with `gh auth status`.
- **Linear is unavailable:** in Codex, check the plugin connection for the workspace in the issue URL. For the read-only fallback, run `mcp get nickfarm27-linear-readonly` for the relevant client, complete the printed setup or login command, and confirm that the URL is `https://mcp.linear.app/mcp/readonly`.
- **No Linear issue can be identified:** link the issue in the pull-request title or description, or provide it when invoking the skill.
- **An existing skill blocks setup:** installation never overwrites another entry. Inspect and remove or rename the conflicting `nickfarm27-pr-review` entry only when you know it is safe.
- **An existing Claude Code MCP server named `nickfarm27-linear-readonly` uses another URL:** the bootstrapper stops to preserve that connection. Resolve that configuration manually.
