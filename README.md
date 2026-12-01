# How to Master PHP: The Complete 2027 Roadmap (Modern PHP, Laravel and Symfony)

> A free, staged path from your first `echo` to shipping and maintaining production PHP applications with Laravel or Symfony, with time estimates, the best free resources, projects and the tools professionals use.

**Last reviewed: December 2026** (PHP 8.6, Laravel 13, Symfony 8.2 / 7.4 LTS)

If you want to learn PHP in 2027, or you learned it years ago and want to master *modern* PHP, this roadmap is for you. PHP still powers a large share of the web (WordPress, Drupal, Magento, Wikipedia's MediaWiki, and countless Laravel and Symfony apps), and the language itself has changed more since PHP 7 than most people realize: strict types, enums, readonly classes, attributes, property hooks, a pipe operator and, as of PHP 8.6, partial function application. This guide shows you what to learn, in what order, how long each stage takes, and which free resources are actually worth your time.

---

## Table of contents

- [Who this roadmap is for](#who-this-roadmap-is-for)
- [PHP in late 2026: the state of things](#php-in-late-2026-the-state-of-things)
- [The roadmap at a glance](#the-roadmap-at-a-glance)
- [Stage 0: Set up a modern PHP environment](#stage-0-set-up-a-modern-php-environment-1-2-days)
- [Stage 1: PHP fundamentals](#stage-1-php-fundamentals-3-5-weeks)
- [Stage 2: Modern PHP and object-oriented design](#stage-2-modern-php-and-object-oriented-design-4-6-weeks)
- [Stage 3: The PHP ecosystem: Composer, PSRs, testing, static analysis](#stage-3-the-php-ecosystem-composer-psrs-testing-static-analysis-3-4-weeks)
- [Stage 4: Web fundamentals, databases and security](#stage-4-web-fundamentals-databases-and-security-3-5-weeks)
- [Stage 5: Pick a framework: Laravel or Symfony](#stage-5-pick-a-framework-laravel-or-symfony-6-10-weeks)
- [Stage 6: Production PHP](#stage-6-production-php-ongoing)
- [Stage 7: Mastery](#stage-7-mastery-ongoing)
- [Laravel vs Symfony: detailed comparison](#laravel-vs-symfony-detailed-comparison)
- [What changed in each PHP 8 release](#what-changed-in-each-php-8-release)
- [Best free resources (curated)](#best-free-resources-curated)
- [Paid resources worth considering](#paid-resources-worth-considering)
- [Tools of a professional PHP developer](#tools-of-a-professional-php-developer)
- [Project ideas by level](#project-ideas-by-level)
- [Common mistakes to avoid](#common-mistakes-to-avoid)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Contributing](#contributing)

---

## Who this roadmap is for

| You are... | Start at | Realistic time to "job-ready" |
|---|---|---|
| New to programming | Stage 0 | 6-9 months at ~10 h/week |
| A developer in another language (JS, Python, Java) | Stage 1, skim; focus on Stage 2-3 | 2-4 months |
| A PHP 5/7-era developer returning | Stage 2 + "What changed" section | 4-6 weeks |
| A WordPress developer moving to app development | Stage 2, then Stage 5 | 2-3 months |
| A working Laravel/Symfony dev aiming for senior | Stage 6-7 | Ongoing |

"Job-ready" here means: you can build a CRUD web app with authentication, tests and a database, deploy it, and read other people's PHP code without panic. Time estimates assume consistent practice, not passive video watching.

---

## PHP in late 2026: the state of things

**Supported versions** (from the official [supported versions page](https://www.php.net/supported-versions.php)):

| Branch | Released | Active support until | Security fixes until | Use it? |
|---|---|---|---|---|
| 8.2 | Dec 2022 | Dec 2024 | 31 Dec 2026 | Upgrade now; security support ends this month |
| 8.3 | Nov 2023 | Dec 2025 | Dec 2027 | OK for existing apps (Laravel 13 minimum) |
| 8.4 | Nov 2024 | Dec 2026 | Dec 2028 | Good (Symfony 8.x minimum) |
| 8.5 | Nov 2025 | Dec 2027 | Dec 2029 | **Best pick for new production apps today** |
| 8.6 | 19 Nov 2026 | Dec 2028 | Dec 2030 | Use for learning; production once your libraries support it |

**Best pick for learners:** install PHP 8.5 or 8.6. Everything in this roadmap works on 8.5; the 8.6-only features are labeled.

**Frameworks:**

- **Laravel 13** was released in March 2026 and requires PHP 8.3+. Highlights include PHP attributes for model configuration, a first-party AI SDK, and passkey support in the starter kits ([release notes](https://laravel.com/docs/13.x/releases)). Laravel ships one major version per year.
- **Symfony 8.2** (November 2026) is the current stable release and requires PHP 8.4+. **Symfony 7.4** is the current LTS (bug fixes until November 2028, security fixes until November 2029). Check [symfony.com/releases](https://symfony.com/releases) for the live table.

**Runtime:** [FrankenPHP](https://frankenphp.dev/), a modern PHP app server built on Caddy, became officially supported by the PHP Foundation in 2025 ([announcement](https://thephp.foundation/blog/2025/05/15/frankenphp/)), and its repository now lives at [github.com/php/frankenphp](https://github.com/php/frankenphp). PHP-FPM behind Nginx remains the most common setup.

---

## The roadmap at a glance

```
Stage 0  Environment            1-2 days    PHP 8.5+, Composer, editor, Git
Stage 1  Fundamentals           3-5 weeks   syntax, types, arrays, functions, files, forms
Stage 2  Modern PHP + OOP       4-6 weeks   classes, interfaces, enums, readonly, attributes, SOLID
Stage 3  Ecosystem              3-4 weeks   Composer, PSR-4, PHPUnit/Pest, PHPStan, CS tools
Stage 4  Web + DB + security    3-5 weeks   HTTP, sessions, PDO, SQL, OWASP Top 10
Stage 5  Framework              6-10 weeks  Laravel OR Symfony, build 2-3 real apps
Stage 6  Production             ongoing     deploys, queues, caching, profiling, upgrades
Stage 7  Mastery                ongoing     architecture, internals, open source, async PHP
```

Total to a solid junior/mid level: roughly **5-8 months** at 10-15 hours a week.

---

## Stage 0: Set up a modern PHP environment (1-2 days)

**Goal:** run `php -v` and `composer -V` and see current versions; run a script from your editor.

| OS | Easiest option | Notes |
|---|---|---|
| macOS | [Laravel Herd](https://herd.laravel.com/) (free tier) or Homebrew `brew install php composer` | Herd bundles PHP versions, Nginx and DNS for local sites; also fine for non-Laravel PHP |
| Windows | Laravel Herd for Windows, or WSL2 + Ubuntu ([WSL install guide](https://learn.microsoft.com/en-us/windows/wsl/install)) | WSL2 gives you the same Linux environment you will deploy to |
| Linux | Your distro's packages or the Ondřej Surý PPA on Ubuntu; Composer from [getcomposer.org](https://getcomposer.org/doc/) | Check that your distro ships 8.4+ |
| Any (containers) | [DDEV](https://ddev.com/) or Laravel Sail ([docs](https://laravel.com/docs/13.x/sail)) | Docker-based, reproducible, great for teams |

**Editor:**

- [PhpStorm](https://www.jetbrains.com/phpstorm/) (paid; free for students and for some open-source maintainers) is the most complete PHP IDE.
- VS Code with [Intelephense](https://intelephense.com/) (free core, paid premium features) or [Phpactor](https://phpactor.readthedocs.io/) (free, open source) is an excellent free setup.

**Checklist:**

- [ ] `php -v` shows 8.5.x or 8.6.x
- [ ] `composer -V` works
- [ ] Git installed and configured
- [ ] Your editor shows type errors and "go to definition" works
- [ ] You know [3v4l.org](https://3v4l.org/) exists: it runs a snippet on many PHP versions at once, which is the fastest way to check "does this work on 8.3?"

---

## Stage 1: PHP fundamentals (3-5 weeks)

**Goal:** write small command-line and web scripts confidently.

### What to learn

1. Running PHP: CLI (`php script.php`), built-in server (`php -S localhost:8000`), the `<?php` tag
2. Variables, scalar types (`int`, `float`, `string`, `bool`), `null`
3. Strings: interpolation, heredoc/nowdoc, the `mb_*` functions for Unicode
4. Arrays: indexed vs associative, `foreach`, `array_map`, `array_filter`, `array_reduce`, sorting, destructuring (`[$a, $b] = ...`)
5. Control flow: `if`, `match` (prefer over `switch`), loops
6. Functions: type declarations, return types, default values, named arguments, variadics, closures and arrow functions (`fn($x) => $x * 2`)
7. `declare(strict_types=1);` and why you should put it at the top of every file
8. Errors and exceptions: `try/catch/finally`, `Throwable`, `Error` vs `Exception`
9. Files and JSON: `file_get_contents`, `json_encode`/`json_decode` with `JSON_THROW_ON_ERROR`
10. Superglobals and forms: `$_GET`, `$_POST`, `$_SERVER`, and why you never trust them
11. Including files: `require`, `require_once`, and then why Composer's autoloader replaces most of this

### A taste of modern PHP

```php
<?php

declare(strict_types=1);

enum Status: string
{
    case Draft = 'draft';
    case Published = 'published';
}

final readonly class Post
{
    public function __construct(
        public string $title,
        public Status $status = Status::Draft,
    ) {}
}

$posts = [
    new Post('Hello PHP 8.5', Status::Published),
    new Post('Draft ideas'),
];

$published = array_filter($posts, fn (Post $p) => $p->status === Status::Published);

echo array_first($published)?->title ?? 'none', PHP_EOL; // array_first() is PHP 8.5+
```

### Best free resources for Stage 1

| Resource | Format | Why it's good |
|---|---|---|
| [PHP Manual: language reference](https://www.php.net/manual/en/) | Docs | The source of truth; user notes are mixed in quality, the main text is excellent |
| [Laravel Learn: PHP Fundamentals](https://laravel.com/learn/php-fundamentals) | Video, 10 short lessons, free | Official, modern-PHP focused, very short |
| [Laracasts: PHP for Beginners](https://laracasts.com/series/php-for-beginners-2023-edition) | Video series by Jeffrey Way (50 episodes, ~10.7 h) | Builds a small app from scratch, explains the "why" |
| [Program With Gio (YouTube)](https://www.youtube.com/@ProgramWithGio) | Video course "Learn PHP The Right Way" | Long, free, covers beginner to advanced topics |
| [Exercism PHP track](https://exercism.org/tracks/php) | Exercises with optional mentoring | Free, real feedback, test-driven |
| [Codewars](https://www.codewars.com/) | Kata (puzzles) | Good for array/string fluency |

**Best pick:** read the manual sections as reference, watch *one* video series end to end (Laracasts PHP for Beginners or Program With Gio), and do 20+ Exercism exercises.

### Stage 1 exercises

1. A CLI tip calculator that reads arguments from `$argv` and validates them.
2. A word-frequency counter: read a text file, output the top 10 words as a table.
3. A JSON-backed to-do list for the CLI (`add`, `list`, `done`).
4. A contact form page served with `php -S` that validates input and shows errors without losing what the user typed.
5. A temperature converter using `match` and enums.

**You're done with Stage 1 when** you can write a 100-line script without looking up basic syntax, and you know what `strict_types` changes.

---

## Stage 2: Modern PHP and object-oriented design (4-6 weeks)

**Goal:** write clean, typed, object-oriented PHP the way current frameworks expect.

### What to learn

**Core OOP** ([manual chapter](https://www.php.net/manual/en/language.oop5.php)):

- Classes, constructors, constructor property promotion
- Visibility (`public`, `protected`, `private`) and asymmetric visibility (PHP 8.4: `public private(set)`)
- Interfaces, abstract classes, traits (and when *not* to use traits)
- Static members and late static binding (`static::`)
- `final`, `readonly` properties and readonly classes
- Enums (pure and backed), enum methods and interfaces ([manual](https://www.php.net/manual/en/language.enumerations.php))
- Attributes (`#[...]`), the metadata system used by Symfony, Doctrine, PHPUnit and Laravel 13 ([manual](https://www.php.net/manual/en/language.attributes.php))
- Property hooks (PHP 8.4) for computed and validated properties
- First-class callable syntax (`strlen(...)`), the pipe operator `|>` (8.5), partial function application with `?` placeholders (8.6)
- Type system: union, intersection and DNF types, `never`, `mixed`, `static` return type ([manual](https://www.php.net/manual/en/language.types.declarations.php))
- Namespaces and autoloading

**Design:**

- Composition over inheritance
- Dependency injection (passing collaborators in, not `new`-ing them inside)
- SOLID principles, explained with your own examples
- Value objects and immutability (the "with-er" pattern; `clone` with property overrides in 8.5)
- Common patterns you will meet in frameworks: Strategy, Factory, Repository, Decorator, Observer/Event, Middleware/Pipeline

### Example: property hooks and asymmetric visibility (PHP 8.4+)

```php
final class Temperature
{
    public private(set) float $celsius;

    public float $fahrenheit {
        get => $this->celsius * 9 / 5 + 32;
    }

    public function __construct(float $celsius)
    {
        if ($celsius < -273.15) {
            throw new InvalidArgumentException('Below absolute zero');
        }
        $this->celsius = $celsius;
    }
}

$t = new Temperature(21.5);
echo $t->fahrenheit; // 70.7
// $t->celsius = 5;  // Error: cannot modify private(set) property
```

### Example: pipe operator (8.5) and partial application (8.6)

```php
// PHP 8.5: pipe operator
$slug = '  Hello Modern PHP  '
    |> trim(...)
    |> strtolower(...)
    |> (fn (string $s) => preg_replace('/\s+/', '-', $s));
// "hello-modern-php"

// PHP 8.6: partial function application with ? placeholders
$isModern = version_compare(?, '8.4', '>=');
$modern = array_filter(['7.4', '8.3', '8.5', '8.6'], $isModern);
```

### Resources for Stage 2

| Resource | Cost | Notes |
|---|---|---|
| [PHP: The Right Way](https://phptherightway.com/) | Free | Community-maintained overview of best practices; read it end to end once |
| [php.watch version guides](https://php.watch/versions) | Free | Clear per-feature write-ups for every PHP release |
| [Stitcher.io: What's new in PHP 8.5](https://stitcher.io/blog/new-in-php-85) | Free | Brent Roose's yearly "what's new" posts are some of the clearest explanations |
| [PHP Annotated (YouTube)](https://www.youtube.com/@phpannotated) | Free | JetBrains' PHP channel: release overviews and deep dives |
| [Matthias Noback's books](https://matthiasnoback.nl/book/) | Paid | *Object Design Style Guide* and *Advanced Web Application Architecture* are excellent for this stage and later |

### Stage 2 exercises

1. Model a library: `Book`, `Member`, `Loan` as classes; `LoanStatus` as a backed enum; loans as immutable value objects.
2. Build a `Money` value object (integer cents + currency) with `add`, `subtract`, `allocate` and equality. Never use floats for money.
3. Write a tiny dependency injection container that resolves constructor dependencies with Reflection. (Then appreciate what Laravel and Symfony do for you.)
4. Implement a middleware pipeline: a list of callables that each receive a request and a `$next`.
5. Rewrite an old procedural script from Stage 1 into classes with interfaces and tests.

---

## Stage 3: The PHP ecosystem: Composer, PSRs, testing, static analysis (3-4 weeks)

**Goal:** work like a professional PHP developer: packages, autoloading, tests, and automated code quality.

### Composer and Packagist

- `composer init`, `require`, `require --dev`, `update` vs `install`, why you commit `composer.lock` for apps
- Semantic versioning constraints (`^`, `~`)
- PSR-4 autoloading in `composer.json` ([PSR-4](https://www.php-fig.org/psr/psr-4/))
- Scripts (`composer test`), and optimized autoloaders for production ([guide](https://getcomposer.org/doc/articles/autoloader-optimization.md))
- Finding packages on [Packagist](https://packagist.org/); judging them by maintenance, downloads, open issues and tests
- Well-maintained general-purpose packages from [The PHP League](https://thephpleague.com/)

### PHP-FIG standards (PSRs)

[PHP-FIG](https://www.php-fig.org/psr/) publishes interoperability standards. The ones you'll meet most:

| Standard | What it is |
|---|---|
| PSR-4 | Autoloading: namespace to directory mapping |
| PER Coding Style | The current coding style standard ([PER-CS](https://www.php-fig.org/per/coding-style/)), successor to PSR-12 |
| PSR-3 | Logger interface |
| PSR-7 / PSR-17 | HTTP message interfaces and factories ([PSR-7](https://www.php-fig.org/psr/psr-7/)) |
| PSR-11 | Container interface |
| PSR-15 | HTTP middleware and handlers ([PSR-15](https://www.php-fig.org/psr/psr-15/)) |
| PSR-18 | HTTP client interface |

### Testing

| Tool | Style | Best for |
|---|---|---|
| [PHPUnit](https://phpunit.de/) | Classic xUnit classes, attributes like `#[Test]`, `#[DataProvider]` | Every PHP project; the foundation |
| [Pest](https://pestphp.com/) | Expressive function-based syntax on top of PHPUnit | Laravel projects and anyone who likes `it('does x')` style |
| [Infection](https://infection.github.io/) | Mutation testing | Checking that your tests actually catch bugs |

**Best pick:** learn PHPUnit's concepts first (assertions, data providers, test doubles), then use Pest if your team does. Pest runs on PHPUnit, so the knowledge transfers.

### Static analysis and code style

| Tool | What it does | Notes |
|---|---|---|
| [PHPStan](https://phpstan.org/) | Finds bugs without running code | Start at a low [rule level](https://phpstan.org/user-guide/rule-levels) and raise it over time; use a baseline for legacy code |
| [Psalm](https://psalm.dev/) | Static analysis with strong type inference and taint analysis | Alternative or complement to PHPStan |
| [Rector](https://getrector.com/) | Automated refactoring and upgrades | Upgrades PHP versions and frameworks for you; review its diffs |
| [PHP CS Fixer](https://cs.symfony.com/) | Fixes code style | Common in Symfony projects |
| [Laravel Pint](https://laravel.com/docs/13.x/pint) | Zero-config style fixer built on PHP CS Fixer | Default in Laravel |
| [PHP_CodeSniffer](https://github.com/PHPCSStandards/PHP_CodeSniffer) | Detects and fixes standards violations | Common in WordPress and Drupal |
| [Deptrac](https://deptrac.github.io/deptrac/) | Enforces architectural layer rules | Useful once your app has layers |

### Debugging

- [Xdebug](https://xdebug.org/) for step debugging, profiling and code coverage. Learning to set a breakpoint saves hours of `var_dump()`.
- `dump()` / `dd()` from Symfony's VarDumper (also used by Laravel).

### Stage 3 project

Publish a small, well-tested library (even if only to your own GitHub): for example a slug generator, a `Money` package, or a CSV-to-JSON converter. Requirements:

- [ ] PSR-4 autoloading, `composer.json` with proper constraints
- [ ] PHPUnit or Pest tests, 90%+ coverage of logic
- [ ] PHPStan at level 8 or higher with no errors
- [ ] Code style enforced by a fixer
- [ ] A README with installation and usage
- [ ] A `composer test` script that runs everything

---

## Stage 4: Web fundamentals, databases and security (3-5 weeks)

**Goal:** understand what your framework will hide from you, so you can debug it.

### HTTP and the request lifecycle

- Requests, responses, methods, status codes, headers, cookies
- How PHP runs per request (shared-nothing) under PHP-FPM, and how long-running servers (FrankenPHP worker mode, RoadRunner, Swoole, Laravel Octane) change that
- Sessions and cookies; why `session_regenerate_id()` after login matters
- Building a tiny router and front controller yourself once; Symfony's free tutorial [Create your own PHP Framework](https://symfony.com/doc/current/create_framework/index.html) walks through exactly this with Symfony components

### Databases

- SQL basics: `SELECT`, `JOIN`, `GROUP BY`, indexes, transactions (see the companion roadmap: [How to Master SQL](https://github.com/Ralpberry-Labs/how-to-master-sql))
- [PDO](https://www.php.net/manual/en/book.pdo.php): connections, prepared statements, transactions, error mode `ERRMODE_EXCEPTION`
- Migrations and seeders (you'll use your framework's tools for these later)
- ORMs: Eloquent (Active Record, Laravel) vs [Doctrine ORM](https://www.doctrine-project.org/projects/orm.html) (Data Mapper, Symfony)

```php
$pdo = new PDO('pgsql:host=localhost;dbname=app', 'app', getenv('DB_PASSWORD'), [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);

$stmt = $pdo->prepare('SELECT id, email FROM users WHERE email = :email');
$stmt->execute(['email' => $email]);   // never concatenate user input into SQL
$user = $stmt->fetch();
```

### Security essentials

| Threat | Defense in PHP |
|---|---|
| SQL injection | Prepared statements / ORM query builders only |
| XSS | Escape output (`htmlspecialchars($s, ENT_QUOTES, 'UTF-8')`, or Blade/Twig auto-escaping) |
| CSRF | Framework CSRF tokens on every state-changing form |
| Password storage | `password_hash()` / `password_verify()` (never md5/sha1) |
| Session fixation | Regenerate session ID on login; secure, HttpOnly, SameSite cookies |
| File uploads | Validate MIME type and size, store outside web root, generate your own filenames |
| Secrets | Environment variables, never in Git |
| Dependencies | `composer audit` in CI |

Read: [PHP manual security chapter](https://www.php.net/manual/en/security.php), the [OWASP Top 10](https://owasp.org/www-project-top-ten/), and the [OWASP PHP Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/PHP_Configuration_Cheat_Sheet.html).

### Stage 4 project

Build a framework-free mini blog: front controller, router, PDO repository classes, templates with escaping, login with `password_hash`, CSRF protection, and PHPUnit tests. It will be clunky. That's the point: in Stage 5 you'll see exactly what a framework gives you.

---

## Stage 5: Pick a framework: Laravel or Symfony (6-10 weeks)

You don't need both at first. Read the [comparison below](#laravel-vs-symfony-detailed-comparison), pick one, and build at least two real projects.

### Path A: Laravel 13

**Learn in this order:**

1. Routing, controllers, Blade views, request validation
2. Eloquent ORM: models, relationships, eager loading (and the N+1 problem), scopes, casts ([docs](https://laravel.com/docs/13.x/eloquent))
3. Migrations, factories, seeders
4. Authentication via a [starter kit](https://laravel.com/docs/13.x/starter-kits) (React, Vue, Svelte or Livewire variants); API tokens with [Sanctum](https://laravel.com/docs/13.x/sanctum)
5. Authorization: gates and policies
6. Queues, jobs and scheduling ([docs](https://laravel.com/docs/13.x/queues)); Horizon for Redis queues
7. Events, listeners, notifications, mail
8. Testing with Pest/PHPUnit: HTTP tests, database refresh, fakes (`Mail::fake()`, `Queue::fake()`)
9. Front-end choice: [Livewire](https://livewire.laravel.com/) (server-driven UI), [Inertia](https://inertiajs.com/) (React/Vue/Svelte with Laravel routing), or a separate SPA/API
10. Admin panels: [Filament](https://filamentphp.com/) (free, open source)
11. AI features: the [Laravel AI SDK](https://laravel.com/docs/13.x/ai-sdk) and [Laravel Boost](https://laravel.com/docs/13.x/boost) for AI coding assistants

**Best Laravel learning resources:**

| Resource | Cost | Notes |
|---|---|---|
| [Laravel documentation](https://laravel.com/docs/13.x) | Free | Famously readable; read it cover to cover once |
| [Laravel Learn](https://laravel.com/learn) | Free | Official mini courses, including "Getting Started with Laravel" (13 lessons) |
| [Laracasts](https://laracasts.com/series/laravel-from-scratch-2026) | Some free, most paid subscription | "Laravel From Scratch (2026 Edition)"; Laracasts is the deepest Laravel video library |
| [Laravel Daily (YouTube)](https://www.youtube.com/@LaravelDaily) and [laraveldaily.com](https://laraveldaily.com/) | Free videos, paid courses | Practical tips, code reviews, real-world patterns |
| [Laravel News](https://laravel-news.com/) | Free | Release coverage and tutorials |
| [Official Laravel YouTube](https://www.youtube.com/@LaravelPHP) | Free | Release streams and Laracon talks |
| [awesome-laravel](https://github.com/chiraggude/awesome-laravel) | Free | Community link list |

### Path B: Symfony 8.2 (or 7.4 LTS)

**Learn in this order:**

1. Installation with the Symfony CLI, project structure, the console ([setup docs](https://symfony.com/doc/current/setup.html))
2. Routing with attributes, controllers, Twig templates
3. Services and the dependency injection container, autowiring and autoconfiguration
4. Doctrine ORM: entities, repositories, migrations, relations
5. Forms and validation
6. Security: authenticators, voters, password hashing, login throttling
7. Messenger for async work and queues ([docs](https://symfony.com/doc/current/messenger.html))
8. Events and the kernel request lifecycle
9. Testing: WebTestCase, KernelTestCase, functional tests with a test database
10. APIs with [API Platform](https://api-platform.com/)
11. Front end: Symfony UX, Stimulus, Turbo, AssetMapper (no Node build step required)

**Best Symfony learning resources:**

| Resource | Cost | Notes |
|---|---|---|
| [Symfony documentation](https://symfony.com/doc/current/index.html) | Free | Thorough, versioned per release |
| [Symfony: The Fast Track](https://symfony.com/doc/current/the-fast-track/en/index.html) | Free online (CC BY-NC-SA 4.0) | Book by Symfony's creator Fabien Potencier; builds one app end to end |
| [Symfony Best Practices](https://symfony.com/doc/current/best_practices.html) | Free | Short and opinionated |
| [SymfonyCasts](https://symfonycasts.com/) | Some free, most paid subscription | The main Symfony video course library |
| [SymfonyCasts on YouTube](https://www.youtube.com/@SymfonyCasts) | Free | Samples and talks |
| [awesome-symfony](https://github.com/sitepoint-editors/awesome-symfony) | Free | Community link list (check dates; some entries are old) |

### Stage 5 projects (pick two)

1. **Job board:** companies post jobs, candidates apply with a file upload, admins moderate. Queued email notifications, policies/voters, full-text search.
2. **Multi-tenant SaaS starter:** teams, invitations, roles, billing integration (in test mode), per-team data isolation.
3. **REST/JSON API** for a mobile app: token auth, pagination, filtering, rate limiting, OpenAPI docs, versioning.
4. **Real-time dashboard:** WebSockets (Laravel Reverb or Mercure in Symfony), background jobs feeding live updates.

Each project should have: feature tests, a seeded demo database, CI running tests + static analysis, and a deployed URL.

---

## Stage 6: Production PHP (ongoing)

### Deployment options

| Option | Effort | Good for |
|---|---|---|
| Shared hosting | Very low | Small sites; often limited PHP versions and no queues |
| VPS + Nginx + PHP-FPM | Medium | Learning how servers work; cheap and flexible |
| VPS + FrankenPHP | Medium | Single binary with HTTPS, HTTP/3 and a worker mode |
| Laravel Cloud / Forge (paid) | Low | Laravel apps, managed servers or fully managed platform |
| Platform.sh / Upsun, others (paid) | Low | Symfony-friendly managed hosting |
| Containers (Docker + any orchestrator) | Medium-high | Teams with existing container infrastructure (see [How to Master Docker](https://github.com/Ralpberry-Labs/how-to-master-docker)) |

### Production checklist

- [ ] OPcache enabled and tuned ([manual](https://www.php.net/manual/en/opcache.installation.php)); `opcache.validate_timestamps=0` with cache reset on deploy
- [ ] Composer `install --no-dev --optimize-autoloader` (or `--classmap-authoritative`)
- [ ] Framework caches built (`php artisan optimize` / `bin/console cache:warmup`)
- [ ] `display_errors=Off`, errors logged; an error tracker in place
- [ ] Queues run under a process supervisor (systemd, Supervisor) and restart on deploy
- [ ] Zero-downtime deploys (atomic symlink switch, or container rollout)
- [ ] Database migrations are backwards compatible with the previous release
- [ ] Backups tested by actually restoring them
- [ ] `composer audit` and dependency updates on a schedule
- [ ] A PHP upgrade plan: you'll do one every year or two, and Rector makes it much easier

### Performance

- Measure first: Xdebug profiler locally; an APM or profiler in production
- Fix N+1 queries (eager loading), add database indexes, cache expensive computations (Redis)
- Long-running workers (Octane, FrankenPHP worker mode, RoadRunner) remove per-request bootstrapping cost, but you must avoid leaking state between requests
- Async/event-loop PHP with [ReactPHP](https://reactphp.org/) or [AMPHP](https://amphp.org/) for high-concurrency I/O; PHP 8.6's new `Io\Poll` API is designed as a foundation for these libraries

---

## Stage 7: Mastery (ongoing)

What separates senior PHP developers:

1. **Architecture:** hexagonal/ports-and-adapters, DDD tactical patterns where they pay off, modular monoliths, enforcing boundaries with Deptrac
2. **Legacy rescue:** characterization tests, strangler-fig migrations, Rector-driven upgrades from PHP 7 to 8.x
3. **Type-level rigor:** PHPStan at max level with generics in PHPDoc (`@template`), no baseline
4. **Language internals:** read [RFCs on the PHP wiki](https://wiki.php.net/rfc), follow the [php-src repository](https://github.com/php/php-src), understand zvals, copy-on-write, the garbage collector and OPcache/JIT at a high level
5. **Open source:** contribute fixes to packages you use; maintain one of your own
6. **Teaching:** write about what you learned; explaining exposes the gaps

Support the language: [The PHP Foundation](https://thephp.foundation/) funds core developers.

---

## Laravel vs Symfony: detailed comparison

| | Laravel 13 | Symfony 8.2 / 7.4 LTS |
|---|---|---|
| Philosophy | Convention, developer happiness, batteries included | Explicit configuration, reusable decoupled components |
| Release cycle | One major per year; ~18 months bug fixes, 2 years security | Minor every 6 months; LTS every 2 years with 3 years bug fixes + 1 year security |
| Minimum PHP | 8.3 | 8.4 (8.x), 8.2 (7.4 LTS) |
| ORM | Eloquent (Active Record) | Doctrine (Data Mapper) |
| Templates | Blade | Twig |
| Async jobs | Queues + Horizon | Messenger |
| Real-time | Reverb (WebSockets) | Mercure |
| Admin | Filament (community), Nova (paid) | EasyAdmin, Sonata |
| APIs | API resources, Sanctum, JSON:API support | API Platform |
| Learning curve | Gentler start | Steeper start, very predictable later |
| Ecosystem | Huge first-party ecosystem (paid hosting products plus free packages) | Components used across PHP (Laravel itself uses many Symfony components) |
| Typical users | Startups, agencies, SaaS, solo developers | Enterprises, long-lived apps, public sector, API platforms |

**Best pick:**

- **Choose Laravel** if you want to ship products fast, are freelancing or joining a startup, or are learning alone. The docs, starter kits and community make the first months smoother.
- **Choose Symfony** if you're targeting enterprise/European agency jobs, long-lived systems, or want to understand architecture deeply. Symfony's explicitness teaches transferable design skills.
- **Check job listings in your city** before deciding; demand varies a lot by region.

Either way, Symfony components (HttpFoundation, Console, VarDumper, Mailer and more) are inside Laravel, so knowledge transfers.

---

## What changed in each PHP 8 release

Useful if you're returning from PHP 7 or reading older tutorials.

| Version | Headline features |
|---|---|
| 8.0 (2020) | JIT, named arguments, attributes, union types, `match`, nullsafe `?->`, constructor property promotion |
| 8.1 (2021) | Enums, readonly properties, fibers, first-class callable syntax, `never`, intersection types, `new` in initializers |
| 8.2 (2022) | Readonly classes, DNF types, standalone `null`/`false`/`true` types, deprecation of dynamic properties |
| 8.3 (2023) | Typed class constants, `#[\Override]`, `json_validate()`, dynamic class constant fetch |
| 8.4 (2024) | Property hooks, asymmetric visibility, `new` without parentheses in chains, `array_find()` and friends, lazy objects, HTML5-compliant DOM API |
| 8.5 (2025) | Pipe operator `|>`, URI extension, `clone()` with property overrides, `#[\NoDiscard]`, closures in constant expressions, `array_first()`/`array_last()`, persistent cURL share handles |
| 8.6 (2026) | Partial function application (`?` placeholders), `\Time\Duration`, `Io\Poll` polling API, `clamp()`, `SortDirection` enum, readonly property defaults |

Sources: official release pages for [8.5](https://www.php.net/releases/8.5/en.php) and [8.6](https://www.php.net/releases/8.6/en.php), plus migration guides ([8.4](https://www.php.net/manual/en/migration84.php), [8.5](https://www.php.net/manual/en/migration85.php), [8.6](https://www.php.net/manual/en/migration86.php)). For a friendly per-feature walkthrough, see [php.watch/versions/8.6](https://php.watch/versions/8.6).

**Upgrading old code?** Run Rector with the PHP-version set for your target, then PHPStan, then your tests, one minor version at a time.

---

## Best free resources (curated)

### Documentation and references

- [PHP Manual](https://www.php.net/manual/en/)
- [PHP: The Right Way](https://phptherightway.com/)
- [Composer docs](https://getcomposer.org/doc/)
- [PHP-FIG PSRs](https://www.php-fig.org/psr/)
- [php.watch](https://php.watch/versions): per-version feature guides
- [PHP RFCs](https://wiki.php.net/rfc): what's coming next and why
- [roadmap.sh PHP](https://roadmap.sh/php) and [roadmap.sh Laravel](https://roadmap.sh/laravel): visual checklists to compare against this guide

### Courses and video

- [Laravel Learn](https://laravel.com/learn) (official, free)
- [Laracasts: PHP for Beginners](https://laracasts.com/series/php-for-beginners-2023-edition)
- [Program With Gio](https://www.youtube.com/@ProgramWithGio)
- [Laravel Daily](https://www.youtube.com/@LaravelDaily)
- [PHP Annotated by JetBrains](https://www.youtube.com/@phpannotated)

### Free books

- [Symfony: The Fast Track](https://symfony.com/doc/current/the-fast-track/en/index.html) (free online, CC BY-NC-SA 4.0)
- [PHP: The Right Way](https://phptherightway.com/) (free, community)

### Practice

- [Exercism PHP track](https://exercism.org/tracks/php)
- [Codewars](https://www.codewars.com/)
- [3v4l.org](https://3v4l.org/) for experiments across versions

### Community and news

- [Laravel News](https://laravel-news.com/)
- [PHP Weekly](https://phpweekly.com/) newsletter
- [php[architect]](https://phparch.com/) magazine (paid subscription, some free content)
- [awesome-php](https://github.com/ziadoz/awesome-php): a large curated list of PHP libraries

---

## Paid resources worth considering

All paid; listed because they're widely recommended, not because anyone paid for placement.

| Resource | Type | Best for |
|---|---|---|
| [Laracasts](https://laracasts.com/) subscription | Video | Laravel and modern PHP, beginner to advanced |
| [SymfonyCasts](https://symfonycasts.com/) subscription | Video | Symfony, Doctrine, API Platform |
| [Matthias Noback's books](https://matthiasnoback.nl/book/) | Books | Object design, architecture, testing |
| [PhpStorm](https://www.jetbrains.com/phpstorm/) | IDE | Daily productivity (free for students) |
| [php[architect]](https://phparch.com/) | Magazine/books | Ongoing professional reading |

---

## Tools of a professional PHP developer

| Category | Tools |
|---|---|
| Local environment | Laravel Herd, DDEV, Laravel Sail, Docker |
| Editor | PhpStorm, VS Code + Intelephense/Phpactor |
| Packages | Composer, Packagist |
| Testing | PHPUnit, Pest, Infection |
| Static analysis | PHPStan, Psalm |
| Refactoring/upgrades | Rector |
| Code style | PHP CS Fixer, Laravel Pint, PHP_CodeSniffer |
| Debugging | Xdebug, VarDumper |
| Servers | Nginx + PHP-FPM, FrankenPHP, RoadRunner, Swoole |
| Async | ReactPHP, AMPHP |
| Docs | phpDocumentor ([phpdoc.org](https://www.phpdoc.org/)) |
| CMS world | [WordPress developer resources](https://developer.wordpress.org/), [Drupal](https://www.drupal.org/) |
| Desktop/mobile | [NativePHP](https://nativephp.com/) |

---

## Project ideas by level

### Beginner

1. **Guestbook** with file or SQLite storage and output escaping
2. **URL shortener** with click counts
3. **Markdown notes app** (use a Markdown package via Composer)
4. **Weather CLI** that calls a public API with an HTTP client and caches responses

### Intermediate

5. **Blog with admin panel** (framework, auth, roles, image uploads, tags, search)
6. **Expense splitter** (groups, balances, `Money` value objects, settlement algorithm)
7. **Webhook relay** (receive, verify signatures, queue, retry with backoff)
8. **Booking system** (time slots, overlapping-reservation prevention with database constraints and transactions)

### Advanced

9. **Multi-tenant SaaS** with billing in test mode, feature flags and audit logs
10. **Event-sourced ledger** with projections and replay
11. **High-throughput API** on Octane or FrankenPHP worker mode, load-tested, with a written performance report
12. **Open-source package** with docs, CI, semantic releases and real users

---

## Common mistakes to avoid

1. **Learning from 2012-era tutorials.** If you see `mysql_query()`, no type declarations, or `extract($_POST)`, close the tab.
2. **Skipping `strict_types`.** Silent type juggling hides bugs.
3. **Floats for money.** Use integer minor units or a decimal library.
4. **Concatenating SQL.** Always bind parameters.
5. **Fat controllers.** Move logic into actions/services; controllers should coordinate, not compute.
6. **N+1 queries.** Eager-load relationships; turn on lazy-loading prevention in development (Laravel's `Model::preventLazyLoading()`).
7. **No tests "because it's just CRUD".** Feature tests for CRUD are cheap and catch regressions in validation and authorization.
8. **Ignoring static analysis.** PHPStan catches whole classes of bugs before runtime.
9. **Staying on unsupported PHP.** 8.2 loses security support on 31 December 2026.
10. **Tutorial hell.** After each course, build something without following along.

---

## FAQ

**Is PHP still worth learning in 2027?**
Yes, if you want web development work. PHP runs WordPress (a huge share of all websites), Drupal, Magento and a large number of Laravel and Symfony applications, so there's steady demand for maintenance and new builds. It's also one of the fastest ways to go from idea to deployed web app.

**How long does it take to learn PHP?**
Basics: 3-5 weeks. Job-ready with a framework: about 5-8 months at 10-15 hours/week for a new programmer, or 2-4 months if you already know another language.

**Should I learn PHP or JavaScript/Node first?**
You'll need some JavaScript for the front end anyway. If your goal is server-side web apps and freelancing (especially WordPress or Laravel), PHP first is a fine choice.

**Laravel or Symfony first?**
Laravel if you want the gentlest start and fastest shipping; Symfony if you're targeting enterprise teams or want explicit architecture. See the [comparison](#laravel-vs-symfony-detailed-comparison).

**Do I need to learn plain PHP before Laravel?**
Yes, at least Stages 1-2. Frameworks are much easier to debug when you know the language and the request lifecycle underneath.

**Which PHP version should I install?**
PHP 8.5 for production work right now; 8.6 for learning the newest features. Avoid 8.2 and older for new work.

**Is PHP slow?**
Modern PHP with OPcache is fast for typical web workloads, and long-running servers (FrankenPHP worker mode, Octane, RoadRunner) remove most bootstrapping overhead. Database queries and network calls usually dominate response time, not the language.

**Is WordPress development "real" PHP?**
Yes, and it's a large job market. Modern WordPress plugin development benefits from everything in Stages 2-3 (Composer, namespaces, tests, static analysis).

**What about PHP 9?**
No PHP 9 release has been announced on php.net as of this review. Follow the [RFC list](https://wiki.php.net/rfc) for proposals.

**Can I use AI coding assistants for PHP?**
Yes, but verify output against the docs and run your tests and PHPStan. Assistants often suggest outdated patterns from older PHP versions. Laravel Boost exists specifically to give assistants current, version-aware Laravel context.

---

## Where to go next

- **Databases in depth:** [How to Master SQL](https://github.com/Ralpberry-Labs/how-to-master-sql)
- **Version control:** [How to Master Git](https://github.com/Ralpberry-Labs/how-to-master-git)
- **Servers:** [How to Master Linux](https://github.com/Ralpberry-Labs/how-to-master-linux)
- **Containers and deployment:** [How to Master Docker](https://github.com/Ralpberry-Labs/how-to-master-docker)
- **Front end:** pick React, Vue or Svelte for Inertia, or go deep on Livewire / Symfony UX
- **Testing culture:** practice test-driven development on your next feature, start to finish

---

## Contributing

Found a broken link, an outdated version number, or a great free resource that's missing? Open an issue or pull request. Please:

- Link only to legal, official or author-hosted resources
- Mark paid resources as paid
- Explain in one line why a resource belongs here
- Keep the tone practical and the writing your own

If this helped you, a star helps others find it.

## License

Content licensed under [CC BY 4.0](LICENSE). You may share and adapt it with attribution.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
