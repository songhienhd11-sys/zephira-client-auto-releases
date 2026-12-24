# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.66-b433`
- **Tai truc tiep 1-Click Setup (2.37 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `3b41e07a8407f206a6c07fa6d0ca1cbd80b7ebd7fc21e30f10bc6a08ab6e92f1`
- **Ghi chu:** v4.0.66 (Build 433): DEVO-55 — Chi thang tam Dai bay Navisko ban dem, tu hoc tam xac minh & xoa vong mo mam quanh dai (2 vong review doc lap Gemini Logic + Astra Pham vi PASS 0C/0H/0M, 3x30s soak PASS): (1) Phep chieu 3D truc tiep BuildProjectDirectWarpgateCenterJs bo arriveDist=20.5u & v._faStuck, do 5 ban kinh thoang doc cung tia huong tam, bo vong +-22u & lui cung (-50,-56), bo qua GuideMap khi <=140u kem 1 fallback GuideMap; (2) Loc marker portal xa >180u ngay trong JS, tu hoc & tu xoa VerifiedPadCenter (ALREADY_OPEN <=40u, sau khi xac nhan co icon); (3) Dong bo NextBagScanDueTick/VeChaiRetryCooldownUntilTick voi cooldown 25s va chong head-of-line blocking _veChaiHeavyQueue (Test180).