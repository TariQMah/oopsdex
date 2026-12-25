---
title: "TypeError: Network request failed"
match: "Network request failed"
framework: react-native
severity: error
tags: [network, fetch]
---

## What it means

React Native's `fetch` could not reach the server at all, so there is no HTTP response and no status code to read. The request never completed — this is a connection problem, not a 4xx/5xx answer from your API.

## Why it happens

- The device or emulator has no internet connection, or is on a network that blocks the host.
- The URL points at `localhost`: on a phone that is the phone itself, and in the Android emulator your computer is `10.0.2.2`, not `localhost`.
- The server is down, the port is wrong, or a firewall/VPN is in the way.
- Plain `http://` is blocked by App Transport Security on iOS or cleartext rules on Android.
- DNS fails, or the TLS certificate is invalid/expired for an `https://` URL.

## How to fix

1. Open the same URL in the device browser to check the server is reachable from that device.
2. Use your computer's LAN IP (for example `http://192.168.1.10:3000`) instead of `localhost` on a real device, and `10.0.2.2` in the Android emulator.
3. Prefer `https://`; if you must use HTTP in development, add a narrow ATS/cleartext exception for that host only.
4. Log the full URL and the caught error, and show the user a retry message instead of crashing:

```js
try {
  const res = await fetch(url);
  if (!res.ok) throw new Error('HTTP ' + res.status);
  return await res.json();
} catch (err) {
  console.warn('Request failed for', url, err);
}
```

## Prevention

Keep the API base URL in one config value per environment, test on a real device (not only the simulator), and handle the offline case in the UI from the start.
