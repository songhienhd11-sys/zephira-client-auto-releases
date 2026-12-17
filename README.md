# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.57-b414`
- **Tai truc tiep 1-Click Setup (2.33 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `e12d82b263d10b6a8a7ff5980ef956fc1e323a2bebef190d77c67cf9dcf36a42`
- **Ghi chu:** v4.0.57 (Build 414) - DEVO-46: Fix Sheltom Market Buy mandatory second confirmation popup (.uk-ask .uk-ask-box.cost, fail-closed Gold-only/item/cap check, collapsed .auc-acc toggle, formatted '5.000' filter parity, 'da duoc ban' race marker, stray modal dismiss on Back) & speed up per-item grocery shop sell (always-on sfHotEls modal guard + gated 50+ overlay scan on clean streak, inline hidden rAF tick in atomicProbeJs, tightened hidden tipPollWaits 6/18ms with >=750ms window, natural right-click hold [26..54ms], fast postSellProbeJs omitting 9-pt elementFromPoint before 125ms + adaptive HTTPS poll-0 RTT floor [28..55ms], syncHudUix remount guard, preserving 100% Mix/Aging/Perfect/Spec/Boss/BI108 guards). Test171.