# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.63-b430`
- **Tai truc tiep 1-Click Setup (2.36 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `5a96d30d41bc275f68f244777d8b95e762956f7ee788758bc45ee0b5756b8a15`
- **Ghi chu:** v4.0.63 (Build 430) - DEVO-52 (Phuong an 1): Triet tieu hoan toan check V va quet hom do thua sau khi ban do ma van giu Sort gon 2 tui o FULL_SHOP (Navisko ban ngay kiem tra isNight truoc ScanBagsSummaryAsync + dong V sau quet dem; FULL_SHOP giu SortBothBagsAsync va tai su dung pre-sort summary + so o sau Sort khong quet lai Step 5b; DispatchKeyVAsync(true) chi dong hom chan race bam V bat lai; 0/46 ham khoa cung, 0 AF-01..AF-12, 2 vong review doc lap PASS, 177/177 tests + 30s soak PASS, Test177).