# Security policy

## Supported versions

Security fixes target the latest commit on `main` and the latest release, once
one is published. This project is pre-1.0; review each update before copying
files into your Codex configuration.

## Reporting a vulnerability

If the repository's Security tab offers **Report a vulnerability**, use it. Do
not open a public issue containing credentials, private transcripts, personal
data, machine-specific paths, or exploit details.

If that option is unavailable, open a public issue that says only that you
have a security report, without details, and ask for a private channel; or keep
the report private and contact the maintainer through the identity shown on the
GitHub repository.

Include the affected file and commit, impact, minimal reproduction, and any
suggested mitigation. Never include live tokens or full Codex session state.

## Scope and boundaries

This repository contains instructions, agent profiles, and an example
configuration. It has no server or runtime component. Relevant reports include
instructions or settings that could cause unsafe delegation, privilege or
authority expansion, or credential or private-data exposure, and example
entries that are unsafe as published.

Keep these limits in mind:

- Sandbox values in `agents/*.toml` are defaults; a parent session's live
  permission settings can override them.
- The test runner's ban on source edits is an instruction, not an enforced
  restriction.
- `scripts/validate.py` checks files and documentation consistency. It does
  not test model access, plugin installation, MCP connectivity, or runtime
  permission enforcement.
- `config.example.toml` is a template to review and merge, not a drop-in
  configuration. Its commented high-trust settings
  (`approval_policy = "never"`, `sandbox_mode = "danger-full-access"`) are
  disabled until you enable them; enable them only after a local review.
- Codex, the shell, installed plugins, MCP servers, and the repositories you
  work in remain part of your trusted computing base.
