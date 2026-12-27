# Dog Blog

A simple blog web application about dogs, with full CRUD for blogs and posts.

## Features
- Create, edit, view and delete blogs and posts
- Razor Pages UI
- Dockerfile included

## Tech stack
- ASP.NET Core Razor Pages (.NET 8)
- Entity Framework Core with SQLite
- Docker

## How to run
```bash
dotnet run
```
The SQLite connection string is in `appsettings.json` (`DefaultConnection`); the local database file is created from EF Core migrations and is not committed to this repository. Sample images and vendored front-end libraries under `wwwroot` are not committed.
