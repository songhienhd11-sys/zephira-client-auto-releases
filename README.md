# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.68-b440`
- **Tai truc tiep 1-Click Setup (2.37 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `caf263d3c774db37e03d653149bb624c237c5fd033a00b7137a7c41d8559cdb9`
- **Ghi chu:** v4.0.68 (Build 440): DEVO-57 - Fix duplicate Navisko Town Core (EC102) while already in town or mid-sell, while preserving excess EC102 right-click selling when shop is open. (1) BuildForbiddenCoreSellRegexJs blocks EC101-EC104 on normal sells, enforces domCd===wantCd, and aligns getComputedStyle/bg extraction across direct/hover/atomicProbe/runNextPrep; (2) EvaluatePostModeResetSellPrepGate re-gates shop/bag/overlays/hand-ghost/active-mode after ShopModeReset in both RightClickItemToSellAsync and HoverInspectEvaluateAndRightClickSellAsync; (3) RecallToTown and TryUseTownCore check town stage before closing modals/opening bag and fail-closed on blank DOM during scene transitions; (4) WalkToTownGrocery V1/V2 preserve valid town LiveMapName and retry blank DOM without fabricating preferredTownStage or triggering RecallToTown; (5) WalkToGroceryAndOpenVerifiedShopAsync adds ShouldSkipSameTownTransfer and preserves ApplyStandingOrFallbackTownCorePolicy. Verified 182/182 + 3x 30s soak + AF-01..AF-12 0 violations.