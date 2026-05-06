---
name: android-weft-debug
description: Workflow for debugging and hardening React/Tauri applications for Android
  WebView environments. Use when investigating rendering crashes (e.g., ".map is not
  a function"), network failures in production APKs, or when implementing defensive
  data-fetching patterns for mobile stability.
metadata:
  author: user
  tags:
  - android
  - debug
  - tauri
  - webview
  - curated
---

# Android Debugging & Hardening

This skill provides patterns for resolving persistent WebView rendering crashes and network connectivity issues in Android-targeted applications (e.g., Tauri, Capacitor, Cordova).

## Common Crash: ".map is not a function"

In Android WebView, JavaScript runtime errors often lead to immediate blank screens or total app failure. The most common cause is attempting to iterate over non-array data (null, undefined, or an error object) returned by an API.

### Defensive Rendering Pattern

Always wrap list iterations in an array check.

```tsx
// ❌ Dangerous
{devices.map(device => ( ... ))}

// ✅ Robust
{Array.isArray(devices) && devices.map(device => ( ... ))}
```

### API Client Hardening

Harden your API services to ensure they always return a safe fallback.

```typescript
async getItems(): Promise<Item[]> {
  try {
    const response = await this.client.get('/items');
    // Ensure the data is actually an array before returning
    return Array.isArray(response.data) ? response.data : [];
  } catch (err) {
    console.error('API Error:', err);
    return []; // Return empty array to prevent UI crashes
  }
}
```

## Android Networking & Base URLs

### Relative vs Absolute URLs

In development (`npm run dev`), relative URLs like `/api` are proxied to the backend. In a production APK, `/api` resolves to the local custom protocol (e.g., `tauri://localhost/api`), which will fail (404) because the backend is not bundled.

**Fix**: Use a configurable absolute URL for the API client in production.

```typescript
const backendUrl = localStorage.getItem('backendUrl');
const client = axios.create({
  baseURL: backendUrl ? `${backendUrl}/api` : '/api'
});
```

## Debugging Environment

### Log Filtering

Use `adb logcat` to extract meaningful logs from the Android/Waydroid environment.

```bash
# Filter for Chromium/JS logs and app-specific tags
adb logcat | grep -E "Console|JavaScript|chromium|\[API\]"
```

### Waydroid Specifics

- **Host Connectivity**: `127.0.0.1` inside Waydroid refers to the container. Use the host's LAN IP to reach a backend running on the host.
- **Install/Update**: Use `adb install -r <path_to_apk>` to update without losing data.

## APK Deployment Pipeline

For Tauri Android builds that require manual signing:

1.  **Build**: `cargo tauri android build --apk`
2.  **Align**: `zipalign -v -p 4 app-unsigned.apk app-aligned.apk`
3.  **Sign**: `apksigner sign --ks my.keystore --out app-signed.apk app-aligned.apk`
4.  **Install**: `adb install -r app-signed.apk`
