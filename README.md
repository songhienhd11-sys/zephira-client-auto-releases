# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.33-b370`
- **Tai truc tiep 1-Click Setup (2.07 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `d6c1754517b7290cb49d23afacc146e10951e378d50e044e2c5d6df0cf9af999`
- **Ghi chu:** v4.0.33 (Build 370, stable): Triet tan goc loi nhay hom do khi an V & xung dot WM z-index (-40..-1 vs bot -45), giu nguyen --hud-z, pre-clamp 0 ghi DOM trong viewport (vw+2/vh-2), bo pointerup + timer one-shot go 9999, phan biet hom do user mo vs bot mo, cooldown 25s chong FT_BYPASS (Test139); va khong bo sot Orbital Amulet OM111 khi dua do len ItemDus/FieldTrash (Test138).