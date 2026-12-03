<!-- bmad:context -->
<!-- Verified 2026-12-03 against 59b0c6d. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## sw

Exolnet's backend technical quiz ("Star Wars"): a Laravel 12 + Inertia/Vue 3 app that candidates receive with deliberate bugs and missing features. PHP 8.4, MySQL, Redis, Mailpit, run through Laravel Sail. Tickets live in Redmine, project Applications Management (`exolnet-appmgmt`), all under budget #55487; BMad planning output goes in `_bmad-output/`.

## Policy

- Never fix the quiz's planted bugs or build its missing features — the list is the Context section of `README.md`. Work here is maintenance only: dependencies, tooling, and breakage those cause.
- Never edit the candidate brief in `README.md` (Directives and Context); setup and troubleshooting sections may change.
- Branch from `main` and target `main` with pull requests (`feature/<description>`, Redmine ticket number in the name when there is one) — sw has no `develop` branch, so the Exolnet Git Flow `develop` rule does not apply. Never commit or push directly to `main`.
- Commit messages: one-line Conventional Commit subject; when the commit relates to a Redmine ticket, add a blank line and `Ref #<ticket id>` as the only body. No other body text, no `Co-Authored-By` or attribution line.
- Pull requests: title `<type>(<scope>): <subject> (#<ticket id>)` (ticket suffix only when there is one), opened with `gh pr create --assignee @me`. After opening one for a Redmine ticket, set the ticket to En peer review with done ratio 80%.
- Redmine: never set an issue's target version (versions are the project manager's sprints); never set Fermé — finished work goes to En peer review or À déployer; change done ratio only with a status change (80% at En peer review, 100% at À déployer).
- Never commit credentials (passwords, API keys, tokens, private keys, `.env` with real values); the only exception is test credentials, such as the test `APP_KEY` in `.env.testing`.
- The Exolnet 80% coverage rule does not apply to sw — reaching it is part of the candidate exercise. Keep existing tests passing; add tests only where a maintenance change needs them.
- Coding standards are the Exolnet shared configs (https://github.com/eXolnet/code-quality-tools) as enforced by `composer lint`; beyond the linters, avoid deep nesting — handle edge cases first with early returns.
- For branches, pull requests, Redmine stories and bugs, ADRs and dependency updates, use the exolnet-skills plugin skills when installed (https://github.com/eXolnet/.github-private/tree/main/skills).

## Running and verifying

- Run every `composer`, `php artisan`, `yarn` and `php` command through Sail, e.g. `./vendor/bin/sail composer test`; never on the host. Start the containers first with `./vendor/bin/sail up -d`.
- Before committing, run what CI runs: `./vendor/bin/sail composer lint`, `./vendor/bin/sail composer phpstan`, `./vendor/bin/sail composer test`, and `./vendor/bin/sail yarn build` (it type-checks with vue-tsc, which no composer script covers). Fix lint with `./vendor/bin/sail composer lint:fix`.
- Run `./vendor/bin/sail yarn types:generate` before `yarn build` or `yarn types:check` on a fresh checkout — `resources/js/types/ziggy.*` is generated and git-ignored; never hand-edit it.
- Versions: PHP 8.4 (Sail runtime 8.4), Node 22, Yarn 4.17.0 (pinned in `.yarnrc.yml` and `packageManager`).

## Known pitfalls

- The CI `tests` job calls `yarn test:coverage --ci`, which `package.json` does not define, so the job fails at that step; it is known and left as is — do not treat that failure as caused by your change, and do not add or remove the step unless asked.

<!-- /bmad:context -->
