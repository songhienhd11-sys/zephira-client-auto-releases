# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.49-b401`
- **Tai truc tiep 1-Click Setup (2.29 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `156fda11662dbd7529ebad09bda26b353a495261eb1a340586d317c1854f9afb`
- **Ghi chu:** v4.0.49 (Build 401): DEVO-38 Sua triet de loi tap mu & dung canh NPC Tap Hoa Pillai van di tim (100% CDP isTrusted, 0/46 ham khoa cung bi dung, 0 AF-01..AF-12, /swarm 0C/0H/0M/0L): (1) Mute .gm-mark:not(.gm-npc) (.gm-guide-me/.gm-party/.gm-dest) + bao ve container .gm-guide-here qua Vault WeakMap + uu tien elementFromPoint(hovX,hovY) tren GuideMap HTTPS; (2) Ha nhip bam thu 2 G2_Torso/G2_Torso2 xuong than NPC (+18px -> bottom+32) thay vi bam dup diem +14; (3) Chan tap mu hiddenPlate toi da 1 luot/attempt roi chuyen thang GuideMap NPC; (4) Chap nhan bam truc tiep bien ten Tap Hoa dang hien trong <=320u thay vi bo qua chay ve toa do cung (Test163).