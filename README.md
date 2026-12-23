# To-Do List

A full-stack task manager with user accounts. The project combines a .NET Minimal API, a MySQL database and a React client, with JWT authentication protecting the task endpoints.

## Tech stack

- **Server:** ASP.NET Core 8 Minimal API, Entity Framework Core, MySQL, JWT, Swagger, Docker
- **Client:** React 18, Material UI, Axios, React Router

## Prerequisites

- .NET 8 SDK
- Node.js 18 or later
- MySQL 8, with two tables:
  - `items`: `Id`, `Name`, `IsComplete`
  - `users`: `Id`, `Username`, `Password`

## Installation

```bash
git clone https://github.com/Tamar401/ToDoList.git
cd ToDoList
```

### Server

Set these environment variables (see `.env.example`):

| Variable | Description |
|---|---|
| `CONNECTION_STRING` | MySQL connection string |
| `JWT_SECRET_KEY` | Key for signing tokens, at least 32 characters |
| `JWT_ISSUER` | Token issuer |
| `JWT_AUDIENCE` | Token audience |

```bash
cd ToDoApi
dotnet run
```

The server does not load a `.env` file by itself, so set the variables in your terminal or in your hosting service.

### Client

Create `ToDoClient/.env.local` with the server address in `REACT_APP_API_KEY`, for example `http://localhost:5094`. Then run:

```bash
cd ToDoClient
npm install
npm start
```

## API

| Method | Endpoint | Description | Token |
|---|---|---|---|
| POST | `/api/auth/register` | Create a user | No |
| POST | `/api/auth/login` | Log in and get a token | No |
| GET | `/tasks` | List tasks | Yes |
| GET | `/tasks/{id}` | Get one task | No |
| POST | `/tasks` | Add a task | Yes |
| PUT | `/tasks/{id}` | Update a task | Yes |
| DELETE | `/tasks/{id}` | Delete a task | Yes |

Send the token in the `Authorization: Bearer <token>` header. Interactive documentation is available at `/swagger`.
