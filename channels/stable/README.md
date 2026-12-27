# ZephiraClientAuto - `stable` (`v4.0.68 • Build 440`)

- **Product ID:** `zephira-client-auto`
- **Channel:** `stable` (prerelease=`False`)
- **Tag Release:** `v4.0.68-b440`
- **Asset Setup 1-Click (2.37 MB):** `ZephiraClientAuto_Setup_1Click.exe` ([Tai ban v4.0.68-b440](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/download/v4.0.68-b440/ZephiraClientAuto_Setup_1Click.exe))
- **Size Setup:** 2489856 bytes
- **SHA-256 Setup:** `caf263d3c774db37e03d653149bb624c237c5fd033a00b7137a7c41d8559cdb9`

## Noi dung cap nhat
v4.0.68 (Build 440): DEVO-57 - Fix duplicate Navisko Town Core (EC102) while already in town or mid-sell, while preserving excess EC102 right-click selling when shop is open. (1) BuildForbiddenCoreSellRegexJs blocks EC101-EC104 on normal sells, enforces domCd===wantCd, and aligns getComputedStyle/bg extraction across direct/hover/atomicProbe/runNextPrep; (2) EvaluatePostModeResetSellPrepGate re-gates shop/bag/overlays/hand-ghost/active-mode after ShopModeReset in both RightClickItemToSellAsync and HoverInspectEvaluateAndRightClickSellAsync; (3) RecallToTown and TryUseTownCore check town stage before closing modals/opening bag and fail-closed on blank DOM during scene transitions; (4) WalkToTownGrocery V1/V2 preserve valid town LiveMapName and retry blank DOM without fabricating preferredTownStage or triggering RecallToTown; (5) WalkToGroceryAndOpenVerifiedShopAsync adds ShouldSkipSameTownTransfer and preserves ApplyStandingOrFallbackTownCorePolicy. Verified 182/182 + 3x 30s soak + AF-01..AF-12 0 violations.