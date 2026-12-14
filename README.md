# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.43-b390`
- **Tai truc tiep 1-Click Setup (2.26 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `cc2ea02ecd734c70f46968b854c35c6a84a383bad0f681d74c1fb365db00f059`
- **Ghi chu:** v4.0.43 (Build 390): Wave 1 Anti-Fingerprint Hardening & Nghiem thu doc lap 2 vong (0C/0H/0M/0L): loai bo 100% DOM data-zca-* / expando DOM profile / window._sellTipObs sang Vault WeakMap; chuyen dup-kick live HTTPS sang C# IPC tin cay _tabId; nang cap Cho Sheltom 100% CDP tin cay + SW_HIDE <select> khong mo Win32 popup + TOCTOU prePressVerify nguyen tu trong khoa + backoff duong + ProxyIpActionGate; loai bo synthetic fallback tren live HTTPS cho Navisko/WorldMap/GuideMap/F9-ItemDus; them machine_salt_v1.dat fail-safe va StripJsCommentsSafe an toan cu phap JS (Test155).