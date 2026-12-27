# Trả lời bài N2 — Hai điểm ngắt cho phần đầu trang của nhà thi đấu cầu lông

## 1. Chiều cao phần đầu trang (`.site-header`)

Đo thực tế trên trình duyệt Microsoft Edge (phông `Manrope` 400/700 đã tải, không có cuộn ngang ở mọi bề rộng):

| Bề rộng khung nhìn | Chiều cao `.site-header` | Khoảng cách `.site-nav ul` | Cỡ chữ `h1` | Bố cục `.site-header` |
|---:|---:|---:|---:|---|
| **390 px** | **168 px** (`167.98 px`) | `0.5rem` (`8 px`) | `1.75rem` (`28 px`) | 3 khối xếp dọc (`column`) |
| **768 px** | **113.6 px** (`113.59 px`) | `1rem` (`16 px`) | `1.75rem` (`28 px`) | `.site-name` và `.search-form` hàng 1, `.site-nav` xuống hàng 2 |
| **1024 px** | **72 px** | `2rem` (`32 px`) | `2.25rem` (`36 px`) | 3 khối nằm gọn trên 1 hàng |
| **1280 px** | **72 px** | `2rem` (`32 px`) | `2.25rem` (`36 px`) | 3 khối nằm gọn trên 1 hàng |

## 2. Bề rộng nhỏ nhất (từ 768 px) để ba khối nằm gọn một hàng

- Kết quả đo thực tế: **800 px** (ở `799 px` phần `.site-nav` vẫn xuống dòng, chiều cao header là `113.59 px`; từ `800 px` trở lên cả ba khối nằm gọn một hàng, chiều cao header giảm còn `72 px`).
- Tổng bề rộng cần có trên một hàng (khi đang áp dụng khối `@media (min-width: 768px)`):
  - `.site-name` (`Lông Vũ`): `92.63 px`
  - `.search-form` (nhãn, ô nhập mặc định, nút `Tìm sân`): `350.72 px`
  - `.site-nav` (4 liên kết, `gap: 1rem`): `292.06 px`
  - Hai khoảng cách giữa 3 khối (`gap: 1rem` trên `.site-header`): `16 × 2 = 32 px`
  - Đệm trái và phải của `.site-header` (`padding: 1rem`): `16 × 2 = 32 px`
  - **Tổng**: `92.63 + 350.72 + 292.06 + 32 + 32 = 799.41 px` → cần ít nhất **800 px**.

### Vì sao con số này khác 768 px?

Vì `768 px` là mốc truy vấn phương tiện viết theo kích thước thiết bị phổ biến, còn việc ba khối có thực sự xếp vừa một hàng hay không lại phụ thuộc vào **tổng bề rộng thật của nội dung** (độ dài chữ, ô nhập mặc định, `gap` và `padding`). Do `.site-header` có `flex-wrap: wrap`, trong khoảng `768 px – 799 px` phần điều hướng tự động xuống dòng an toàn thay vì bị tràn ngang hoặc ép vỡ bố cục. (Trên trình duyệt/hệ điều hành khác có thể lệch vài px do cách dựng phông và độ rộng mặc định của thẻ `input`.)
