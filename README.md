# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.67-b434`
- **Tai truc tiep 1-Click Setup (2.37 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `85411d545559a68440268b7e11dac30d8ad88aa099bcce0a26b26f7552e44352`
- **Ghi chu:** v4.0.67 (Build 434): DEVO-56 — Sua triet de sot do khi Gui do (FieldTrash/ItemDus) va Ban do (VeChai ShopSell): (1) FieldTrash ep Sort Phase 4 sau chu ky dai/nhieu mon chong tin fastCells stale, retry bounce luoi ban khi NOT_FOUND + latch KeyE, mini-flush Phase 4 an toan xa not rac ket Mine; (2) ItemDus reopen .dst-panel 1 lan khi stall, nang lag retry len 4 kem backoff 3-10s ngoai lock chong HARD_ERR_ABORT bo lai 93-280 mon, loc thong bao tui day cu preClickNormMsg; (3) VeChai ShopSell doi bounce hover ra ngoai .hud-grid + chan tooltip lech loai thuoc/ky nang (khong chan nham trang bi hoi phuc VN), day stale tooltip vao bounce-nudge chong khoa nham rac, bit diem mu zero-rescan FULL_SHOP & bo sung MopUp 4c multi-fail (Test181).