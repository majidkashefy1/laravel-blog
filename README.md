# Laravel Blog API

A small blog REST API built with Laravel 8 and Laravel Sanctum. It is a fork of [malltina/laravel-blog](https://github.com/malltina/laravel-blog).

Users can register, log in, and manage posts. The post list, single posts, register, and login are public. Logout and the create, update, and delete post routes need a Sanctum token.

## Endpoints

Base path: `/api/v1`

| Method | Endpoint | Auth | What it does |
|---|---|---|---|
| POST | `/register` | No | Create a user (`name`, `email`, `password`, `password_confirmation`) |
| POST | `/login` | No | Log in and get a Sanctum token |
| GET | `/posts` | No | List posts, 5 per page, with the author |
| GET | `/posts/{post}` | No | Show one post |
| POST | `/logout` | Token | Delete the user's tokens |
| POST | `/posts` | Token | Create a post (`title`, `body`) |
| PUT / PATCH | `/posts/{post}` | Token | Update a post |
| DELETE | `/posts/{post}` | Token | Delete a post |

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

# List posts (public)
curl http://127.0.0.1:8000/api/v1/posts

# Create a post (needs the token)
curl -X POST http://127.0.0.1:8000/api/v1/posts \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","body":"First post"}'

# Log out (needs the token, deletes all tokens of the user)
curl -X POST http://127.0.0.1:8000/api/v1/logout \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Authentication

`routes/api.php` keeps the public routes open and puts the protected routes in a group with the `auth:sanctum` middleware:

```php
Route::middleware('auth:sanctum')->group(function () {
    Route::post('/logout', [AuthController::class, 'logout'])->name('logout');
    Route::resource('/posts', PostController::class)->only(['store', 'update', 'destroy']);
});
```

- Public: `POST /register`, `POST /login`, `GET /posts`, `GET /posts/{post}`.
- Protected by `auth:sanctum`: `POST /logout`, `POST /posts`, `PUT/PATCH /posts/{post}`, `DELETE /posts/{post}`.
- Send the token from `/login` as `Authorization: Bearer <token>`.
- Without a valid token, a protected route returns `401 Unauthorized`.
- `POST /logout` deletes all tokens of the current user, so the old token stops working.

## Tests

```bash
php artisan test
```

## License

MIT
