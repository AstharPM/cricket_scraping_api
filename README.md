# Cricket Scraper + API (Zip)

Structure:

- app/: FastAPI app, routers, services, schemas, core config
- data/: stores all_matches.json and live_matches.json (created at runtime)

Usage (local):

1. Create virtualenv and install requirements: `pip install -r requirements.txt`
2. Run the app: `bash run.sh` or `uvicorn app.main:app --reload --port 8000`
3. Endpoints:
   - GET /matches/all -> fetches & saves all matches to data/all_matches.json
   - GET /live/odds -> fetches live match details and saves to data/live_matches.json

## Deployment to Render

This application is configured for deployment to Render with the following features:

- Automatic port configuration using `$PORT` environment variable
- Production-ready Gunicorn with Uvicorn workers
- Render.yaml configuration for one-click deployment

### Deployment Steps:

1. Create a new Web Service on Render
2. Connect your repository or upload the code directly
3. Render will automatically detect and use the `render.yaml` configuration
4. The service will start on the port assigned by Render automatically

### Manual Deployment (if needed):

```bash
# Build
pip install -r requirements.txt

# Start (Render will set the PORT environment variable)
gunicorn app.main:app --workers 4 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:$PORT --timeout 120
```
