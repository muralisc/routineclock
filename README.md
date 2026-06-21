# routineclock

A minimal single-file web app that tracks your workday window.

## What it shows

- **Current time** — large, updates every second
- **Time since start** — how long you've been in the window (green)
- **Time until end** — how long until the window closes (blue)
- **Quote** — when outside the window, a rotating quote appears instead

Default window: **09:30 – 18:30**

## Usage

Open `index.html` directly in a browser, or serve it:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Then visit `http://<your-ip>:8080/`

## Custom times

Pass `start` and `end` as URL query params. Both `HHMM` and `HH:MM` formats are accepted:

```
http://localhost:8080/?start=0800&end=1700
http://localhost:8080/?start=08:00&end=17:00
```

Omitting either param falls back to the default (09:30 / 18:30).

## Stack

Plain HTML + CSS + JS. No build tools, no dependencies.
