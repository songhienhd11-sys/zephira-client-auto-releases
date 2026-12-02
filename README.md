# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.20-b342`
- **Tai truc tiep 1-Click Setup (1.92 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `8058c42cc8c4acc45056988ff26320bcf8efb1bbcf4b554f1e023166a89d17bb`
- **Ghi chu:** v4.0.20 (Build 342): F1..F4 bit ro ri van tay phan cung & cold-start (WebRTC/DoH + passive stealth tab tat Auto, ColdStart gate 7s, WebGL/2D canvas + AudioBuffer + baseLatency + readPixels salt, iframe appendChild/insertBefore); V1..V4 sua ket ban do NPC noi map & recall WALK (fallback NPC noi map + backoff 10p, chan dong shop NPC noi map, giu TOWN_SHOP_*_HOLD + retry scan 4x, giu LastScanOccupiedCells khi chua ban xong); V5 xep man hinh 2 hang Top-Left co dinh 800x600 cho 1..6 tab & bao toan cua so user keo to >900x720 (Test1..Test115 + Test95).