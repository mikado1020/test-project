# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Repository status

This repository is currently a **minimal / early-stage project**. As of the
last update it contains no application code, build tooling, tests, or
dependency manifests — only a `README.md`.

```
test-project/
├── README.md   # Placeholder content ("hello" / "second line")
└── CLAUDE.md   # This file
```

There is intentionally no framework, language, or package manager committed
yet. Do not assume one exists. When you add the first real code, **update this
file** in the same change so it accurately reflects reality (see "Keeping this
file current" below).

## Repository

- **GitHub:** `mikado1020/test-project`
- **Default branch:** `main`

## Development workflow

Because there is no build system yet, there are no `build`, `test`, or `lint`
commands to run. When you introduce them, document the exact commands here.

### Git conventions

- **Never commit directly to `main`.** Do all work on a feature branch.
- Create a branch, commit with a clear and descriptive message, then push:

  ```bash
  git checkout -b <feature-branch>
  # ... make changes ...
  git add -A
  git commit -m "Describe the change"
  git push -u origin <feature-branch>
  ```

- Keep commits focused and self-contained; write commit messages that explain
  *why* a change was made, not just *what* changed.
- Only open a pull request when it is explicitly requested.

## Conventions for AI assistants

- **Match reality, not assumptions.** This is a near-empty repo — don't
  scaffold folders, configs, or dependencies that weren't requested.
- **Prefer the smallest change that satisfies the request.** Avoid introducing
  frameworks or tooling unless asked.
- **Verify before you claim.** If you add code, actually run whatever
  build/test commands exist before reporting success.
- **Work on the designated branch** and push there; do not push to `main`
  without explicit permission.

## Keeping this file current

Whenever the codebase changes in a way that affects how someone works in it,
update this file in the same commit. In particular, revisit it when you:

- add a language, framework, or package manager,
- introduce build / test / lint / run commands,
- establish a directory layout or module structure, or
- adopt project-specific coding conventions.

Replace the "Repository status" section above with a real description of the
codebase structure once actual code lands.
