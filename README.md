<h1 align="center">🧩 sing-box-extended-patched</h1>

<p align="center"><b>Stop your XHTTP relay from leaking memory.</b></p>

<p align="center">
A drop-in patched build of <a href="https://github.com/shtorm-7/sing-box-extended">sing-box-extended</a> that kills the XHTTP / HTTP-2 memory leak —
<br>battle-tested since March 2026 on a working VPN with 100+ real users.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/sing--box-v1.13.2--extended-1f6feb">
  <img src="https://img.shields.io/badge/platform-linux%2Famd64-lightgrey">
  <img src="https://img.shields.io/badge/prod%20users-100%2B-success">
  <img src="https://img.shields.io/badge/field%20tested-3%20months-success">
  <img src="https://img.shields.io/badge/memory%20leak-↓%208×-brightgreen">
  <img src="https://img.shields.io/badge/stream%20CANCEL-744%2Fhr%20→%200-success">
  <br>
  <img src="https://img.shields.io/github/v/release/jaksoncompany888-stack/sing-box-extended-patched?label=release&color=blue">
  <img src="https://img.shields.io/github/downloads/jaksoncompany888-stack/sing-box-extended-patched/total?label=downloads&color=blueviolet">
  <img src="https://img.shields.io/github/stars/jaksoncompany888-stack/sing-box-extended-patched?style=flat&logo=github">
</p>

---

## 🔥 The problem

The `XHTTP` / `v2ray-http` transport in upstream **sing-box-extended** leaks memory under real traffic:

- Dead `httpSession` entries pile up in `globalDialerMap` (a `sync.Map`) and are **never reaped**.
- `ServeHTTP` blocks forever on `<-done` with no `select` on `context.Done()` — so a dead TCP peer **hangs a goroutine for good**.
- `io.ReadAll`'s grow-and-copy churns the garbage collector on every upload chunk.

On a busy relay the process climbs until the OOM killer (or a cron) **force-restarts it every ~15 minutes**, dropping every live connection — WhatsApp calls, video, the lot — and spraying `stream CANCEL` (744/hr measured).

## ✅ The fix

| Metric | Upstream `extended` | **Patched `v1c`** |
| --- | --- | --- |
| Memory growth (NL exit, live traffic) | **~83 MB/hour** | **~10 MB/hour**  *(↓ ~8×)* |
| Relay restart interval | every **~15 min** | **33 h+** and holding |
| `stream CANCEL` storms | **744 / hour** | **0** |
| DPI bypass, central Moscow on LTE | flaky | **stable** |

> Numbers are real production measurements taken while iterating the fix from `v1a → v1b → v1c`, not synthetic benchmarks.

## 🩹 What's patched

Four targeted changes, ~45 lines, zero behaviour change for healthy sessions:

1. **Goroutine leak on dead TCP** — `transport/v2rayhttp/server.go`
   `ServeHTTP` now `select`s on `request.Context().Done()` and closes the connection instead of hanging on `<-done` forever.
2. **Dead-session reaper** — `transport/v2rayxhttp/server.go` + `http.go`
   A background ticker sweeps the `sync.Map` every 5 min and deletes sessions whose GET stream has been idle 5 min+, tracked via a new `lastActivity` field.
3. **Pre-allocated read buffers** — `transport/v2rayxhttp/server.go` + `dialer.go`
   `io.ReadFull` into a buffer sized from `Content-Length`, replacing `io.ReadAll` grow-and-copy → far less GC pressure.
4. **Removed `IdleTimeout`** — it was severing long-poll streams and freezing video.

<details>
<summary>📦 Diff-level detail (the core reaper)</summary>

```go
// transport/v2rayxhttp/server.go — periodic cleanup of dead sessions
go func() {
    ticker := time.NewTicker(5 * time.Minute)
    defer ticker.Stop()
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            now := time.Now().Unix()
            server.sessions.Range(func(key, value any) bool {
                session := value.(*httpSession)
                if session.isFullyConnected.Done() && now-session.lastActivity > 300 {
                    server.sessions.Delete(key)
                    session.uploadQueue.Close()
                }
                return true
            })
        }
    }
}()
```
</details>

## 📊 Production track record

