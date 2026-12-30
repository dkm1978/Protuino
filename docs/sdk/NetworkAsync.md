# ProteusPL SDK — Network asynchronous TCP API v1

Status: common source-level API extension authorized by the project owner on
2026-12-30. Goclever TQ700 preview93: implementation and host lwIP contract
tests; physical performance acceptance pending. Other platforms: port and verify
against this contract, do not claim support before implementation/tests.
No existing method or binary release is removed. Recompile applications.

## Interface

Include only `ProteusPL.h` (which includes `Network.h`) and use the existing
`Network` object of type `PU_SDKNetwork`. The following declarations are added
to its public C++ interface, using portable types from <stdint.h>/<stddef.h>:

```cpp
enum TCPAsyncState : uint8_t {
    TCP_IDLE=0, TCP_PENDING=1, TCP_SUCCESS=2,
    TCP_EOF=3, TCP_FAILED=4, TCP_CANCELLED=5
};
struct TCPAsyncResult {
    TCPAsyncState state;
    size_t bytesTransferred;
    uintptr_t error;
};

bool connectTCPAsync(const char* ip, uint16_t port, uint32_t timeoutMs=0);
bool sendTCPAsync(const void* data, size_t n, uint32_t timeoutMs=0);
bool receiveTCPAsync(void* data, size_t capacity, uint32_t timeoutMs=0);
bool disconnectTCPAsync(uint32_t timeoutMs=0);
TCPAsyncResult pollTCPAsync();
bool cancelTCPAsync();
```

Nested types are `PU_SDKNetwork::TCPAsyncState` and
`PU_SDKNetwork::TCPAsyncResult`. These are source-level C++ declarations,
not a promise of cross-architecture binary ABI.

## Function and parameter reference

| Function | Parameters | Result and completion |
|---|---|---|
| connectTCPAsync | ip: non-null dotted-decimal IPv4 address, not 0.0.0.0; port: 1–65535; timeoutMs: ms | true = operation accepted. Copies/parses address during call; caller may release string. SUCCESS when established. Requires Network.begin succeeded, network ready, no existing TCP session. On failure session is closed. |
| sendTCPAsync | data: non-null readable byte buffer; n: 1–1,048,576 bytes; timeoutMs: ms | true = operation accepted for established async session. SUCCESS only when n bytes have completed at TCP transport level (Goclever counts TCP ACKs); does not imply remote application read/processing. Progress in bytesTransferred. Failure/timeout aborts session; do not blindly resend a partial stream. |
| receiveTCPAsync | data: non-null writable buffer; capacity: 1–1,048,576 bytes; timeoutMs: ms | SUCCESS on first positive read (1..capacity bytes, possibly short); caller must repeat to receive a fixed-size record. TCP_EOF when peer orderly closed and buffered data exhausted; bytes=0, error=0. No data yet = PENDING. Receive inactivity timeout = FAILED with timeout code, session remains usable. Other I/O errors close session. |
| disconnectTCPAsync | timeoutMs: ms | true = accepted graceful close for existing async session (including after EOF); SUCCESS when local transport accepts orderly close and releases session. Not a guarantee remote application received data or completed its own close. Failure/timeout aborts. |
| pollTCPAsync | none | Advances bounded work and returns snapshot. Initially IDLE; PENDING has error=0. Terminal result persists until next accepted start, cancel or end of active session. Polling a terminal result performs no TCP work. |
| cancelTCPAsync | none | true = abort requested for existing async session, including between operations. Abort whole TCP connection, not just one operation. Poll until terminal CANCELLED (error=aborted); implementation may complete immediately. UDP and network association remain active. false if no session or invalid context. |

All start functions return false on rejection, set lastError(), leave any
outstanding operation/result unchanged, and do not retain the rejected buffer.
True is acceptance, **not completion**. An accepted operation always exposes
PENDING until a poll advances it, unless cancelled. A backend may detect an
immediate error during start and reject without creating a pending operation.
The same result codes/validation apply on every supported backend.

## State, timeout and ownership

* Use the application core/thread, not IRQs, callbacks or the network worker.
  One async TCP client session and at most one outstanding operation per
  Network instance. Serialize connect, send, receive and close. A second start
  while PENDING fails with not-ready; it cannot replace the first request.
* Do not mix synchronous TCP calls with the async session; calls such as
  connectTCP, sendTCP, receiveTCP, disconnectTCP and the one-shot synchronous
  sendTCP overload fail with not-ready without changing the session. To switch
  styles, first finish async close or cancel. isConnected, isTCPConnected,
  getUDPPort, onReceive and update remain available.
* timeoutMs=0 snapshots Network.getTimeout() (default 3000 ms); nonzero clamps
  to 1..60000 ms. Do not modify the global timeout. It is an inactivity limit:
  send progress (positive transport enqueue/acknowledged progress) restarts
  the inactivity interval; connect, receive and close have no intermediate
  byte progress. At a poll, process available progress/completion first; if
  still pending without progress for the limit, fail. Applications needing a
  strict wall-clock deadline need their own overall timer. Poll regularly
  (typically each frame). A cooperative backend cannot report timeouts while
  the application does not poll.
