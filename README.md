# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.36-b373`
- **Tai truc tiep 1-Click Setup (2.13 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `e5277fba4662090758af48b32b7875b3c6ef70443ec9c70a7b701cd09050c085`
- **Ghi chu:** v4.0.36 (Build 373, stable): (1) DEVO 31: Khoa goc loi tu mo bang Ho so nguoi choi khac (.pfl-panel/[data-wm=profile]), don X-only & ghi trace STRAY_PROFILE_DETECTED (Test143); (2) DEVO 32: Chan tu thay do rac vao do chinh, luon hien cua so tab khi khoi dong/reset, va mo huy nhan/day chuyen thuong sach >50k..2M tren cho xuong ItemDus kem grace 20s + bounce refresh (Test144); (3) DEVO 33: Khien chong vat do tu hom do ra dat (_clickGuardLock + CallContext scope ForceOrb + tu bam V cat .hud-ghost/.hud-hand + bo tha chuot tam man hinh) va chan DropOrDestroyModalRegexJs tren moi bang xac nhan (Test145).