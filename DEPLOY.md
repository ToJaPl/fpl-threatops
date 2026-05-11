# Deploying FPL ThreatOps

The app is ready to deploy as a small Docker web service.

## Recommended: Render

1. Create a GitHub repository for this folder.
2. Push the code to GitHub.
3. In Render, create a new **Blueprint** or **Web Service** from the repository.
4. Render will detect `render.yaml`.
5. Deploy the service.
6. Share the Render URL with friends.

The app needs no database and no API keys.

## Runtime

The server reads:

- `HOST`, default `127.0.0.1`
- `PORT`, default `8765`

For cloud hosting, `HOST` must be `0.0.0.0`.

## Health Check

```text
/healthz
```

## Local Docker Test

```powershell
docker build -t fpl-threatops .
docker run --rm -p 8765:8765 fpl-threatops
```

Then open:

```text
http://127.0.0.1:8765
```
