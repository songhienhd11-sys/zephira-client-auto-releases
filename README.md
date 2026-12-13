# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.41-b383`
- **Tai truc tiep 1-Click Setup (2.22 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `5b348eb38654b8fbe440a9d3fd58aad546154257194e24b11dd673dcdbbbc759`
- **Ghi chu:** v4.0.41 (Build 383): Mua Sheltom tren Cho Dau Gia doc lap uu tien #1 & tang toc mua da don vi: (1) Co lap tuyet doi luong mua Sheltom khoi moi luong khac (Clear/Sanitize 5 profile, Watchdog, runtime_payload.js sweeps, Auto-Hunt, VeChai, GoldGather, ForceOrb, SheltomAuction, FieldTrash, Party, DeathCircuit, STALE_TELEMETRY, Hide/Show/Settings) bang lease JS sheltomMarketBuyLeaseUntil + chan C# IsTabPendingOrActive, giu 60 FPS & eco=false ke ca tab standalone bo tick Auto, va hoan UNCHECKED_HANDS_OFF an toan khi bo tick giua chung; (2) Sua triet de loi mua 2/10 roi dung (bo spam .auc-clear tung vien, bo ProxyIpActionGate, tai su dung trang thai carriedState, chong nhan nham OUT_OF_STOCK khi DOM rong thoang qua ~1.1s, leo thang 2 tang Retry #1 refresh -> Retry #2 full filter reset, tu mo lai .auc-panel + doi soat vang khi panel bi an giua chung va fail-closed chong mua du) (Test149, Test153).