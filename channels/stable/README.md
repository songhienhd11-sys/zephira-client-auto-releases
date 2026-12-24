# ZephiraClientAuto - `stable` (`v4.0.67 • Build 434`)

- **Product ID:** `zephira-client-auto`
- **Channel:** `stable` (prerelease=`False`)
- **Tag Release:** `v4.0.67-b434`
- **Asset Setup 1-Click (2.37 MB):** `ZephiraClientAuto_Setup_1Click.exe` ([Tai ban v4.0.67-b434](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/download/v4.0.67-b434/ZephiraClientAuto_Setup_1Click.exe))
- **Size Setup:** 2487296 bytes
- **SHA-256 Setup:** `85411d545559a68440268b7e11dac30d8ad88aa099bcce0a26b26f7552e44352`

## Noi dung cap nhat
v4.0.67 (Build 434): DEVO-56 — Sua triet de sot do khi Gui do (FieldTrash/ItemDus) va Ban do (VeChai ShopSell): (1) FieldTrash ep Sort Phase 4 sau chu ky dai/nhieu mon chong tin fastCells stale, retry bounce luoi ban khi NOT_FOUND + latch KeyE, mini-flush Phase 4 an toan xa not rac ket Mine; (2) ItemDus reopen .dst-panel 1 lan khi stall, nang lag retry len 4 kem backoff 3-10s ngoai lock chong HARD_ERR_ABORT bo lai 93-280 mon, loc thong bao tui day cu preClickNormMsg; (3) VeChai ShopSell doi bounce hover ra ngoai .hud-grid + chan tooltip lech loai thuoc/ky nang (khong chan nham trang bi hoi phuc VN), day stale tooltip vao bounce-nudge chong khoa nham rac, bit diem mu zero-rescan FULL_SHOP & bo sung MopUp 4c multi-fail (Test181).