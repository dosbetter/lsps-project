# Letter Submission Portal System (LSPS)

A demo application for EAES. It has exactly two parts:

```
backend/    ASP.NET Core 8 API written in C#
frontend/   React + TypeScript + Vite web app
```

They are separate programs. The frontend runs in the browser and talks to the backend over HTTP at `http://localhost:5085/api/v1/...`.

## What each part is

| Folder | Language | What it does |
| --- | --- | --- |
| `backend/` | C# (.NET 8) | Stores letters, users, reports; checks roles; issues JWT tokens |
| `frontend/` | TypeScript / TSX (React) | Screens, forms, tables, language switch, calls the API |

## Run it

Two terminals.

**1. Backend** (from the `backend` folder):

```bash
cd backend
dotnet run --project src/LSPS.Api/LSPS.Api.csproj
```

API: `http://localhost:5085` — health check: `http://localhost:5085/health`

**2. Frontend** (from the `frontend` folder):

```bash
cd frontend
npm run dev
```

Web app: `http://127.0.0.1:5180`

> On this machine the shell needs a few Windows path variables set for `dotnet` restore. See `backend/README.md`.

## File formats you will see

- `.cs` — C# source (backend)
- `.csproj` / `.sln` — .NET project and solution files
- `.tsx` — React component written in TypeScript (frontend)
- `.ts` — TypeScript source (frontend)
- `.css` — styles
- `.json` — configuration and package information

There are no `.tgz` files in this project. A `.tgz` file is a compressed archive, like a `.zip`. Earlier in the build it held offline copies of npm packages; it is not source code and is no longer needed.
