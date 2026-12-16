# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.56-b413`
- **Tai truc tiep 1-Click Setup (2.32 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `e87aa66ab841b8455ecf8f937b6d3dc4c64ba9a59cdcb3df671dd9db1b2d7790`
- **Ghi chu:** v4.0.56 (Build 413) - DEVO-45: Ricarten (Namy), Pillai (Philia) & Navisko (Byant/Umph) Grocery NPC tap hardening. (1) 3D Hover-Radar: WebGL vertical-FOV scaling clamp(vh/600, 0.75..2.5), dense 8-point inner ring, candidate cap 22->38 (fixing {214,0} truncation), hover settle delay 50ms->85ms (incl. fast reopen); (2) GuideMap HTTPS: unlabeled pin cap 40->64 & hoverLimit 24->48 (covering all 44 Ricarten pins), mute bare .gm-guide-me/.gm-me with container guard & Vault WeakMap restore, 7-arg prevTipText overload filtering self-marker tooltips (Ban/You/Voce incl. NFD) & stale tips read-only (0 DOM mutation), pre-hovered pin :hover (preHoverCx/Cy) & lastCursorPinX/Y acceptance for retry rounds & 1-pin maps, cross-town guideImgStage UV fallback, Navisko Umph pass===1/2 parity; (3) Navisko Z=0: ComputeCanonicalWorldDistance2D across V1/V2/cached-reopen + V1 hover-lock 210u parity. Dual /swarm 2-round review PASS 0C/0H/0M/0L (reviewer-carbon Gemini 4 Carbon High + reviewer-opus R1 Claude Opus 5.5 High / R2 Gemini 4 Hydrogen XHigh), Test1..Test170 + Test95 PASS, 3x30s SW_HIDE soak PASS, 0/46 frozen symbols, 0 AF-01..AF-12.