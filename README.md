# ZephiraClientAuto Releases (Doc lap voi Chrome `zephirav1`)

Kho phat hanh **chi chua bo cai 1-Click (`.exe`), goi cai lan dau (`.rar`) va manifest (`version.json`)** danh rieng cho **ZephiraClientAuto** (Auto Client `Zephira World 1.2.0`).

- Tuyet doi **khong chua ma nguon**.
- Tuyet doi **tach biet 100%** khoi nhanh phat hanh trinh duyet Chrome (`productId: "zephira-client-auto"`).

## Phien ban hien tai (`stable`): `v4.0.79-b461`
- **Tai truc tiep 1-Click Setup (2.51 MB):** [`ZephiraClientAuto_Setup_1Click.exe`](https://github.com/songhienhd11-sys/zephira-client-auto-releases/releases/latest/download/ZephiraClientAuto_Setup_1Click.exe)
- **SHA-256 (Setup):** `7fb248d4799ef802e4a9d38bfd0f3db7ea359b9bb48729c162254dfc2a99f4ea`
- **Ghi chu:** v4.0.79 (Build 461): Nang ty le giai CAPTCHA (Zoomed Contact Sheet + tach mau phang + doi chieu cheo CV/VLM + chong lap dap an sai) va sua 4 loi P0 Trong thanh / Ngoai bai (208/208 Verify + 30s Soak PASS, 3/3 Review 0C/0H/0M): (1) CAPTCHA: noi khoi mau phang bi duong ke nhieu cat, loc nen Voronoi theo main canvas, anh ghep 64x64 nhan ngoai khung, C# sort 100% cho Numbers (8/8=100%), Order (15/19=78.9%), Size (5/9 + 2 auto-swap), doi chieu cheo 6 loai (bien 10.5px), chan chon thieu 1 diem Equal/Size, chan gui lap dap an sai + Proxy 3 dinh dang 0 passthrough; (2) Town/Field P0: khong cat lo huy cho sau 1 mon khi xac nhan chuyen ItemDus va dung chat khi tui day/qua tai/kho day/dich mo ho o ca 2 che do + bao toan pendingBagItems, 1x retry 220ms truoc Gate C + gateCWhy/blocked, hoan khoa giao dich theo phien UTC thuc (tran 60s, uu tien DEFER_CAPTCHA_ACTIVE_HOLD -> R2_ITEMDUS_HARD_FULL -> DEFER_CAPTCHA_TRADE_LOCKOUT), FULL20_RELIEF_UNVERIFIED.