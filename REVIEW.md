# REVIEW.md

## Direction

- **Purpose:** the stockindicators.dev landing page, which sends developers to each language's library documentation and packages.
- **Now:** maintenance only: dependency, CI, and security fixes.
- **Not here:** library documentation itself, which each library's own site serves; and new site features while in maintenance.
- **Source:** [open Issues](https://github.com/facioquo/stockindicators.dev/issues)

## Always check

- Are the diff and pull request materials free of private personal information and, in this public repository, of sensitive organizational information, including confidential or proprietary material?
- Does every link the change adds or edits point to a live public page?
- Does a change outside dependency, CI, and security fixes say why it cannot wait?

## Do not report

- Formatting, ESLint, typecheck, and Markdown lint findings; CI enforces them.

## Org review preferences

These are defaults a reviewer weighs, never a checklist in place of its own review.

- The change solves the stated problem at its cause, with the simplest change that does.
- The premise the change rests on holds; a convention copied without its reason is worth questioning.
- Weigh deleting over adding: unused code and speculative options are usually worth raising.
