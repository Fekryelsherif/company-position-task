# Company Position Task — Posts API

A Laravel REST API built as a company-position task. It provides phone-number registration, OTP account verification, Sanctum authentication, tagged posts with cover images, soft-delete recovery, cached statistics, scheduled cleanup jobs, and a Postman collection.

> **Repository structure:** the Laravel application is nested inside the repository. After cloning, change into `company-position-task/company-position-task-master` before running Composer or Artisan commands.

## Highlights

- Phone-number registration and login with Laravel Sanctum tokens
- Six-digit OTP verification and resend flow
- Twilio service prepared for SMS OTP delivery (see the current-status note below)
- Authenticated post CRUD with cover-image upload and replacement
- Many-to-many post tags with validated tag IDs
- Pinned posts ordered first through an Eloquent global scope
- Post ownership protection through `PostPolicy` for view, update, and delete
- Soft-deleted post listing and restore endpoints
- Cached statistics for total users, total posts, and users with zero posts
- Cache invalidation when users or posts are created, updated, or deleted
- Scheduled job to permanently delete posts soft-deleted for more than 30 days
- Scheduled job that fetches a random user from an external API and logs the result
- Form requests, API resources, pagination, and API rate limiting
- Included Postman collection: `Company Task Posiation.postman_collection.json`

## Modules and Workflow

| Module | Responsibility |
|---|---|
| Authentication | Register/login by phone number, Sanctum tokens, logout |
| Verification | Create, resend, and verify six-digit OTP codes |
| Posts | Create, list, show, update, soft-delete, list deleted, restore |
| Tags | Authenticated tag CRUD |
| Statistics | Cached user/post aggregates |
| Files | Upload, replace, and delete post cover images |
| Jobs | Daily soft-delete cleanup and six-hourly random-user fetch |

Typical flow:

```text
Register by phone -> receive OTP -> verify account -> log in
                  -> create tags -> create pinned/unpinned post with cover + tags
                  -> soft-delete/restore posts -> view cached stats
```

## Architecture

```text
app/
├── Http/
│   ├── Controllers/Api/V1/   Auth, verification, posts, tags, stats
│   ├── Requests/             Auth, post, and tag validation
│   └── Resources/            Post and tag API resources
├── Jobs/                     Scheduled queue jobs
├── Models/                   User, Otp, Post, Tag
├── Policies/
│   └── PostPolicy.php        Post ownership rules
├── Traits/
│   └── FileHandler.php       Cover-image upload/replacement/deletion
└── services/
    └── TwilioService.php     Twilio SMS integration point
routes/api_v1.php             Versioned API routes under /api/v1
```

Posts belong to users and belong to many tags through the `tags_posts` pivot table. Cover images are stored on the custom local `uploads` disk rooted at `public/uploads`. Statistics are cached for one hour under the `stats` key and invalidated by user/post model events.

## Tech Stack

- PHP `^8.1`
- Laravel `^10.0`
- MySQL
- Laravel Sanctum
- Twilio PHP SDK `^8.3`
- Laravel Cache, Queues, and Scheduler
- Vite 4 for the default frontend assets
- PHPUnit 10 (only the default example tests are present)

## Getting Started

### Prerequisites

- PHP 8.1 or newer with Laravel's required extensions
- Composer
- MySQL
- Twilio credentials only when enabling real SMS delivery

### Installation

```bash
git clone https://github.com/Fekryelsherif/company-position-task.git
cd company-position-task/company-position-task-master
composer install
cp .env.example .env
php artisan key:generate
```

Configure MySQL in `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=company_position_task
DB_USERNAME=root
DB_PASSWORD=
```

Create the database, migrate, and start the API:

```bash
php artisan migrate
php artisan serve
```

The API base URL is `http://127.0.0.1:8000/api/v1`. A user seeder is available through `php artisan db:seed`; review seeded credentials in the seeder before using them and do not reuse them outside local development.

To run scheduled jobs, configure a queue connection and run both the scheduler and a worker in the target environment:

```bash
php artisan schedule:work
php artisan queue:work
```

For production, run the Laravel scheduler from cron instead of keeping `schedule:work` open.

### OTP / Twilio Status

`TwilioService` reads `TWILIO_SID`, `TWILIO_AUTH_TOKEN`, and `TWILIO_PHONE_NUMBER`, but the Twilio send call inside `VerifyAccount::createOtp()` is currently commented out. In the present code, the generated OTP is returned in the API response, which is convenient for reviewing the task locally but must be removed before production. Enable the Twilio call, store only a hashed/expiring OTP, and never return the code to the client in a deployed environment.

## Authentication

Registration requires `name`, a unique `phone_number`, and a password of at least eight characters. Login uses `phone_number` and `password`. Verified users receive a Sanctum bearer token:

```http
Authorization: Bearer <token>
Accept: application/json
```

Logout deletes the authenticated user's Sanctum tokens.

## API Endpoints

All routes below are prefixed with `/api/v1`.

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/register` | Register by phone number | Public |
| POST | `/login` | Log in; unverified users are sent into OTP flow | Public |
| POST | `/verify-account` | Verify phone number with six-digit OTP | Public |
| POST | `/resend-otp` | Generate a replacement OTP | Public |
| POST | `/logout` | Delete the user's Sanctum tokens | Sanctum |
| GET | `/user` | Current authenticated user | Sanctum |
| GET | `/tags` | Paginated tags | Sanctum |
| POST | `/tags` | Create a unique tag | Sanctum |
| GET | `/tags/{id}` | Show a tag | Sanctum |
| PUT/PATCH | `/tags/{id}` | Update a tag | Sanctum |
| DELETE | `/tags/{id}` | Delete a tag | Sanctum |
| GET | `/posts` | Current user's paginated posts, pinned first | Sanctum |
| POST | `/posts` | Create a post with cover image and optional tags | Sanctum |
| GET | `/posts/{id}` | Show an owned post | Sanctum + policy |
| POST | `/posts/{id}` | Update an owned post and optionally replace cover/tags | Sanctum + policy |
| DELETE | `/posts/{id}` | Soft-delete an owned post | Sanctum + policy |
| GET | `/posts/deleted` | Current user's soft-deleted posts | Sanctum |
| POST | `/posts/restore/{id}` | Restore an owned soft-deleted post | Sanctum |
| GET | `/stats` | Cached total users/posts and users with zero posts | Sanctum |

Creating a post uses multipart form data with `title`, `body`, `cover_image`, boolean `pinned`, and optional `tags[]` containing existing tag IDs.

## Current Limitations

- Real Twilio SMS sending is prepared but disabled, and the OTP is currently returned in the response.
- OTP records do not yet enforce expiry, attempt limits, or hashed storage.
- Registration returns a token before verification, so token abilities/access should be tightened if unverified users must be blocked completely.
- `UpdatePostRequest` exists, but the update controller currently type-hints the generic request.
- Automated tests are limited to Laravel's example tests.
- The nested repository layout should eventually be flattened so the Laravel app lives at the repository root.

## Roadmap

- Enable Twilio delivery and remove OTP codes from API responses
- Add OTP expiry, hashing, resend throttling, and attempt limits
- Use `UpdatePostRequest` in the update endpoint
- Add feature tests for OTP verification, post policies, soft deletes, tags, stats caching, and scheduled jobs
- Flatten the nested project structure

## Author

**Ahmed Fekry** — Backend Developer specializing in PHP and Laravel.

- GitHub: [github.com/Fekryelsherif](https://github.com/Fekryelsherif)
- LinkedIn: [linkedin.com/in/ahmed-fekry-7b862a217](https://www.linkedin.com/in/ahmed-fekry-7b862a217)
