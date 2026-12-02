

## Run locally

**Backend** (needs .NET 10 SDK) - runs on http://localhost:5000, Swagger at /swagger, health check at /health
```
cd backend/TodoApi
dotnet run
```

**Frontend** (needs Node 20+) - runs on http://localhost:4200
```
cd frontend
npm install
npm start
```

## Run tests locally
```
cd backend && dotnet test TodoApi.Tests/TodoApi.Tests.csproj
cd frontend && npm test
```

## Deploy the backend to Render

Create a **Docker** web service and set its **Root Directory** to `backend` so Render builds with `backend/Dockerfile`. The container listens on Render's `PORT` environment variable.

Check the deployed service at `/health`; it returns `Healthy` when the API is running.

The API uses SQLite by default. Render's container filesystem is ephemeral, so add a persistent disk mounted at `/var/data` and set `ConnectionStrings__Default` to `Data Source=/var/data/todos.db` if the database must survive deploys and restarts.

## CI
`.github/workflows/ci.yml` builds and tests both apps in parallel on every push / PR to `main`.
