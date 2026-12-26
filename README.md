<h1 align="center">🧩 sing-box-extended-patched</h1>

<p align="center"><b>XHTTP memory-leak fix + 16 KiB HTTP/2 frames for iOS clients.</b></p>

<p align="center">
A small patch set on top of <a href="https://github.com/shtorm-7/sing-box-extended">sing-box-extended</a>.
<br>battle-tested since March 2026 on a working VPN with 100+ real users. Current build: <code>1.13.2-kerno</code>, live since 26 September 2026.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/sing--box-v1.13.2--extended-1f6feb">
  <img src="https://img.shields.io/badge/platform-linux%2Famd64-lightgrey">
  <img src="https://img.shields.io/badge/prod%20users-100%2B-success">
  <img src="https://img.shields.io/badge/in%20production-since%20Mar%202026-success">
  <img src="https://img.shields.io/badge/HTTP%2F2%20frame-16%20KiB-brightgreen">
  <br>
  <img src="https://img.shields.io/github/v/release/jaksoncompany888-stack/sing-box-extended-patched?label=release&color=blue">
  <img src="https://img.shields.io/github/downloads/jaksoncompany888-stack/sing-box-extended-patched/total?label=downloads&color=blueviolet">
  <img src="https://img.shields.io/github/stars/jaksoncompany888-stack/sing-box-extended-patched?style=flat&logo=github">
</p>

---

## Should you use this?

