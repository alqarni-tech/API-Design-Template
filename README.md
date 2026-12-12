<div align="center">

<img src="docs/images/hero.svg" alt="API Design Template" width="100%"/>

</div>

![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![Auth](https://img.shields.io/badge/auth-JWT%20Bearer-0ea5e9)
![Status](https://img.shields.io/badge/status-template%20in%20progress-f59e0b)

A template for a well-structured ASP.NET Core Web API: layered projects, JWT bearer authentication, role-based authorization, API versioning, rate limiting and Swagger. It is meant as a design reference and a starting point for new APIs.

> **Status.** The code is a work in progress. Authentication endpoints and the layered structure are in place, but some items need finishing before real use. See [Known gaps](#known-gaps) and read them before relying on this template.

<img src="docs/images/sec-features.svg" alt="Features" width="100%"/>

<img src="docs/images/request-flow.svg" alt="Request pipeline: rate limiter, JWT authentication, controller, service and repository" width="100%"/>

| Feature | Implementation |
|---|---|
| Authentication | JWT bearer tokens (HMAC SHA-256) issued on register and login |
| Password storage | BCrypt hashing (`BCrypt.Net-Next`) |
| Authorization | `[Authorize]` on user endpoints; `Admin` role required for the admin route |
| Rate limiting | Global fixed-window limiter, 100 requests per minute, partitioned by user name or host |
| Versioning | API versioning registered with a default of v1.0 |
| Documentation | Swagger/OpenAPI with a Bearer security definition, served at the root in Development |
| Architecture | Core, Application, Infrastructure and API projects |
| Data | EF Core with the in-memory provider; unique indexes on username and email |

<img src="docs/images/sec-project-structure.svg" alt="Project structure" width="100%"/>

```
src/
  API.Design.Template/                 Controllers, Program.cs
  API.Design.Template.Application/     AuthService (JWT, hashing)
  API.Design.Template.Core/            User entity, IAuthService, IUserRepository
  API.Design.Template.Infrastructure/  AppDbContext, UserRepository
docs/                                  Architecture, sample data
ci/build.yml                           CI workflow definition
```

Architecture diagram: [docs/architecture.md](docs/architecture.md).

<img src="docs/images/sec-getting-started.svg" alt="Getting started" width="100%"/>

**Prerequisites:** [.NET 9 SDK](https://dotnet.microsoft.com/download)

```bash
git clone https://github.com/alqarni-tech/API-Design-Template.git
cd API-Design-Template

dotnet restore API-Design-Template.sln
dotnet run --project src/API.Design.Template/API.Design.Template.csproj
```

The development profile listens on `http://localhost:5002` and `https://localhost:7110`. In Development, Swagger UI is served at the site root.

<img src="docs/images/sec-endpoints.svg" alt="Endpoints" width="100%"/>

**Authentication**

| Method | Route | Description |
|---|---|---|
| POST | `/api/auth/register` | Create a user (role `User`) and return a token |
| POST | `/api/auth/login` | Verify credentials and return a token |

**Users** (require a valid token)

| Method | Route | Description |
|---|---|---|
| GET | `/api/user/profile` | Current user's profile |
| PUT | `/api/user/profile` | Update the current user's email |
| GET | `/api/user/admin/users` | Admin only. Currently returns a placeholder message |

Register example:

```bash
curl -X POST http://localhost:5002/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{ "username": "demo", "email": "demo@example.com", "password": "ChangeMe123!" }'
```

Both auth endpoints return `token`, `refreshToken` and a `user` summary.

<img src="docs/images/sec-authentication.svg" alt="Authentication" width="100%"/>

Send the token in the `Authorization` header:

```
Authorization: Bearer <your-jwt-token>
```

Tokens carry the user id, username, email and role claims and expire after one hour.

<img src="docs/images/sec-configuration.svg" alt="Configuration" width="100%"/>

`src/API.Design.Template/appsettings.json`:

```json
{
  "Jwt": {
    "Secret": "<set a long random secret>",
    "Issuer": "API-Design-Template",
    "Audience": "API-Design-Template-Users"
  }
}
```

**Do not use the placeholder secret that ships in this repository.** Override it with a user secret or environment variable (for example `Jwt__Secret`) before running anywhere other than your own machine.

<img src="docs/images/sec-known-gaps.svg" alt="Known gaps" width="100%"/>

Be aware of these before building on the template:

- **Packages.** The project files reference BCrypt and the JWT bearer package, but the Swagger, API versioning and EF Core packages used in `Program.cs` and the Infrastructure project are not listed in the `.csproj` files. Add them if restore or build reports missing types. I could not run the .NET build to confirm.
- **Token lifetime and rate limits are hard-coded** (1 hour, 100 per minute). The `ExpiryInHours` and `RateLimiting` values in `appsettings.json` are not read yet.
- **Refresh tokens** are generated but not stored or validated, so there is no refresh endpoint yet.
- **Admin accounts.** Registration always assigns the `User` role, and the admin listing endpoint is a placeholder.
- **Default secret fallback.** If `Jwt:Secret` is missing, the code falls back to a built-in value. Remove this fallback for production.
- **No tests** are included yet.
- The repository also contains an unrelated `Microservice-With-Messaging.sln` and `src/Microservice.Messaging.API`, left over from another project.

<img src="docs/images/sec-extending-the-template.svg" alt="Extending the template" width="100%"/>

1. Add entities and interfaces in **Core**.
2. Add services in **Application**.
3. Add repositories and mappings in **Infrastructure**; swap the in-memory provider for SQL Server or PostgreSQL.
4. Add controllers in the **API** project and decorate them with `[Authorize]` as needed.

<img src="docs/images/sec-ci.svg" alt="CI" width="100%"/>

[`ci/build.yml`](ci/build.yml) defines build, test, publish, vulnerability scan and staging/production deploy stages (the deploy steps are placeholders). GitHub only runs workflows placed in `.github/workflows/`, so copy it there to activate it. It currently sets up .NET 8; change `DOTNET_VERSION` to `9.0.x` to match the projects.

<img src="docs/images/sec-author.svg" alt="Author" width="100%"/>

Built and maintained by **Hussain Alqarni**, Solution Architect (.NET and SaaS), Jeddah, Saudi Arabia. Website: [hussain.sa](https://hussain.sa)

<img src="docs/images/sec-license.svg" alt="License" width="100%"/>

No license file has been added yet. Until one is, all rights are reserved by the author.
