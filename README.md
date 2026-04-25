# clickid.php Integration Flow

This document explains how the landing page uses `clickid.php` on initial load, how backend route data and RedTrack are involved, and how `rtclid`/`clickid` is used for the CTA redirect.

## High-Level Sequence

1. Landing page JS starts on initial load.
2. JS calls `./clickid.php` (POST) and `./gtg.php` (GET) in parallel.
3. `clickid.php` resolves domain + route, then requests route metadata from backend API.
4. Backend API may return `routeData.rtkID` (RedTrack campaign ID).
5. If an `rtkID` is available, `clickid.php` calls RedTrack mint endpoint (`?format=json`) to get a `clickid`.
6. JS stores the `clickid` in `localStorage` as `rt_clickid`.
7. JS builds CTA URL as `https://trk.<current-domain>/click?clickid=<encoded-clickid>` and updates the button `href`.

---

## 1) Initial Browser API Call (Landing Page)

On page load, JS sends:

- `POST ./clickid.php`
- `credentials: "include"` (allows session cookie usage)
- body contains:
  - `referrer: window.location.href`

The script also has retries/fallbacks if this request times out or returns invalid data.

---

## 2) What `clickid.php` Does

### A. Resolve domain + route

`clickid.php` computes:

- `domain` from `HTTP_HOST` (strips `www.`)
- `route` from `REQUEST_URI` first segment
- fallback: if route is empty or points to a PHP file, derive route from `HTTP_REFERER`

### B. Call backend route-details API

It calls:

`http://localhost:3000/api/v1/domain-route-details?domain=<domain>&route=<route>`

Expected useful field:

- `routeData.rtkID`

If API returns valid data with `routeData.rtkID`, that value is used.
If not, fallback default is used:

- `695d30597b99d8843efe802c`

If `rtkID` is explicitly `null`, RedTrack minting is skipped and JSON error is returned (`tracking disabled`).

### C. Session cache short-circuit

Before minting a new clickid, script checks PHP session cache:

- key: `rt_clickid`
- TTL: 6 hours

If cached and fresh, it immediately returns cached clickid JSON.

### D. Mint clickid from RedTrack

When minting is needed, it calls:

- Base: `https://dx8jy.ttrk.io/<rtkID>?format=json`
- Adds `referrer=<encoded full page URL>`
- Also forwards page query params extracted from the referrer
  - keeps `sub1..sub10` (important)
  - removes only known noise keys: `cost`, `ref_id`

It uses cURL with UA + IP forwarding headers (`X-Forwarded-For`, `X-Real-IP`), expects HTTP 200 JSON containing `clickid`.

### E. Persist and return

On success:

- stores in PHP session (`rt_clickid`, timestamp)
- sets cookie `rtkclickid-store` (30 days, JS-readable)
- returns JSON:
  - `ok: true`
  - `clickid`
  - `cached` flag
  - `debug` (domain/route/rtkID)

---

## 3) Frontend Fallback Logic for `clickid`

If initial `clickid.php` call fails/times out:

1. tries fallback request (`use_fallback=1`)
2. if still missing:
   - tries `clickid` from current URL query
   - else tries `localStorage.getItem("rt_clickid")`
3. last resort: calls `clickid.php` again

When a valid clickid is found, JS keeps `localStorage["rt_clickid"]` updated.

---

## 4) Redirect Button Construction (`rtclid` / `clickid`)

In this codebase, the redirect parameter is implemented as **`clickid`** in the URL query string.

CTA update logic:

1. Get current hostname (`window.location.hostname`) and strip leading `www.`
2. Build:
   - `https://trk.<domain>/click?clickid=<encodeURIComponent(clickid)>`
3. Assign built URL to `#continueClick` button `href`

So the redirect is dynamic: user clicks CTA, browser navigates to the generated tracking URL.

> Note: If your downstream system expects `rtclid` specifically, that rename would need to be applied where the URL is assembled (currently it uses `clickid`).

---

## 5) `gtg.php` Interaction (Brief)

`gtg.php` is fetched in parallel and influences final button destination:

- if `gtgResult === 1`, CTA is forced to `https://google.com`
- otherwise CTA uses tracking URL with `clickid`

So `clickid.php` provides tracking identity, while `gtg.php` can override destination behavior.

---

## Quick Reference

- Frontend storage key: `rt_clickid`
- Session cache key: `rt_clickid`
- RedTrack cookie: `rtkclickid-store`
- RedTrack base: `https://dx8jy.ttrk.io`
- Redirect URL format: `https://trk.<domain>/click?clickid=<value>`

# pgnm-casino-v2-german
