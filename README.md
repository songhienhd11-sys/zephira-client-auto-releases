# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.80-b462`
- **Tai truc tiep 1-Click Setup (2.51 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `7511c3c3ba036e81463e2381c2bce48e2278df9d6665a0c140ca17ebbed86824`
- **Ghi chu:** v4.0.80 (Build 462): Tich hop giao thuc Detector-First [RAW_SOLVER:ORDER|EQUAL|SIZE|NUMBERS] cho dich vu CUDA YOLO11s-seg + Siamese + DigitVerifier (50/50 = 100% tren anh that, median 97.7ms) va co che phan hoi live /v1/captcha/feedback an toan (Full Verify 216/216 + 30s Soak PASS, 0C/0H/0M prod): (1) CaptchaVisionApiClient: TryGetTrustedHttpsHost xac thuc HTTPS/host truoc moi nhanh, [RAW_SOLVER:<KIND>] + raw_detector_pts=<N>, ShouldSendLocalFeedback chi cho phep vlm.aifutvn.com/UsingBuiltInLocalVlm (chan *.trycloudflare.com tuy y, HTTP, userinfo, query, #fragment), TryPrepareFeedbackTarget chup cau hinh 1 lan chong TOCTOU, GlobalFeedbackConcurrencyGate(2) chong leak suat, chan NaN/Infinity; (2) CaptchaSolvePipeline: IsTrustedRawDetectorProposal kiem tra confidence huu han >= Max(0.92, requiredConf) & khop raw_detector_pts=<N>, bo flood-fill CPU thua; (3) CaptchaPreemptCoordinator: chi luu ban sao LastSubmitted* SAU khi Confirm thanh cong trong lock(tab.Sync), don sach moi nhanh loi/huy/ManualHold/HoldVersion stale.