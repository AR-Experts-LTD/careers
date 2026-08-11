# BizAlign Fleet — Mock Inspection API

The mock server for the AR Experts mobile developer take-home task. It stands in for the BizAlign Fleet backend so you've got something real to build against.

Everything you need is in `mock-server.js`. There are no dependencies to install.

Run it from this folder:

```bash
cd mobile-app-developer
```

---

## Running it

You'll need **Node 18 or newer**.

```bash
node mock-server.js
```

That's it. It'll start on `http://localhost:4000` and print the available endpoints.

If you'd rather use npm:

```bash
npm start
```

To check it's up:

```bash
curl http://localhost:4000/health
```

---

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `GET` | `/vehicles` | Returns the list of fleet vehicles |
| `POST` | `/inspections` | Submits an inspection. **Unreliable — see below** |
| `GET` | `/inspections` | Everything the server has actually stored |
| `DELETE` | `/inspections` | Clears stored inspections and resets the counters |
| `GET` | `/health` | Server status and failure counters |

### GET /vehicles

```json
[
  { "id": "veh_001", "registration": "MA21 XKD", "make": "Ford", "model": "Transit Custom" },
  { "id": "veh_002", "registration": "MJ70 LTV", "make": "Mercedes-Benz", "model": "Sprinter" }
]
```

Six vehicles in total. This endpoint is reliable.

### POST /inspections

Body:

```json
{
  "vehicleId": "veh_001",
  "items": {
    "tyres": "pass",
    "lights": "pass",
    "fluids": "fail",
    "mirrors": "pass",
    "brakes": "pass",
    "bodywork": "pass"
  },
  "notes": "Coolant low, flagged to depot",
  "completedAt": "2026-08-11T09:14:00.000Z"
}
```

On success, returns `201`:

```json
{ "id": "8f3e...", "vehicleId": "veh_001", "syncedAt": "2026-08-11T09:20:03.114Z" }
```

The server stores whatever you send it and echoes back any extra fields you include on the record itself. It doesn't validate the body beyond requiring valid JSON.

---

## The server is unreliable on purpose

This is the interesting part, and it isn't a bug.

Roughly, per `POST /inspections`:

- **~30%** — returns `500`. Nothing is stored.
- **~10%** — hangs and never responds at all. Nothing is stored.
- **~10%** — **stores the inspection, then drops the connection before responding.** Your app sees a network error for a request that actually succeeded.
- **~50%** — returns `201` as documented.

It's meant to behave like a real API over a bad connection. How you handle it is a significant part of what we're looking at.

### Seeing what actually happened

`GET /inspections` shows you what genuinely made it to the server. Comparing that against what your app *thinks* it sent is worth doing.

`GET /health` gives you a running tally:

```json
{
  "status": "ok",
  "failureInjection": "enabled",
  "storedInspections": 14,
  "counters": { "created": 9, "error500": 6, "timeout": 3, "phantom": 5 }
}
```

The server also logs every request to the terminal, including which outcome it picked.

### Turning the failures off

While you're building, the failures get in the way. Turn them off:

```bash
FAILURE_RATE=0 node mock-server.js
```

Or `npm run start:reliable`, which does the same thing.

On Windows PowerShell the inline syntax above won't work — use:

```powershell
$env:FAILURE_RATE=0; node mock-server.js
```

**Please turn them back on before you finish**, and make sure your app still behaves the way you expect.

---

## Connecting from a device or emulator

`localhost` on a phone or emulator means the phone, not your machine. So:

- **iOS Simulator** — `http://localhost:4000` works as-is
- **Android emulator** — use `http://10.0.2.2:4000`
- **Physical device** — use your machine's LAN IP, e.g. `http://192.168.1.42:4000`, with both on the same network

Find your LAN IP with `ipconfig getifaddr en0` on macOS or `hostname -I` on Linux.

---

## Handy commands

```bash
# Clear everything between test runs
curl -X DELETE http://localhost:4000/inspections

# See what's actually stored
curl http://localhost:4000/inspections

# Run on a different port
PORT=5000 node mock-server.js
```

---

## Questions

If something here doesn't work or doesn't make sense, email me — that's not a mark against you.

**Arun** · App Development Lead, AR Experts Ltd