* Source storage must remain readable and unchanged and destination storage
  writable until a terminal result or successful synchronized end(); do not
  read/move/free/reuse a pending buffer. No application pointer access after
  terminal result. Backend may retain only its own internal staging after
  reporting terminal, not the application buffer. Cancellation on firmware
  can require several polls; do not free firmware tokens/events until proven
  quiescent.
* bytesTransferred: always 0 for connect/close/EOF; send = confirmed progress
  (monotonic, final success exactly n); receive = positive count at success,
  zero for pending/timeout. On send failure/cancel this is the last observed
  confirmed count, not a guarantee of how many bytes reached the peer;
  additional bytes may have arrived. Cancel between operations reports zero.
* error: portable legacy Network status encoding: 0 success/idle/pending/EOF;
  high bit of uintptr_t set, with low integer code (below). poll restores
  lastError() from the returned result. Rejected starts report their error in
  lastError(), not by overwriting the outstanding operation's result. The
  operation result is authoritative even when another UDP call updates
  lastError(). A successful cancel request can already expose cancellation
  status in lastError(); check the terminal poll.
* During an async session, Network.update() may dispatch UDP callbacks but
  must not consume TCP bytes or dispatch TCP callbacks. Async receive is the
  exclusive consumer. Do not change the TCP connection or poll from a receive
  callback; reentrant poll may return current snapshot without advancing and
  sets not-ready. Callback data lifetime is unchanged. On ordinary synchronous
  sessions the existing callback behavior remains unchanged.
* Network.end() is lifecycle cleanup, not a frame-time async method: cancel
  active async session, synchronize ownership, release TCP and UDP resources.
  When it returns success, caller buffers are released; if an async session
  was active, poll exposes CANCELLED. Destruction requires the same ownership
  safety. End and failed link must not leave a stale connection.

| Code (low bits) | Name | Meaning |
|---:|---|---|
| 2 | invalid parameter | address, port, pointer, size invalid |
| 3 | unsupported | function/backend capability absent; emit WARN |
| 6 | not ready | network inactive, wrong context, busy, session absent |
| 7 | I/O error | transport failure, reset, invalid backend completion |
| 9 | out of resources | backend cannot allocate required resources |
| 18 | timeout | no progress before timeout |
| 21 | aborted | cancelled operation/session |

Do not silently implement asynchronous calls by calling synchronous TCP
methods, sleeping, spinning until network traffic or blocking until a peer
responds. Each poll performs bounded work and returns promptly even with an
unresponsive peer; firmware or local mailbox service latency is not hard
real-time. Goclever uses at most two MSS sends or one 4 KiB receive per poll
on CPU1, with bounded abort cleanup. Platforms may use a different work budget
and smaller transport chunks; preserve visible semantics. No mandatory
allocation of an entire transfer.

If a platform has no supporting backend, retain **all** public declarations;
return false + unsupported (code 3) and emit a diagnostic WARN on attempted
start/cancel. A poll on an unsupported implementation returns FAILED,
bytesTransferred=0/error=unsupported, with WARN. No fabricated success or
silent blocking fallback. Record capabilities per function.

## Example: cooperative application loop

```cpp
#include <ProteusPL.h>

using Net = PU_SDKNetwork;
static const char message[] = "Hello";
static unsigned phase = 0;

// Call only after network initialization and link readiness.
void startDemo(const char* serverIPv4, uint16_t port) {
    phase = Network.connectTCPAsync(serverIPv4, port, 3000) ? 1 : 0;
}

// Call once per frame (rendering and other tasks remain independent).
void cancelDemo() {
    phase = Network.cancelTCPAsync() ? 4 : 0;
}

void networkFrame() {
    if (!phase) return;
    auto r = Network.pollTCPAsync();
    if (r.state == Net::TCP_PENDING) return;
    if (phase == 4) { phase=0; return; }
    if (r.state != Net::TCP_SUCCESS) { cancelDemo(); return; }
    if (phase == 1) {
        if (Network.sendTCPAsync(message, sizeof(message)-1, 3000)) phase=2;
        else { cancelDemo(); }
    } else if (phase == 2) {
        if (Network.disconnectTCPAsync(3000)) phase=3;
        else { cancelDemo(); }
    } else {
        phase=0;
    }
}
```

If cancel may be pending on a backend, keep polling until its terminal
result before starting another session or releasing a pending buffer.

## Porting and acceptance

Existing synchronous TCP, UDP and Network callbacks remain supported as before;
this extension defines **asynchronous TCP**, not asynchronous connection setup
for Wi-Fi, DNS, TLS, UDP send, TCP server, IPv6 or raw Wi-Fi frames.
UEFI, ESP32, RPi, Windows, PS3 and other SDK ports must add these exact
signatures/states and either implement them or provide WARN stubs. UEFI
remains the reference platform; its maintainer owns firmware implementation
and test, SDK Reference owns documentation and portable contract tests.
Test silent peer with no app-loop delay, rejection while pending, timeout
with later successful receive, cancellation and reconnection, partial
receive, clean EOF, transfer integrity, callback isolation and stable terminal
result. Test large transfers while screen/audio/SD are active; measure actual
frame gap and CPU load separately from host/fake-clock tests.
