# Connect a wearable

Guides: `https://docs.wellnizz.com/use-cases/connect-whoop` and `https://docs.wellnizz.com/use-cases/connect-oura`.

Wearables are always last unless the user explicitly asks to connect one first.

1. Read `GET /capabilities`. Start WHOOP or Oura only when that source has `status: "available"` and `first_party_oauth: true`. If `status` is `requires_setup`, say the host has not configured the app, do not ask for a client id or secret, and offer a CSV or JSON export. Otherwise `POST /connections/wearables/start` with the user's IDs and `source_provider` (`whoop` or `oura`). Do not send client credentials.
2. Open the returned `authorization_url` in the user's default browser for them, falling back to sharing the URL when the environment cannot open one. Do not ask them to copy `code` or `state` back into chat.
3. Poll `GET /connections/wearables/status` until the provider reports `active`.
4. If a manual refresh is needed, use `POST /connections/oura/sync` for Oura or `POST /connections/whoop/sync` for WHOOP, then call `POST /wearables/analyze`. Do not call the retired generic `POST /connections/wearables/sync` route. Automatic webhook sync keeps first-party tokens fresh.

WHOOP and Oura use Wellnizz first-party OAuth when the host has configured the app. Do not ask for a client ID or secret.

## iPhone & Apple Watch (Apple HealthKit Auto-Sync Webhook)

Call `setup_apple_health_webhook` (or `GET /users/{user_id}/apple-health/setup`) to retrieve the user's private, revocable signed webhook URL (`POST /webhooks/apple-health/{token}`) along with step-by-step guides for both **iPhone** and **Android**:

1. **iPhone — Health Auto Export (Recommended, Automatic Background Sync):** Install *Health Auto Export - JSON+CSV* from the iOS App Store → Automations → REST API → paste the user's personal Webhook URL (`POST`, JSON, Daily summarization) → select Steps, Resting Heart Rate, HRV, Sleep Analysis, VO2 Max, Active Energy, SpO2, Respiratory Rate, Wrist Temperature, Weight, and Workouts → enable Hourly or Daily background sync.
2. **iPhone — Apple Shortcuts (Free, Built-in):** Shortcuts → Automation → Daily (e.g., 8:00 AM) → Find Health Samples → Get Contents of URL (`POST` JSON to the personal Webhook URL using `sample_shortcut_payload`).
3. **iPhone — Manual Export:** Apple Health → Profile → Export All Health Data → upload `export.xml` via `upload_health_data`.
4. To revoke and issue a fresh webhook URL at any time, call `setup_apple_health_webhook` with `rotate_token: true` (or `POST /users/{user_id}/apple-health/rotate-token`).

## Android (Google Health Connect via Wellnizz Connect)

For Google Health Connect on Android, the user installs the separate **[Wellnizz Connect](https://play.google.com/apps/testing/com.foreverbetterhealthconnect.myapp)** app, signs in with the same email, chooses Google Health Connect, grants read permissions, and starts background sync. Health Connect aggregates **Garmin Connect** (enable in Garmin Connect → Settings → Connected Apps → Health Connect), Fitbit, Samsung Health, Pixel Watch, Oura, WHOOP, and Google Fit first. Then call `GET /sources` and `POST /wearables/analyze` after the first sync (Wellnizz also runs an automatic wearable refresh on each Health Connect batch). Installing Google's own Health Connect app alone does not upload anything to Wellnizz. Wellnizz Connect performs the authenticated sync. Power users on Android can also POST daily JSON from Tasker/MacroDroid to the same personal webhook URL from `setup_apple_health_webhook`.

An approved agent can request that upload with `POST /connections/wearables/start` and `source_provider: "health_connect"`. The response field `device_sync.status` is `waiting_for_phone`. Wellnizz cannot pull Health Connect from the phone. Tell the user to open the signed-in Wellnizz Connect app and grant Health Connect when it asks. The app uploads after that grant. If they deny the permission, stop and say the phone still needs it. Poll `GET /connections/wearables/status` until `device_sync_status` is `synced`, then call `GET /sources` and `POST /wearables/analyze`.

For any wearable without a live connector, upload a CSV or JSON export with `POST /imports/file` (category `wearables`), as described in [Connect data](flow_connect.md).

Read [Safety](shared_safety.md) before you describe the analyzed wearable result.
