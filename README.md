# URL Shortener API

A RESTful URL Shortener API built with **C#, ASP.NET Core, and Redis**. It converts long URLs into short URLs and provides features such as custom aliases, expiration, click tracking, QR code generation, and JWT-based authentication.

## Technologies Used

- C#
- ASP.NET Core Web API (.NET 10)
- Redis
- StackExchange.Redis
- JWT Authentication
- Swagger / OpenAPI
- Git & GitHub

## Features

- User registration and login
- JWT-based authentication and authorization
- Create short URLs
- Generate unique short codes
- Create custom aliases
- Set URL expiration time
- Redirect short URLs to original URLs
- Track URL clicks
- View personal URL list
- Delete owned short URLs
- QR code generation
- Login rate limiting

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Auth/register` | Register a new user |
| POST | `/api/Auth/login` | Login and receive JWT |
| POST | `/api/UrlShortener` | Create a short URL |
| GET | `/api/UrlShortener/{shortCode}` | Redirect to original URL |
| GET | `/api/UrlShortener/{shortCode}/stats` | Get click statistics |
| GET | `/api/UrlShortener/my` | Get your URLs |
| DELETE | `/api/UrlShortener/{shortCode}` | Delete your URL |
| GET | `/api/RedisTest` | Test protected Redis endpoint |

## Getting Started

### Prerequisites

- .NET 10 SDK
- Redis Server
- Visual Studio or VS Code

### 1. Clone the Repository

```bash
git clone https://github.com/NABILA531/UrlShortener.API.git
cd UrlShortener.API
```

### 2. Start Redis

Make sure your Redis server is running on:

```text
localhost:6379
```

### 3. Configure JWT Secret

Set your JWT signing key using .NET User Secrets:

```bash
dotnet user-secrets set "Jwt:Key" "YOUR_SECURE_SECRET_KEY"
```

Never commit your JWT secret to GitHub.

### 4. Run the Application

```bash
dotnet restore
dotnet build
dotnet run --no-launch-profile
```

### 5. Open Swagger

```text
http://localhost:5000/swagger
```

Use Swagger to register, log in, authorize requests, and test the API endpoints.

## Example Request

Create a short URL:

**POST** `/api/UrlShortener`

Request body:

```json
"https://www.google.com"
```

Example response:

```json
{
  "shortCode": "abc123",
  "shortUrl": "http://localhost:5000/api/UrlShortener/abc123"
}
```

## How It Works

1. A user submits a long URL.
2. The API generates a unique short code or accepts a custom alias.
3. Redis stores the short code and original URL.
4. When someone opens the short URL, the API retrieves the original URL.
5. The API redirects the user and tracks clicks.
6. Expiration automatically removes expired URL mappings from Redis.

## Author

Developed as a personal backend development project to practice ASP.NET Core, REST APIs, Redis, authentication, and real-world backend concepts.