Running continuously since **23 Mar 2026** on a real paid VPN service with **100+ users** and busy XHTTP relays. The patch has survived normal client churn — messaging apps, video, calls, app switching, reconnects — without relying on frequent emergency restarts to reclaim leaked XHTTP sessions.

The important shape is the **sawtooth**: RSS rises under live connection load, then drops again after stale XHTTP sessions are swept. The bad shape is a high RSS plateau after the connection count has already fallen.

## 🧪 Why not a newer base? (the `v1e` experiment, Jun 2026)

We tried rebasing onto a newer **`1.13.12-extended-2.4.1`** core (plus REALITY) — call it `v1e` — expecting upstream to have closed the leak. It hadn't. Per-connection memory hygiene got **worse**:

| | **`v1c`** (this fork) | **`v1e`** (`1.13.12-extended-2.4.1` + REALITY) |
| --- | --- | --- |
| RAM per live connection | **~0.26 MB** | **~3.0 MB** |
| Daily RSS peak | 693 MB @ ~1840 streams (full load) | 614 MB @ ~150–185 streams (~10× lighter) |
| TCP sockets (CLOSE_WAIT / FD) | clean | clean |
| Our reaper + pre-alloc patches | ✅ | ❌ — revision `d174962a`, not `1c59e82b` |

The newer core is a **different fork** without our 5-minute session reaper, and REALITY layers per-session crypto state on top. TCP sockets still close fine — it's the XHTTP/REALITY **session memory** that isn't reclaimed in proportion to load.

> Field observation across two relays under *different* live load, not a controlled benchmark — but the direction is unambiguous. **`v1c` stays on the high-load exits.**

## 🧭 Field note: REALITY + XHTTP + mobile clients

In June 2026 we also tested newer `1.13.12-extended-2.4.1` builds with **REALITY + XHTTP**. The server process itself did not crash: no OOM, no panic, no systemd restart. But one mobile client stack repeatedly disconnected during app switching.

What we observed on the wire:

- TCP reached the server.
- The client sent a TLS/REALITY ClientHello.
- The connection closed before VLESS user auth.
- Logs clustered around `CANCEL`, `client disconnected`, and `EOF` on the REALITY/XHTTP inbound.

Moving the production client endpoint back to plain **TLS + XHTTP** stabilized the client while keeping the Kerno cleanup patch. So the current read is:

- the cleanup patch fixes stale XHTTP memory retention;
- the newer core may still be useful as a test base;
- **REALITY + XHTTP + some mobile clients needs separate compatibility testing** before it belongs on high-load production exits.

## 📥 Install (prebuilt binary, linux/amd64)

```bash
# 1. Download
wget https://github.com/jaksoncompany888-stack/sing-box-extended-patched/releases/download/v1.13.2-patched-v1c/sing-box-patched-v1c

# 2. Verify integrity (release asset SHA-256)
echo "86c9ae1d2e6c883249da78c832c148f93d30741e8390c985ddb0e072fdcf097f  sing-box-patched-v1c" | sha256sum -c

# 3. Swap it in
systemctl stop sing-box
cp sing-box-patched-v1c /usr/local/bin/sing-box   # or /usr/bin/sing-box
chmod +x /usr/local/bin/sing-box
systemctl start sing-box
```

Deployed-binary MD5 `7f25392e4a5f679d8e0a045bea85bb94` — identical across all production servers.

## 🔧 Build from source

```bash
git clone https://github.com/jaksoncompany888-stack/sing-box-extended-patched
cd sing-box-extended-patched
make            # see Makefile / .github/workflows/build.yml for tag flags
```

**Base:** `sing-box-extended v1.13.2-extended-1.6.2` · **Go** 1.26.1 · linux/amd64
**Build tags:** `with_gvisor with_quic with_dhcp with_wireguard with_utls with_acme with_clash_api with_tailscale with_ccm with_ocm`

## 🧬 Lineage & credits

- Patch & build — [@jaksoncompany888-stack](https://github.com/jaksoncompany888-stack)
- Extended fork — [shtorm-7/sing-box-extended](https://github.com/shtorm-7/sing-box-extended)
- Upstream — [SagerNet/sing-box](https://github.com/SagerNet/sing-box)

## 📜 License

Inherits the upstream sing-box license — see [`LICENSE`](LICENSE).

---

<p align="center"><sub>If this saved your relay from the OOM killer, drop a ⭐ — it helps others find the fix.</sub></p>
