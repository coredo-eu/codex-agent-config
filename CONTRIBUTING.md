# Contributing

Contributions are welcome, especially portability fixes, corrections to the
documented behavior, and documentation changes tied to official Codex
documentation.

## Development

1. Fork and clone the repository.
2. Keep changes credential-free and machine-independent: no tokens, account
   details, private transcripts, or user-specific paths.
3. Run `python3 scripts/validate.py` with Python 3.11 or newer.
4. In the pull request, explain the effect on delegation, authority, and
   verification behavior for any change to `AGENTS.md`, `agents/`, or
   `policy/`.

Keep these invariants consistent in the same pull request:

- the seven profiles in `agents/` and the role table in `README.md` agree on
  role name, model, effort, and sandbox, and `scripts/validate.py` is updated
  with them;
- the seven-field task contract in `AGENTS.md` keeps its field names and order;
- `config.example.toml` stays an optional template: every entry is something
  the user reviews and merges, not something the installation applies;
- documentation does not claim more than the validator or the files show.

By contributing, you agree that your contribution is licensed under the MIT
License in this repository.
