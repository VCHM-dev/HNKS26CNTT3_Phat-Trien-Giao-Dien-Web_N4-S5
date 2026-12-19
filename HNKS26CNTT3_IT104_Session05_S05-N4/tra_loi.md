## 1. Tệp phông tải về (Network → Font, tắt cache)

- `index.html`: **5 tệp**
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2`
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2`
  - `wlpwgwvFAVdoq2_v-6QU.woff2`
  - `wlpwgwvFAVdoq2_v9KQU4Wc.woff2`
  - `wlpwgwvFAVdoq2_v9aQU4Wc.woff2`
- `dat-lich.html`: **6 tệp**
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_HWTA.woff2`
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J_7WTFCW.woff2`
  - `or3PQ6P12-iJxAIgLa78DkrbXsDgk0oVDaDPYLanFLHpPf2TbPa4J__WTFCW.woff2`
  - `wlpwgwvFAVdoq2_v-6QU.woff2`
  - `wlpwgwvFAVdoq2_v9KQU4Wc.woff2`
  - `wlpwgwvFAVdoq2_v9aQU4Wc.woff2`

## 2. Rendered Fonts (Elements → Computed)

| Phần tử | Rendered Fonts | Ghi chú |
|---|---|---|
| `h1` của hai trang | Literata | |
| Liên kết "Đặt lịch đo", ô "Kiểu áo", nhãn "Họ tên" | Lexend | |
| Ô nhập "Họ tên" (`input#ho-ten`) | Arial | Khác nhãn vì `input` (cùng `select`, `textarea`, `button`) không tự kế thừa `font-family` từ `body`, mà dùng phông mặc định của trình duyệt/hệ điều hành. |
