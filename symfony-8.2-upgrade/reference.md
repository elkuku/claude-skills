# Symfony 8.2 upgrade reference

A checklist for moving a Symfony 8.1 project to 8.2. It is based on the
"New in Symfony 8.2" blog series
(https://symfony.com/blog/category/living-on-the-edge/8.2) and on the upgrade of
the symfony-starter template.

Sections 1 to 4 are what most projects need. Section 5 lists optional
simplifications. Section 6 lists the 8.2 changes by topic, so you can check
the features your project uses.

Tags: **[DEPRECATION]**, **[BC BREAK]**, **[BEHAVIOR CHANGE]**,
**[NEW DEFAULT]**.

## 1. Update the packages

```bash
composer update "symfony/*"
make tests          # or your full test suite
```

- The constraint `"symfony/*": "8.*"` and `extra.symfony.require: "8.*"` allow 8.2
  without a change to `composer.json`.
- 8.2 generates `config/reference.php` and a new `config/schema.json` (the
  JSON schema of the configuration). Commit both.
- The `symfony/security-csrf` 8.2 recipe adds
  `config/packages/csrf_protection.yaml` (stateless token IDs `authenticate`,
  `logout`, `switch_user`). The `symfony/form` recipe then keeps only `submit`
  in `config/packages/form.yaml` (renamed from `csrf.yaml`).
- After the update, delete `var/cache/prod` before warming the prod cache. A
  prod container compiled by 8.1 fails with a `ConnectionFactory::__construct()`
  TypeError from DoctrineBundle.

## 2. Fix what the update breaks

- **[BEHAVIOR CHANGE]** `#[IsCsrfTokenValid]` now throws
  `Symfony\Component\Security\Http\Exception\InvalidCsrfTokenException`, an
  `HttpException(403)`. Before, it was an authentication failure, and the
  firewall redirected to the login page. Tests that expect a redirect for an
  invalid token must expect a 403. A controller can also take a nullable
  `?InvalidCsrfTokenException $e` argument to handle the failure itself.
- **Tests that write into `var/log/` can fail in CI only.** After the update,
  nothing in the test run may create `var/log/` before such a test runs. On a
  fresh checkout, `file_put_contents('var/log/deploy.log', ...)` then fails
  with only a warning, the test continues without the file, and its
  assertions fail. Locally `var/log/` already exists, so the tests pass.
  Create the folder in `setUp()`:

  ```php
  new Filesystem()->mkdir(\dirname($this->logFile));
  ```

  Reproduce it locally by moving `var/log/` aside and running the tests.
- **[BEHAVIOR CHANGE]** Mailer and Notifier test assertions see the emails of
  all requests made by the test client, not only the last one. Tests that
  expect "no email" after a second request must change.
- **[BEHAVIOR CHANGE]** Serializer: PHPDoc types are inherited from parent
  members. A property typed `array` whose parent declares
  `@var list<OrderLine>` is now denormalized into `OrderLine` objects. Add
  `@var array<mixed>` to keep the old behavior.
- **[BEHAVIOR CHANGE]** Serializer: in `list<A|B>`, an element that matches no
  union member now throws.
- **[BEHAVIOR CHANGE]** Denormalizing into a `Doctrine\Common\Collections\Collection`
  property creates an `ArrayCollection` (`CollectionDenormalizer`).
- **[BEHAVIOR CHANGE]** `#[IsGranted]` with a subject that reads a
  `#[MapRequestPayload]`, `#[MapQueryString]` or `#[MapUploadedFile]` argument:
  the payload is mapped and validated first. Voters now receive the mapped
  object, and an invalid payload returns a validation error, not a 403.
- **[BEHAVIOR CHANGE]** `#[RateLimit]` and `#[Lock]` act before argument
  resolution and before `#[IsGranted]`. Requests denied by `#[IsGranted]`
  consume tokens, and an unauthorized user can get a 409 instead of a 403.
- **[BC BREAK]** HttpClient no longer follows HTTPS to HTTP redirects. The 3xx
  response is returned, and `getInfo('redirect_url')` holds the target.
- **[BC BREAK]** HttpClient `http_version: '2.0'` means HTTP/2 with prior
  knowledge. HTTP/1.1-only servers become unreachable with it.
- **[BC BREAK]** Subclasses of `HttpOptions` that override `buffer()` must type
  the argument `mixed`.
- **[BEHAVIOR CHANGE]** HttpClient: a `query` or `body` list whose first item
  is an array, like `[['a' => 'b']]`, encodes as `a=b` (was `0[a]=b`).
- **[BEHAVIOR CHANGE]** Console help and command lists wrap descriptions at the
  terminal width.
- **[BEHAVIOR CHANGE]** Remember-me users now also get the re-authentication
  entry point when a voter asks for re-authentication.
- **[BEHAVIOR CHANGE]** Logins with an unknown username now hash the password
  too (timing hardening), unless `expose_security_errors` is `all`.

## 3. Remove the deprecations

Find them with:

```bash
symfony console cache:clear
symfony console debug:container --deprecations
vendor/bin/phpunit --display-deprecations
```

The 8.2 deprecations, with their replacement:

| Deprecated | Use instead |
| --- | --- |
| `resource: security.route_loader.logout` in `config/routes/security.yaml` | `resource: security.route_loader` (logout and OIDC routes of all firewalls) |
| `access_control` entries with several `roles`, or `roles` plus `allow_if` | one `allow_if` expression |
| Several attributes passed to `AccessDecisionManager::decide()` | one attribute per call |
| `migrate_from` on `plaintext`, `pbkdf2`, `sha512`, `md5` hashers | migrate to `auto` |
| `UriSigner::sign()` without an expiration (required in 9.0) | pass an expiration, or set `framework.uri_signer.expiration` |
| `addListener()`, `addSubscriber()`, `removeListener()`, `removeSubscriber()` on the shared `event_dispatcher` | register listeners as services; `ScopedEventDispatcher` for temporary listeners |
| Autowiring `Symfony\Component\EventDispatcher\EventDispatcherInterface` to only dispatch | `Symfony\Contracts\EventDispatcher\EventDispatcherInterface` |
| Autowiring aliases of implementations (webhook request parsers, `JsonStreamWriter`/`JsonStreamReader`, Security `Firewall`) | the interface with `#[Target('...')]` |
| Unrestricted `constant()` and `enum()` in expressions | `ConstantFunctionProvider` with allowed names |
| `FormTypePasswordHasherExtension`, `PasswordHasherListener::registerPassword()` / `hashPasswords()` | hash the password in your own code |
| `sign` option of `#[AsMessageHandler]` | `sign: true` on the transport |
| JSON object (non-sequential keys) in a `list<T>` property when denormalizing | send a JSON array |

Tools can be deprecated too. Rector: `->withPreparedSets(earlyReturn: true)` is
no longer applied. Its rules moved to the `codeQuality` and `codingStyle` sets.

## 4. Update the recipes

```bash
composer recipes                       # lists "update available"
composer recipes:update <package> -n   # one recipe at a time, one commit each
```

Review each diff. Conflicts are normal in customised files.

- **Don't commit `doctrine/doctrine-migrations-bundle` as it comes.** See
  section 4a.
- **Root keys.** The 8.2 recipes configure each component at its own root key
  (`asset_mapper:`, `mailer:`, `messenger:`, `notifier:`, `router:`,
  `translation:`, `validation:`, `cache:`), not under `framework:`.
  `debug:config framework asset_mapper` confirms that
  `framework.asset_mapper` is an alias of the root key.
- **Dropped config.** The recipes remove settings that are now defaults. Check
  that your app didn't rely on a different value:
  - `framework.session.storage_factory_id: session.storage.factory.mock_file` in
    `when@test`: now the default when `framework.test` is true.
  - The low-cost `password_hashers` in `when@test`: hashers use the lowest cost
    when `framework.test` is on. **[NEW DEFAULT]**
  - `validation.not_compromised_password: false` in `when@test`: now the default
    when `framework.test` is on. **[NEW DEFAULT]**
  - `asset_mapper.missing_import_mode`: now `strict` in debug, `warn`
    otherwise.
  - `router.strict_requirements: null` in prod: now `true` in debug, `null`
    otherwise.
  - `property_info.with_constructor_extractor: true` (the file is deleted).
  - `framework.default_locale: en` (the default).
  - Doctrine `type: attribute`, `is_bundle: false` and `type: pool`.
- **security-bundle** adds `user_checker_on_refresh: true` (runs the user checker
  on every request, so an account disabled mid-session is logged out) and
  imports routes as `_security` with `security.route_loader`. It also adds
  `provider: users_in_memory`: don't keep that if you have your own provider.
- **asset-mapper** adds `metadata_dir: '%kernel.project_dir%/var/assets'` and
  `minimum_release_age: 604800`. Keep your own options, like
  `importmap_polyfill: false`. The recipe can add a second `{% block importmap %}`
  to `base.html.twig`: remove the duplicate.
- **twig-bundle** rewrites `base.html.twig` and adds a FrankenPHP hot-reload
  snippet. Keep your template unless you use FrankenPHP.
- **framework-bundle** adds `framework.session.isolate_attributes: true`,
  `.symfony.local.yaml`, a `.gitignore` rule for the decryption keys of all
  environments (except dev and test), and **replaces `AGENTS.md`**. Merge your
  own instructions back if you had any.
- **web-profiler-bundle** adds `framework.profiler.excluded_paths` for
  `^/\.well-known/` and `^/favicon\.ico$` in dev.
- Most recipes add a `# yaml-language-server: $schema=...` first line.

Then run `lint:container`, `lint:yaml config`, `lint:twig templates`, the test
suite, and a prod cache warmup.

## 4a. The doctrine-migrations-bundle recipe

Recipe 3.7 (for Symfony 8.2 apps) changes `config/packages/doctrine_migrations.yaml`
from `'DoctrineMigrations': '%kernel.project_dir%/migrations'` to
`'App\Migrations': '%kernel.project_dir%/src/Migrations'`, adds
`enable_service_migrations: true` (migrations become autowired services), and
moves `migrations/.gitignore` to `src/Migrations/.gitignore`. **It doesn't move
the migration files or change their namespace.**

On a project that already uses recipe 3.7 (`src/Migrations`, `App\Migrations`),
the 8.2 update only changes the recipe `ref` in `symfony.lock`: no config,
files or database change. Check with `git diff --cached` and
`doctrine:migrations:status`, then commit it. (Before the 3.7 recipe was
published, the Flex server only knew 3.1, and an "update" moved such a project
back to `migrations/` / `DoctrineMigrations`. That no longer happens.)

Doctrine records the migrations it ran by class name in the
`doctrine_migration_versions` table (`DoctrineMigrations\Version20240525151359`).
After the recipe alone, `doctrine:migrations:status` shows every executed
migration as "executed unavailable" and 0 available. After the files are moved
but before the rows are renamed, it shows them all as **new**, and
`bin/deploy` (or any `migrate -n`) runs them all again on the existing schema.

Choose one:

1. **Skip the recipe.** Stay on 3.1. Nothing changes, and `composer recipes`
   keeps listing the update.
2. **Move everything** (tested on a MariaDB project with 25 migrations):
   1. Back up the table of the dev database, e.g.
      `mariadb-dump ... doctrine_migration_versions > backup.sql`.
   2. Apply the recipe, then move the files and change their namespace:
      ```bash
      git mv migrations/*.php src/Migrations/
      sed -i 's/^namespace DoctrineMigrations;$/namespace App\\Migrations;/' src/Migrations/*.php
      rmdir migrations
      ```
   3. Rename the rows. The statement is idempotent (a second run changes 0
      rows) and keeps `executed_at`:
      ```bash
      php bin/console dbal:run-sql "UPDATE doctrine_migration_versions SET version = CONCAT('App\\\\Migrations\\\\', SUBSTRING(version, 20)) WHERE LEFT(version, 19) = 'DoctrineMigrations\\\\'"
      ```
      `DoctrineMigrations\` is 19 characters, so `SUBSTRING(version, 20)` is
      the bare class name. SQL doubles each backslash, and bash in double
      quotes doubles it again, so the command line has four. Undo:
      ```bash
      php bin/console dbal:run-sql "UPDATE doctrine_migration_versions SET version = CONCAT('DoctrineMigrations\\\\', SUBSTRING(version, 16)) WHERE LEFT(version, 15) = 'App\\\\Migrations\\\\'"
      ```
      Test both commands exactly as written. Only tested on MariaDB. On
      PostgreSQL a backslash in a standard string isn't an escape, so the SQL
      needs single backslashes (two on the command line): check before use.
   4. Check: `doctrine:migrations:status` shows all executed, 0 new, 0
      "executed unavailable", and `migrate -n --allow-no-migration` says
      "Already at the latest version".
   5. Check a fresh database too (CI does this): drop and create the test
      database, `doctrine:migrations:migrate -n`, `doctrine:schema:validate`.
   6. The migrations are now under `src/`, so PHPStan, Rector and
      PHP-CS-Fixer see them. Rector may want to rewrite old migrations
      (`SimplifyQuoteEscapeRector`): skip `src/Migrations` in `rector.php`
      instead of changing migrations that already ran.
   7. Write the prod steps into the project, e.g.
      `docs/migrations-namespace.md`, with both SQL statements.

   **Order on every existing database (prod, copies):** run the rename once,
   before the `bin/deploy` that ships the moved files (before or after
   `git pull`). Don't run it earlier while the old code can still be deployed:
   that deploy's `migrate` would then find "executed unavailable" migrations.
   New databases need nothing. A migration can't do the rename itself, because
   Doctrine plans the run before any migration executes.

   The dev database used for the test is renamed: on the default branch,
   before the merge, Doctrine sees the migrations as new. Don't run `migrate`
   there, or run the undo statement.

## 5. Optional simplifications

- **Entry point.** Replace a custom `AuthenticationEntryPointInterface` that
  only redirects to the login route with the firewall option
  `entry_point_path: app_login` (a path, a URL or a route name). It can't be
  combined with `entry_point`.
- **Doctrine entity auto-discovery** (DoctrineBundle 3.4+, ORM 3.6+). Remove
  `auto_mapping` and `mappings` from `doctrine.yaml`. Classes with
  `#[ORM\Entity]` are discovered by the container scan. If `services.yaml`
  excludes `../src/Entity/`, remove the exclusion. Check with
  `doctrine:mapping:info`. Use `auto_discover_entities: true` to keep other
  mapping settings.
- **Defaults.** `remember_me.secret: '%kernel.secret%'`, `remember_me.path: /`
  and `logout.target: /` are defaults and can be removed.
- **Logout with POST.** Declare the logout route yourself and point the
  firewall to it:

  ```yaml
  # config/routes/security.yaml
  app_logout:
      path: /logout
      methods: [POST]
  ```

  ```yaml
  # config/packages/security.yaml, in the firewall
  logout:
      path: app_logout
      enable_csrf: true
  ```

  In Twig, use `logout_button('Log out', attr: {...}, form_attr: {...})`, or
  build the markup yourself with `logout_form()`, which returns `action` and
  `fields` (including the CSRF token):

  ```twig
  {% set logout = logout_form() %}
  <form method="post" action="{{ logout.action }}">
      {% for name, value in logout.fields %}
          <input type="hidden" name="{{ name }}" value="{{ value }}">
      {% endfor %}
      <button type="submit" class="dropdown-item">Log out</button>
  </form>
  ```

  A GET to `/logout` then returns 405, so a link or a prefetch can't end the
  session. Update the tests that log out with GET.
- **Test helpers.** `MessengerAssertionsTrait` with `consumeQueuedMessages()`,
  `#[UseRecord]` to record and replay HTTP calls, `WebhookAssertionsTrait`,
  `createClient(['configure_container' => ...])`.
- **`|raw` on translations** with HTML: use `|trans_html(tags: {...})`, which
  escapes everything that isn't declared.

## 6. What's new in 8.2, by topic

Links point to the blog posts. Check the topics your project uses.

### Security
- Route option `firewall` (`#[Route(..., firewall: 'api')]`). `security.route_loader`
  loads the routes of all firewalls. `entry_point_path` firewall option.
  ([Firewalls and Routes](https://symfony.com/blog/new-in-symfony-8-2-firewalls-and-routes))
- `user_checker_on_refresh` (default false) and `CheckRefreshedUserEvent`.
  `isGrantedForUser(null, ...)` and Twig `is_granted_for_user()`.
  `use_referer` after a failed login. CSRF-protected `switch_user` with
  `impersonation_form()`.
  ([Security Improvements](https://symfony.com/blog/new-in-symfony-8-2-security-improvements))
- Logout with POST: `logout_form()`, `logout_button()`, `impersonation_button()`.
  `logout.target: ~` lets the logout route's controller return the response.
  OIDC back-channel logout.
  ([Safer and More Flexible Logout](https://symfony.com/blog/new-in-symfony-8-2-safer-and-more-flexible-logout))
- Sudo mode: `IS_AUTHENTICATED_RECENTLY` (2 hours) and
  `IS_AUTHENTICATED_VERY_RECENTLY` (5 minutes), configurable with
  `security.recent_authentication_lifetime` and
  `security.very_recent_authentication_lifetime`. Remember-me users never pass.
  ([Sudo Mode](https://symfony.com/blog/new-in-symfony-8-2-sudo-mode))
- Authentication methods on the token (`getAuthenticationProofs()`),
  `AuthenticationMethodBadge`, `Vote::requestReAuthentication()`.
  ([Proving Authentication Methods](https://symfony.com/blog/new-in-symfony-8-2-proving-authentication-methods))
- `oidc_login` authenticator (Authorization Code Flow with PKCE).
  ([OpenID Connect Login](https://symfony.com/blog/new-in-symfony-8-2-openid-connect-login))
- Role hierarchy wildcards (`ROLE_BLOG_*`) and the `debug:roles --tree` command.
  ([Role Hierarchy Wildcards](https://symfony.com/blog/new-in-symfony-8-2-role-hierarchy-wildcards-and-debugging))
- `is_granted()` and `current_user()` in Validator `Expression`/`When`
  constraints and in controller attribute expressions.
  ([Security Expressions Everywhere](https://symfony.com/blog/new-in-symfony-8-2-security-expressions-everywhere))
- Secret rotation: `remember_me.secret`, `login_link.secret`,
  `framework.uri_signer.secret` and the Messenger signing secret accept a list
  (the first signs, all verify).
  ([Signed Transports and Secret Rotation](https://symfony.com/blog/new-in-symfony-8-2-signed-transports-and-secret-rotation))
- Signed URLs: `$version` argument (single-use links), expiration required in
  9.0, signed extra parameters on login links.
  ([Single-Use and Safer Signed URLs](https://symfony.com/blog/new-in-symfony-8-2-single-use-and-safer-signed-urls))

### Controllers and routing
- A nullable argument typed with the exception lets the controller handle a
  failed `#[IsCsrfTokenValid]`, `#[IsSignatureValid]`, `#[Lock]` or
  `#[RateLimit]`. `#[RecoverableAttribute]` for your own attributes.
  ([Recovering from Controller Attribute Failures](https://symfony.com/blog/new-in-symfony-8-2-recovering-from-controller-attribute-failures))
- Union and intersection types autowire in controllers. `#[MapQueryParameter]`
  and `#[MapRequestHeader]` accept any resolvable type. `#[MapDateTime(format:)]`.
  `#[MapEntity]` on an `array` argument uses `findBy()`. `#[MapQueryString(key:)]`
  accepts JSON.
  ([Smarter Controller Arguments](https://symfony.com/blog/new-in-symfony-8-2-smarter-controller-arguments))
- `#[Lock]` on controllers (409 on a concurrent request by default).
  ([Locking Controllers](https://symfony.com/blog/new-in-symfony-8-2-locking-controllers))
- `_query` route default, `add_condition` on imports, `RequestContext::runWith()`.
  ([Routing Improvements](https://symfony.com/blog/new-in-symfony-8-2-routing-improvements))
- Expressions compiled at cache warmup, `lint:expressions` command.
  ([Validated and Compiled Expressions](https://symfony.com/blog/new-in-symfony-8-2-validated-and-compiled-expressions))

### Doctrine
- Entity auto-discovery, `DatePoint` columns without an explicit type,
  DBAL Messenger middleware.
  ([Doctrine improvements](https://symfony.com/blog/new-in-symfony-8-2-doctrine-improvements))
- `#[Encrypted]` columns with the KeyManagement component.
  ([Encrypted Doctrine Columns](https://symfony.com/blog/new-in-symfony-8-2-encrypted-doctrine-columns))
- `#[EntityExists]`, `#[Assert\Cron]` and `#[Assert\Audio]` constraints.
  ([EntityExists, Cron and Audio Constraints](https://symfony.com/blog/new-in-symfony-8-2-entityexists-cron-and-audio-constraints))

### Forms and validation
- A form type guesser that reads PHP types (`->add('capacity')` for `?int`),
  guessed `empty_data`, readonly classes as form data.
  ([Forms That Read Your Types](https://symfony.com/blog/new-in-symfony-8-2-forms-that-read-your-types))
- `#[AsFormType]` and `#[FormField]` on DTOs.
  ([Attribute-based Forms](https://symfony.com/blog/new-in-symfony-8-2-attribute-based-forms))
- `BoundsType`, `FormEvents::POST_VALIDATE`, `choice_help`, `sort_choices`,
  `allow_array_submission`.
  ([Form Improvements](https://symfony.com/blog/new-in-symfony-8-2-form-improvements))
- `PolymorphicCollectionType`, `entry_name` option.
  ([Polymorphic Form Collections](https://symfony.com/blog/new-in-symfony-8-2-polymorphic-form-collections))
- `#[Assert\Callback]` with a closure that returns a bool, `Unique(fields:)` on
  objects, `Valid(restrictGroups: false)`.
  ([Validator Improvements](https://symfony.com/blog/new-in-symfony-8-2-validator-improvements))

### Twig and translations
- `trans_html` filter.
  ([Safer HTML in Translations](https://symfony.com/blog/new-in-symfony-8-2-safer-html-in-translations))
- `{% trans_default_domain 'x' for _self %}`, `translation:update-xliff-sources`,
  better `translation:extract`.
  ([Translation Improvements](https://symfony.com/blog/new-in-symfony-8-2-translation-improvements))

### Frontend
- AssetMapper: `importmap_integrity_algorithms`, `minimum_release_age`,
  `importmap_entries: reachable`, `metadata_dir`. **[BEHAVIOR CHANGE]** compiled
  metadata is ignored in debug mode.
  ([AssetMapper Improvements](https://symfony.com/blog/new-in-symfony-8-2-assetmapper-improvements))

### Testing
- `MessengerAssertionsTrait`, `WebhookAssertionsTrait`, `configure_container`,
  `loginUser()` on stateless firewalls, the `kernel.test_state` tag.
  **[NEW DEFAULT]** low hasher cost, `NotCompromisedPassword` off, and rate
  limiters reset after each test when `framework.test` is on.
  ([Testing Improvements](https://symfony.com/blog/new-in-symfony-8-2-testing-improvements))
- HTTP recorder: `http_client.recorder: true` and `#[UseRecord]`.
  ([HTTP Recorder](https://symfony.com/blog/new-in-symfony-8-2-http-recorder))

### Dependency injection and events
- Lazy proxies per argument, `#[AsCallable]`, `#[AutowireClassMap]`,
  `#[Autoconfigure(factory:)]`, `ShutdownInterface`, `container.remove_if_missing`.
  `enabled: '%env(bool:FOO)%'` now really disables a section.
  ([DependencyInjection Improvements](https://symfony.com/blog/new-in-symfony-8-2-dependencyinjection-improvements))
- Compiled event dispatcher.
  ([Compiled Event Dispatcher](https://symfony.com/blog/new-in-symfony-8-2-compiled-event-dispatcher))
- `before:` and `after:` ordering for listeners, tagged services, decorators
  and message handlers.
  ([Relative Ordering](https://symfony.com/blog/new-in-symfony-8-2-relative-ordering-for-listeners-and-services))
- Workflows from attributes (`#[AsWorkflow]`, `#[Transition]`, enum places).
  ([Attribute-Based Workflows](https://symfony.com/blog/new-in-symfony-8-2-attribute-based-workflows))

### Messenger
- `BatchDispatcher`, `#[AsMessageMiddleware]`, bus `messages` and
  `unwrap_exceptions` options, `#[AsMessageHandler(transport:)]`, handler events,
  `cooldown_strategy` and `priority` transport options, `messenger:show`.
  ([Messenger improvements](https://symfony.com/blog/new-in-symfony-8-2-messenger-improvements))
- Propagated stamps, `identity_stamps`, `ChainStamp`, `DispatchOnFailureStamp`,
  retries on `sync://`.
  ([Messenger Flows](https://symfony.com/blog/new-in-symfony-8-2-messenger-flows))
- Inbox (`inbox: true`), interop serializer, signed transports (`sign: true`).
  ([Messenger Inbox](https://symfony.com/blog/new-in-symfony-8-2-messenger-inbox),
  [Cross-Application Messaging](https://symfony.com/blog/new-in-symfony-8-2-cross-application-messaging),
  [Signed Transports](https://symfony.com/blog/new-in-symfony-8-2-signed-transports-and-secret-rotation))

### Other components
- Serializer: `#[DiscriminatorMapType]`, `skip_invalid_attributes`, generics,
  repeatable `#[SerializedName(groups:)]`, `ignored_groups`, named serializers.
  ([Serializer Improvements](https://symfony.com/blog/new-in-symfony-8-2-serializer-improvements),
  [Generics](https://symfony.com/blog/new-in-symfony-8-2-generics-and-stricter-types-in-the-serializer),
  [Serialization Groups](https://symfony.com/blog/new-in-symfony-8-2-more-flexible-serialization-groups))
- Mailer: rate-limited transports, SMTP `timeout`, Standard Webhooks.
  ([Mailer and Webhook improvements](https://symfony.com/blog/new-in-symfony-8-2-mailer-and-webhook-improvements))
- HttpClient: cache policies, repeated query keys, trailers.
  ([HttpClient Improvements](https://symfony.com/blog/new-in-symfony-8-2-httpclient-improvements))
- RateLimiter: `RateLimiterBuilder`, `#[RateLimit(exposeHeaders: true, if:)]`.
  ([RateLimiter Improvements](https://symfony.com/blog/new-in-symfony-8-2-ratelimiter-improvements))
- Cache: `framework.cache.default_provider` DSN, `cache.adapter.pdo_tag_aware`.
  ([Cache Improvements](https://symfony.com/blog/new-in-symfony-8-2-cache-improvements))
- Lock: MySQL advisory locks, `flock+remove`.
  ([Lock Improvements](https://symfony.com/blog/new-in-symfony-8-2-lock-improvements))
- Console: variadic enum options, deprecated and hidden options, path completion.
  ([Console improvements](https://symfony.com/blog/new-in-symfony-8-2-console-improvements))
- Profiler: `excluded_paths`, `excluded_http_codes`, HTTP client timings.
  ([Profiler Improvements](https://symfony.com/blog/new-in-symfony-8-2-profiler-improvements))
- Redesigned exception page.
  ([Redesigned Exception Page](https://symfony.com/blog/new-in-symfony-8-2-redesigned-exception-page))
- New components: JsonSchema, KeyManagement.
  ([JsonSchema Component](https://symfony.com/blog/new-in-symfony-8-2-jsonschema-component))

Not summarised here (read the posts if the project uses these features): Messenger
outbox and claim check, faster Messenger workers, PGP/MIME emails,
provider-hosted email templates, targeted Cache-Control headers, performance
improvements, console sub-commands, the KeyManagement component, one bundle per
component, and JSON schema for configuration.
