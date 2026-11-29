---
name: symfony-8.2-upgrade
description: Upgrade a Symfony 8.0/8.1 project to Symfony 8.2. Updates the packages, fixes the 8.2 behavior changes and deprecations, applies the recipe updates one by one, and proposes the optional 8.2 simplifications. Use when the user wants to upgrade a project to Symfony 8.2, update its recipes after the 8.2 update, or asks what 8.2 changes for their project.
---

# Symfony 8.2 upgrade

`reference.md` (next to this file) holds the details: behavior changes,
deprecations with their replacements, what each recipe update changes, and the
new features by topic. Read the section a step names before doing that step.

## Hard rules

- Work on a branch, never on the default branch.
- Commit only when the user asks. One commit per step, and one per recipe.
- **Never commit the `doctrine/doctrine-migrations-bundle` recipe update
  without checking what it changes.** From recipe 3.1 it changes the configured
  migrations path and namespace to `src/Migrations` / `App\Migrations` but not
  the migration files, and Doctrine then finds no migrations: follow reference
  section 4a (skip the recipe, or move the files and rename the rows of
  `doctrine_migration_versions`). On a project already on 3.7, the 8.2 update
  only changes the recipe `ref` in `symfony.lock` and is safe to commit.
  Never touch a production database without the user asking for it: the
  rename SQL normally runs there as part of their deploy.
- Read the project's `CLAUDE.md`, `AGENTS.md` and `Makefile` first, and run the
  test suite the way they say (for example `make tests`, which may recreate the
  test database).
- Don't treat a value the recipes drop as a default until `debug:config` or the
  package's `CHANGELOG.md` in `vendor/` confirms it.

## Steps

1. **Check the start.** `composer.json` must allow 8.2 (`"8.*"` in `require`
   and `extra.symfony.require`). The working tree must be clean. Run the test
   suite once so you know which failures already existed.

2. **Update the packages** (reference section 1).
   `composer update "symfony/*"` (or the scope the user wants), then run the
   suite. Delete `var/cache/prod` before any prod cache warmup.

3. **Fix what broke** (reference section 2). Match each failure to a behavior
   change listed there. The common one: `#[IsCsrfTokenValid]` returns 403
   instead of redirecting to the login page. Fix the tests or the code, then
   commit the update with the fixes.

4. **Remove the deprecations** (reference section 3).
   ```bash
   symfony console cache:clear
   symfony console debug:container --deprecations
   vendor/bin/phpunit --display-deprecations
   ```
   Also read the warnings of Rector, PHPStan and PHP-CS-Fixer. Use the table in
   section 3 for the replacements.

5. **Update the recipes** (reference section 4). List them with
   `composer recipes`. Apply one at a time:
   ```bash
   composer recipes:update <package> -n
   ```
   - No conflict: show the diff, check the dropped settings against section 4,
     commit.
   - Conflict: keep the project's customisations, take the recipe's new options
     and the move to root config keys, and drop only what is a default now.
     Keep custom templates such as `base.html.twig`. Watch for a duplicated
     `{% block importmap %}`.
   - framework-bundle replaces `AGENTS.md`: tell the user, and offer to merge
     back their own instructions.
   - doctrine-migrations-bundle: apply it on its own, run
     `doctrine:migrations:status`, show the user what it changes, and follow
     reference section 4a.

6. **Verify.**
   ```bash
   symfony console lint:container
   symfony console lint:yaml config
   symfony console lint:twig templates
   symfony console debug:container --deprecations
   rm -rf var/cache/prod && APP_ENV=prod APP_DEBUG=0 symfony console cache:warmup
   ```
   plus the full test suite. Run the suite once more without `var/log/`, as
   on a fresh CI checkout (`mv var/log var/log.bak`, run, move it back):
   tests that write files into `var/log/` pass locally and fail in CI
   (reference section 2). After pushing, watch the CI run.

7. **Propose the simplifications** (reference section 5). Check which apply
   to the project (custom entry point, Doctrine `mappings`, options set to
   their defaults, logout with GET, `|raw` on translations) and list them with
   a recommendation. Apply only what the user picks, with tests.

8. **Report.** List the commits, the conflicts and how you resolved them, the
   settings the recipes dropped, the skipped recipes, and anything you could
   not verify (for example UI changes not checked in a browser).

## Questions about 8.2

When the user asks what 8.2 changes for their project, search the code for
the features in reference sections 2, 3 and 6, and answer with what applies.
The blog posts are linked in section 6. Read a post when the summary isn't
enough.
