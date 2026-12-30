# ProteusPL SDK — Wi-Fi connection and automatic reconnect (v1)

Status: user-directed design for Goclever TQ700 preview94, 2026-12-30.
Goclever preview94 implements this contract; host models pass initial join, DHCP/ARP/ping, lwIP attach, policy/end and reconnect after peer loss. Physical validation and the full ARM build are pending. UEFI remains the reference platform and its implementation stays with its owner. Other ports should align this source-level contract; unsupported calls return unsupported and WARN.

## Public C++ API

Include `ProteusPL.h`; use the existing global `Network` object.

```cpp
bool begin(const char* ssid, const char* password); // existing overload
bool reconnect(bool enabled); // new policy setter
bool isConnected() const; // existing
bool end(); // existing
```

| Function | Parameters | Result and semantics |
|---|---|---|
| begin | ssid: non-null NUL-terminated SSID, 1–32 bytes; password: non-null NUL-terminated password, WPA2-Personal passphrase 8–63 printable ASCII characters on initial Goclever implementation | Accept and start a Wi-Fi connection request, returning true on acceptance, not proof of readiness. Copy needed input before returning, so caller strings may be released. Invalid inputs return false with invalid parameter. A backend must not block the application waiting for AP authentication or DHCP. Unsupported security modes return unsupported and WARN. The existing begin(NetworkMode) overload retains its prior contract. |
| reconnect | enabled: true enables automatic Wi-Fi reconnection, false disables future automatic attempts | true on accepted policy change, false on error/unsupported. It does not report link readiness or immediately disconnect an established link. Setting true before begin is valid; default false preserves explicit opt-in. If a valid connection request remains active and the link drops unexpectedly, enabled policy schedules recovery. False prevents further automatic attempts and cancels an in-progress automatic attempt safely; an explicit initial begin can still complete. |
| isConnected | none | True only when the requested connection is established and usable at the IP layer (DHCP or other valid IP configuration); false while associating, acquiring an address, reconnecting or disconnected. Use this method for readiness, not begin's acceptance return. |
| end | none | Explicitly stops the active Wi-Fi request and reconnection attempts, closes TCP/UDP and releases resources and retained credentials. Policy setting may remain for a later explicit begin, but no connection may start again without a new begin. True on completed cleanup; false with not-ready while asynchronous cleanup is pending (call end again), or false on error. Existing lifecycle guarantees and buffer ownership from NetworkAsync apply. |

The initial implementation targets WPA2-Personal/CCMP, not a promise of
WPA3, enterprise or every Wi-Fi mode. Do not silently downgrade encryption.
Credentials or derived keys retained during a requested session for
reconnection are RAM-only by default; do not log them, print them in diagnostics,
embed real secrets in distribution packages, or require a WIFIKEY.BIN file
when application-provided credentials are used. Wipe them on end/replacement
and wipe transient secrets as soon as possible. Persistent credentials would
require a separately documented, explicit application policy.

## Recovery and concurrency

- On unexpected loss (AP unavailable, peer/authentication failure, driver
  fault with safe cleanup), mark network not ready, terminate old TCP sessions
  and pending operations with a truthful failure, release old transport state,
  then reconnect when policy is enabled. Never restore an old TCP session
  silently or replay its data. The application opens new TCP connections.
- Reconnect uses freshly authenticated association, keys and valid IP
  acquisition (DHCP when configured); no reuse of stale station keys,
  nonce/replay counters or unverified old IP/lease. Preserve existing
  fail-closed radio security and TX controls.
- Implement pacing/backoff with a bounded delay; no busy loops, repeated
  immediate scans or CPU0 waits. Invalid credentials should not cause an
  aggressive retry loop. Exact retry timing is backend-specific and must be documented and tested. Goclever P94 uses 2, 4, 8, 16, then 30 seconds; unsafe or unverified cleanup blocks automatic attempts until explicit recovery. Goclever runs Wi-Fi/crypto/lwIP on CPU1 in bounded
  cooperative steps, preserving display, touch, SD and audio deadlines.
- Do not silently reconnect after explicit end. Consecutive begin calls
  must not leave overlapping sessions; an active request may be rejected
  with not-ready, requiring explicit end before changing credentials.
- Called from the application's normal core/thread, not IRQs, callbacks or
  network worker. Continue Network.update() in the normal application loop
  for callbacks on backends requiring cooperative polling.
- Retain the declaration even on platforms without Wi-Fi support. Such
  backends return false, set unsupported (legacy Network error code 3)
  and emit WARN upon an attempted unsupported call. Do not disrupt a
  working Ethernet backend. NetworkAsync v1 error and ownership rules
  remain unchanged.

```cpp
#include <ProteusPL.h>

bool startWiFi(const char* ssid, const char* password) {
    if (!Network.reconnect(true)) return false;
    return Network.begin(ssid, password);
}

void networkFrame() {
    Network.update();
    if (Network.isConnected()) {
        // Connected: applications may initiate UDP/TCP operations.
    }
}
```

## Acceptance tests

Goclever: initial join using only supplied credentials, DHCP/ARP/ping,
public UDP/TCP full suite and timeout/EOF, AP off/on and automatic recovery
with a new usable IP state, end while reconnecting and no unwanted rejoin,
reconnect(false) and no automatic attempt, wrong password and backoff,
no secrets in logs/packages, existing fail-closed safeguards, CPU1 progress
and 59 FPS/audio/SD under load. Verify host models and physical hardware
separately. Do not label other ports as supported before testing.
