# ZeroCore Browser 0.3.0

Windows desktop browser shell for Windows 10/11 x64.

## Current implementation

- Electron + React desktop UI and isolated persistent Chromium sessions.
- Local SQLite storage for profiles, proxy nodes, proxy chains and profile-to-chain bindings.
- Proxy credentials stored with Electron `safeStorage`; plaintext fallback is refused.
- Node types: SOCKS5, VLESS, VMess, Trojan and Shadowsocks.
- Basic URI import and single sing-box outbound JSON import. Advanced transports should be imported as sing-box outbound JSON.
- sing-box runtime manager: one local SOCKS inbound and one sing-box process per browser profile; chain hops are connected with `detour` and the final hop is selected as route default.
- Browser session is configured to use its local SOCKS inbound before the first page is loaded. A profile without a bound chain is refused.

## Build a Windows installer

The supported release build runs on a Windows x64 GitHub Actions runner. The workflow is `.github/workflows/windows-release.yml`. Run it with GitHub Actions `workflow_dispatch`, or push a version tag. It downloads the official sing-box Windows amd64 release, builds Electron and creates an NSIS installer in `release/`.

Local commands (developer use only):

```powershell
npm install
npm run package:win
```

## Important validation status

This is an in-progress development build, not a verified production release. The current Linux authoring environment could not complete npm dependency installation because registry access timed out. Therefore no Windows installer has yet been built or tested here. The Windows workflow must complete successfully before distributing an EXE.

The five protocol families are supported by the sing-box outbound model, but simple URI parsing does not cover every transport/security option. Import a complete outbound JSON for advanced VLESS Reality, WebSocket, gRPC, multiplexing or plugin-specific settings.

Per-profile processes and independent Chromium sessions are implemented as the isolation model. Capacity for 50 concurrent windows, DNS behavior, WebRTC behavior, crash recovery and fail-closed behavior still require real Windows testing. Do not treat these as certified until those tests pass.
