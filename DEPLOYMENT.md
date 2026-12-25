# Deploy CookWise

The FastAPI service and Expo client deploy separately. Use a test account and synthetic ingredients for the first run.

## Check the API locally

From the repository root in PowerShell with Python 3.12 installed, run the following.

```powershell
Set-Location backend
py -3.12 -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements-dev.txt
.venv/Scripts/python.exe -m pytest -m "not integration"
Copy-Item .env.example .env
```

Set GEMINI_API_KEY privately in backend/.env for model requests. Start the server with `.venv/Scripts/python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000`. GET /health should return `{"ok":true}`. This confirms process health only. The integration test sends data to Gemini and may incur charges.

## Host the backend

1. Connect your fork to Render using [render.yaml](render.yaml). The blueprint uses the backend directory, installs requirements.txt and runs Uvicorn on the platform port. Its Python pin differs from the local 3.12 example. Test the selected runtime in staging.
2. Set GEMINI_API_KEY through the host's secret manager. Verify GEMINI_MODEL is available to that account. Keep secrets out of Expo variables.
3. Check https://YOUR-HOST/health and /docs. Test one recipe request in staging before distributing a build. The prototype allows broad CORS access. Restrict public access and add quotas before exposing paid calls.

## Connect the app

In a separate PowerShell terminal from the root run `Set-Location mobile`, `npm ci`, then `Copy-Item .env.example .env`. Set EXPO_PUBLIC_API_URL to the API origin without a trailing slash. Use http://10.0.2.2:8000 for the Android emulator or the hosted HTTPS origin for a phone. Start Expo with `npx expo start`.

For a fork, configure your own Expo project and application identifiers. Replace **both** preview and production URLs in [mobile/eas.json](mobile/eas.json) before building. The build profiles explicitly supply their own URL. From mobile with an authenticated EAS CLI, run `eas build --platform android --profile preview` for an internal APK. Cloud builds can use paid quota.

Check recipe generation, meal planning and the grocery list on a test device. A client URL change requires a new build. Retain the previous working API deployment and compatible app build for rollback.