- **Starting fresh?** Use [upstream](https://github.com/shtorm-7/sing-box-extended). It fixed the XHTTP session leak in its own way and has moved far ahead of this base. We have not run the current upstream releases under our load.
- **Upstream + iOS clients that switch themselves off?** Look at the [16 KiB frame change](#2-16-kib-http2-frames). Upstream `v1.14.10-extended-2.7.6` still leaves Go's 1 MiB default (checked 26 December 2026).
- **Staying on the 1.13.2 base?** This build is what we run.

## 1. XHTTP memory leak

The `XHTTP` / `v2ray-http` transport in **sing-box-extended 1.13.2** (March 2026) leaked memory under real traffic:

- Dead `httpSession` entries stay in the server's `sessions` map (a `sync.Map`) when the client disappears without closing the connection.
- `ServeHTTP` blocks forever on `<-done` with no `select` on `context.Done()` — so a dead TCP peer **hangs a goroutine for good**.
- `io.ReadAll`'s grow-and-copy churns the garbage collector on every upload chunk.

On our busy relay the process had to be restarted about every 15 minutes, dropping every live connection.

Measured in March 2026, before and after:

| Metric | `extended` 1.13.2 | Patched |
| --- | --- | --- |
| Memory growth, live traffic | ~83 MB/hour | ~10 MB/hour |
| `stream CANCEL` in the log | 744 / hour | 0 |

### What's patched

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

## 2. 16 KiB HTTP/2 frames

Added in `1.13.2-kerno`, `transport/v2rayxhttp/server.go`:

```go
HTTP2: &http.HTTP2Config{
    MaxReadFrameSize: 16384, // RFC default. Go's net/http advertises 1 MiB
},
```

Go's server tells clients it accepts 1 MiB frames. Go-based clients (Xray core inside Happ, v2rayTun) then reserve up to 512 KiB for each `stream-up` upload. iOS gives a VPN extension roughly 50 MiB in total, so dozens of parallel uploads can use up a large part of it. When the limit is hit, iOS kills the tunnel and the VPN toggle flips off by itself.

You can check any server: with this change its HTTP/2 `SETTINGS` frame carries `MAX_FRAME_SIZE = 16384`.

**What we can't claim:** on the same day we also changed connection reuse on the client side, so we did not measure the effect of the frame size alone.

## 📊 In production now

Running continuously since **23 Mar 2026** on a real paid VPN service with **100+ users** and busy XHTTP relays.

Two busy nodes, 5-minute samples over about 36 hours, 25–26 December 2026:

| Node | RAM per connection (median) | Peak RAM | Peak connections |
| --- | --- | --- | --- |
| Exit | 259 KB | 750 MB | 2,806 |
| Relay | 158 KB | 746 MB | 5,420 |

Memory follows load and drops back between peaks. It is not a perfect cure:

- both nodes still get three planned restarts a day;
- on the exit node a 2 GB memory guard fired once in about eight weeks, on 4 November 2026. We have not found the cause.

## 🧪 Why not a newer base? (June 2026)

> Historical note. Upstream has since rewritten its XHTTP server, so these numbers do not describe current upstream releases.

We tried rebasing onto a newer **`1.13.12-extended-2.4.1`** core (plus REALITY) — call it `v1e` — expecting upstream to have closed the leak. It hadn't. Per-connection memory hygiene got **worse**:

| | **`v1c`** (this fork) | **`v1e`** (`1.13.12-extended-2.4.1` + REALITY) |
| --- | --- | --- |
| RAM per live connection | **~0.26 MB** | **~3.0 MB** |
| Daily RSS peak | 693 MB @ ~1840 streams (full load) | 614 MB @ ~150–185 streams (~10× lighter) |
| TCP sockets (CLOSE_WAIT / FD) | clean | clean |
| Our reaper + pre-alloc patches | ✅ | ❌ — revision `d174962a`, not `1c59e82b` |

The newer core is a **different fork** without our 5-minute session reaper, and REALITY layers per-session crypto state on top. TCP sockets still close fine — it's the XHTTP/REALITY **session memory** that isn't reclaimed in proportion to load.

> Field observation across two relays under *different* live load, not a controlled benchmark. That is why we stayed on the 1.13.2 base.

## 🧭 Field note: REALITY + XHTTP + mobile clients

In June 2026 we also tested newer `1.13.12-extended-2.4.1` builds with **REALITY + XHTTP**. The server process itself did not crash: no OOM, no panic, no systemd restart. But one mobile client stack repeatedly disconnected during app switching.

What we observed on the wire:

- TCP reached the server.
- The client sent a TLS/REALITY ClientHello.
- The connection closed before VLESS user auth.
- Logs clustered around `CANCEL`, `client disconnected`, and `EOF` on the REALITY/XHTTP inbound.

Moving the production client endpoint back to plain **TLS + XHTTP** stabilized the client while keeping the cleanup patch. So the current read is:

- the cleanup patch fixes stale XHTTP memory retention;
- the newer core may still be useful as a test base;
- **REALITY + XHTTP + some mobile clients needs separate compatibility testing** before it belongs on high-load production exits.

## 📥 Install (prebuilt binary, linux/amd64)

```bash
# 1. Download
wget https://github.com/jaksoncompany888-stack/sing-box-extended-patched/releases/download/v1.13.2-kerno/sing-box-1.13.2-kerno-linux-amd64

# 2. Verify
echo "79a87f8ab82435b4f448c4d43ed501afae7b836f40481add828eec76092a9295  sing-box-1.13.2-kerno-linux-amd64" | sha256sum -c

# 3. Back up, check your config with the new binary, then swap
chmod +x sing-box-1.13.2-kerno-linux-amd64
cp /usr/local/bin/sing-box /usr/local/bin/sing-box.bak
./sing-box-1.13.2-kerno-linux-amd64 check -C /etc/sing-box/
systemctl stop sing-box
cp sing-box-1.13.2-kerno-linux-amd64 /usr/local/bin/sing-box
systemctl start sing-box
```

The previous build, `v1.13.2-patched-v1c` (leak fix only), is still in [Releases](https://github.com/jaksoncompany888-stack/sing-box-extended-patched/releases).

## 🔧 Build from source

With **Go 1.26.1** this reproduces the release binary byte for byte (MD5 `47558366c79f49ca1c69043ea082133a`):

```bash
git clone https://github.com/jaksoncompany888-stack/sing-box-extended-patched
cd sing-box-extended-patched
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 GOAMD64=v1 GOTOOLCHAIN=local go build -buildvcs=false -trimpath \
  -tags "with_gvisor,with_quic,with_dhcp,with_wireguard,with_utls,with_acme,with_clash_api,with_tailscale,with_ccm,with_ocm,badlinkname,tfogo_checklinkname0" \
  -ldflags "-s -w -checklinkname=0 -X github.com/sagernet/sing-box/constant.Version=1.13.2-kerno" \
  -o sing-box ./cmd/sing-box
```

**Base:** `sing-box-extended v1.13.2-extended-1.6.2`

## 🧬 Lineage & credits

- Patch & build — [@jaksoncompany888-stack](https://github.com/jaksoncompany888-stack)
- Extended fork — [shtorm-7/sing-box-extended](https://github.com/shtorm-7/sing-box-extended)
- Upstream — [SagerNet/sing-box](https://github.com/SagerNet/sing-box)

## 📜 License

Inherits the upstream sing-box license — see [`LICENSE`](LICENSE).
