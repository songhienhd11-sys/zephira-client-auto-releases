# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.46-b393`
- **Tai truc tiep 1-Click Setup (2.28 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `5cdd133fa77a6e83c4c536d7e864075ffddbb8763e68c7e5098f2ade607c02c5`
- **Ghi chu:** v4.0.46 (Build 393): DEVO-35 Sua triet de loi lap check vi tri khi da den NPC Tap Hoa & tap chuan than NPC (Nghiem thu /swarm 2 vong Gemini 4 Carbon High + Gemini 4 Hydrogen XHigh 0C/0H/0M/0L, giu 100% khoa chong van tay AF-01..AF-12): (1) Go bay ban kinh 48u trong NavigateToMapPointViaCdpAsync qua EvaluateLooseTownArrivalSatisfied (<=165u hoac dung yen >=1.5s trong <=180u, giu nguyen requireCloseTownPoint=true cho Warpgate/TownTrade); (2) Mo rong luoi tap than NPC ne bien ten nguoi choi [data-kind=player] (cx+-14/+-22, bottom+16..32, tra cxAlt) bao toan 100% khien Profile; (3) Uu tien hover dung pin NPC Tap Hoa theo (u,v) cua thanh tren GuideMap HTTPS & dong GuideMap bang CDP isTrusted; (4) Cat vong poll vi tri 11-26s khong tai trong WalkToTownGroceryAndOpenVerifiedShopV2CdpAsync voi retry tap 3 nhip, 900ms postTapTick hydration & shopOpeningNow (Test160).