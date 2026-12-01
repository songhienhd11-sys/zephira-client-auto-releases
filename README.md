# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.16-b333`
- **Tai truc tiep 1-Click Setup (1.89 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `4773e66fd515e60a022ddbc413c7584b4e650aa98a6d39b9b8c84fbbea76134a`
- **Ghi chu:** v4.0.16 (Build 333): (1) VeChai/Nav: NPC cung map Ruinen/Ice, siet FieldToTownRecallHardGate & SOLD_0, sua vuot cong ruin-2 150s, WALK dem Navisko giu village-1; (2) P0 Anti-Detect phan cung: WebGL/WebGPU/MediaDevices/UA-CH theo tung acc, ColdStartPreBootstrapGate 3s, UUID v4 pt.device/pt_did, Electron root PWeb\Preferences (giu nguyen FieldTrash); (3) P0 Anti-Lag: auto-unhook Map/Set.prototype + MutationObserver 0-reflow, sua watchdog rAF & passthrough 99Hz/144Hz, day Hidden Eco 15 FPS khi an on dinh, nang V8 heap 3072MB + cap modelCache >=12 tab va bo co cu UseSkiaRenderer.