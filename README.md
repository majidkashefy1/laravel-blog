# Laravel Blog API

A small blog REST API built with Laravel 8 and Laravel Sanctum. It is a fork of [malltina/laravel-blog](https://github.com/malltina/laravel-blog).

Users can register, log in, and manage posts. Post lists and single posts are public. Creating, updating, and deleting a post uses the logged-in user.

## Endpoints

Base path: `/api/v1`

| Method | Endpoint | What it does |
|---|---|---|
| POST | `/register` | Create a user (`name`, `email`, `password`, `password_confirmation`) |
| POST | `/login` | Log in and get a Sanctum token |
| POST | `/logout` | Delete the user's tokens |
| GET | `/posts` | List posts, 5 per page, with the author |
| GET | `/posts/{post}` | Show one post |
| POST | `/posts` | Create a post (`title`, `body`) |
| PUT / PATCH | `/posts/{post}` | Update a post |
| DELETE | `/posts/{post}` | Delete a post |

## Setup

Requires PHP 7.3+ (or 8.0) and Composer.

```bash
composer install
cp .env.example .env        # create it if it is missing
php artisan key:generate
```

Set your database values in `.env`, then run:

```bash
php artisan migrate
php artisan serve
```

The API is now at `http://127.0.0.1:8000/api/v1`.

## Try it with curl

```bash
# Register
curl -X POST http://127.0.0.1:8000/api/v1/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Majid","email":"majid@example.com","password":"secret123","password_confirmation":"secret123"}'

# Log in and copy the token
curl -X POST http://127.0.0.1:8000/api/v1/login \
  -H "Content-Type: application/json" \
  -d '{"email":"majid@example.com","password":"secret123"}'

# List posts
curl http://127.0.0.1:8000/api/v1/posts

# Create a post
curl -X POST http://127.0.0.1:8000/api/v1/posts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"First post"}'
```

## Auth note

`routes/api.php` defines the create, update, and delete routes outside any auth middleware. Add `->middleware('auth:sanctum')` to the protected routes (for example, the whole `Route::resource('/posts', ...)` line and `/logout`) so a valid token is required.

## Tests

```bash
php artisan test
```

## License

MIT
