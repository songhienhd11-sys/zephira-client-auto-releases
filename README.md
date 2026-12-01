# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.17-b334`
- **Tai truc tiep 1-Click Setup (1.91 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `d82e81ce3be7310fcdaedb5cfc9063bd2909da8d079b96c60d25ffe5712281bc`
- **Ghi chu:** v4.0.17 (Build 334): (1) Wave A P0 Safety: dap bao 1.8s NavAbort/ShopCooldown, heartbeat worker lease chong LEASE_TTL_EXPIRED split-brain, dua callback/IO/WMI/CDP ra ngoai lock chong deadlock, WAL TentativePendingMineDrop bao ve ItemDus, khoa DPAPI fail-closed & header-only proxy auth; (2) Wave B P1 Anti-Lag 20 tab: Adaptive modelCacheMB 512-768MB + tat preloadModels >=12 tab, bo Skia/Vulkan/SwiftShader GPU roi, day Hidden Eco 15 FPS ngay khi an, adaptive stealth watchdog, background Toolhelp & async RAM trim, debounce MutationObserver, async BlackBox logger, shared-timer AttentionQueue, chan loopback SSRF 403 & teardown listener khi tat Auto; (3) Wave C Hardening: don stale sub-plan khi abort handover, bat buoc SHA-256 local updater, che tok= & %USERPROFILE% trong ZIP, on-demand Map.prototype.get tu go khi vao game, gian nhip 20 tab WS_SILENT_25S reload, va WindowsShutDown + flush log.