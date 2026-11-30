## KHU VỰC 1: REPORT (BÁO CÁO PHÂN TÍCH)

### Bước 1: Gán tầng chữ & Tính toán Line-height (8 nội dung bắt buộc)
*Quy tắc tính Line-height: Tầng trên 16px (`H1, H2, H3`) nhân hệ số **1,2 – 1,35**; tầng từ 16px trở xuống (`Body, Caption`) nhân hệ số **1,4 – 1,6** (làm tròn số nguyên px).*

1. **Tổng thanh toán (`68.400đ`):** Gán tầng **H1 (32px)** — Line-height: **40px** *(Phép tính: `32 x 1,25 = 40px`)*
2. **Tên tài xế (`Lê Quang Minh`):** Gán tầng **H2 (24px)** — Line-height: **30px** *(Phép tính: `24 x 1,25 = 30px`)*
3. **Biển số xe (`30K-108.01`):** Gán tầng **H3 (20px - Monospace)** — Line-height: **26px** *(Phép tính: `20 x 1,3 = 26px`)*
4. **Dòng cước (`Cước 12 km` — `57.000đ`):** Gán tầng **Body (16px)** — Line-height: **24px** *(Phép tính: `16 x 1,5 = 24px`)*
5. **Dòng phụ phí (`Phụ phí giờ cao điểm x1.2` — `+11.400đ`):** Gán tầng **Body (16px)** — Line-height: **24px** *(Phép tính: `16 x 1,5 = 24px`)*
6. **Lộ trình (`85 Hàng Nón đến Sân bay Nội Bài`):** Gán tầng **Body (16px)** — Line-height: **24px** *(Phép tính: `16 x 1,5 = 24px`, tối đa 2 dòng, dài hơn cắt bằng `...`)*
7. **Mã chuyến (`GR-20108K`):** Gán tầng **Caption (12px - Monospace)** — Line-height: **18px** *(Phép tính: `12 x 1,5 = 18px`)*
8. **Ghi chú (`Hóa đơn điện tử đã gửi về email của bạn`):** Gán tầng **Caption (12px)** — Line-height: **18px** *(Phép tính: `12 x 1,5 = 18px`, tối đa 2 dòng, dài hơn cắt bằng `...`)*

---

### Bước 3: Kiểm tra mã định danh (Font Monospace)
- **Họ font Monospace lựa chọn:** `JetBrains Mono` (hoặc `Roboto Mono`) — hiển thị rõ nét số `0` có gạch chéo/chấm tâm và số `1` có chân đế, tách biệt hoàn toàn với chữ `O` và chữ `I`.
- **Phân tích mã chuyến `GR-20108K`:** Có tổng cộng **3 ký tự** thuộc nhóm dễ gây nhầm lẫn (`0, O, 1, I`), bao gồm: **1 chữ số `1`** (ở vị trí thứ 4) và **2 chữ số `0`** (ở vị trí thứ 5 và thứ 7); không có chữ cái `O` hay `I`.

---

### Bước 4: Áp dụng cho ứng dụng hay dùng

#### Mình đã áp dụng ở đâu:
- Mình áp dụng cho màn hình **Chi tiết đơn hàng / Hóa đơn thanh toán đồ ăn trên ứng dụng ShopeeFood** — nơi mình thường đối chiếu tổng tiền thanh toán, mã đơn hàng và địa chỉ giao nhận sau mỗi lần đặt món.
- Mình chọn cặp font không chân **Plus Jakarta Sans** (tiêu đề) kết hợp **Inter** (nội dung & số tiền) cùng **JetBrains Mono** (mã đơn hàng) để tách biệt rõ tổng tiền cần thanh toán với các khoản phí thành phần và giúp đọc mã đơn chính xác.

#### Bảng gán tầng & Line-height thực tế (4 nội dung thật):

| Nội dung thật (Đơn hàng đồ ăn) | Tầng chữ & Cỡ chữ | Họ font & Độ đậm | Phép tính Line-height | Kết quả Line-height |
| :--- | :---: | :--- | :---: | :---: |
| **1. Tổng thanh toán (`145.000đ`)** | **H1 (32px)** | `Plus Jakarta Sans` — Bold (700) | `32 x 1,25 = 40` | **40px** |
| **2. Tên quán (`Cơm Tấm Phúc Lộc Thọ`)** | **H2 (24px)** | `Plus Jakarta Sans` — SemiBold (600) | `24 x 1,25 = 30` | **30px** |
| **3. Dòng món ăn & Phí (`2x Cơm sườn bì chả` — `130.000đ`)** | **Body (16px)** | `Inter` — Regular (400) | `16 x 1,5 = 24` | **24px** |
| **4. Mã đơn hàng (`SPF-9010284`) & Ghi chú giao hàng** | **Caption (12px)** | `JetBrains Mono` / `Inter` — Medium (500) | `12 x 1,5 = 18` | **18px** |

---

## KHU VỰC 2: DESIGN (THÔNG SỐ DỰNG KHUNG & GHI CHÚ CHẤM ĐIỂM)

### 1. Màn hình Hóa đơn chuyến đi (Bước 2 & Bước 3)
*Dựng khung hình chữ nhật kích thước **`375 x 812 px`** (Lưới 4 cột, lề trái/phải `16px`, rãnh `16px`).*

#### Hệ thống họ font (Font Pairing)
- **Font 1 (Tiêu đề H1, H2):** `Plus Jakarta Sans` (hỗ trợ đầy đủ dấu tiếng Việt, nét hiện đại, nổi bật con số tổng tiền).
- **Font 2 (Nội dung Body, Caption):** `Inter` (hiển thị sắc nét ở cỡ nhỏ `12px`, dấu tiếng Việt thoáng, số thẳng hàng tabular).
- **Font 3 (Mã định danh - Biển số & Mã chuyến):** `JetBrains Mono` (font Monospace chuyên dụng phân biệt `0/O` và `1/I`).

#### Bố cục từ trên xuống dưới bên trong khung `375 x 812 px` (căn lề `16px`)
1. **Khối Tổng thanh toán (Nổi bật nhất trên cùng):**
   - Nhãn phụ trên: `Tổng thanh toán` (`Inter | 12px | Medium | Line-height: 18px`)
   - Số tiền lớn: **`68.400đ`** (`Plus Jakarta Sans | 32px | Bold (700) | Line-height: 40px`)
2. **Khối Thông tin tài xế & Định danh (Thẻ bo góc `12px`, padding `16px`):**
   - **Tên tài xế:** `Lê Quang Minh` (`Plus Jakarta Sans | 24px | SemiBold (600) | Line-height: 30px`)
   - **Biển số xe:** `30K-108.01` (`JetBrains Mono | 20px | Bold (700) | Line-height: 26px`)
   - **Mã chuyến:** `Mã chuyến: GR-20108K` (`JetBrains Mono | 12px | Medium (500) | Line-height: 18px`)
3. **Khối Lộ trình chuyến đi:**
   - **Lộ trình:** `85 Hàng Nón đến Sân bay Nội Bài` (`Inter | 16px | Regular (400) | Line-height: 24px` — giới hạn tối đa 2 dòng, nếu dài hơn cắt bằng `...`)
4. **Khối Chi tiết dòng tiền (Bắt buộc 1 dòng/mục, tên căn trái — số tiền gióng thẳng lề phải trên cùng 1 hàng ngang):**
   - **Hàng 1 (Dòng cước):** Bên trái `Cước 12 km` — Bên phải **`57.000đ`** (`Inter | 16px | Regular (400) | Line-height: 24px`)
   - **Hàng 2 (Dòng phụ phí):** Bên trái `Phụ phí giờ cao điểm x1.2` — Bên phải **`+11.400đ`** (`Inter | 16px | Regular (400) | Line-height: 24px`)
   - *(Đường kẻ ngang phân cách `1px`)*
   - **Hàng 3 (Tổng cộng):** Bên trái `Tổng thanh toán` — Bên phải **`68.400đ`** (`Inter | 16px | Bold (700) | Line-height: 24px`)
5. **Khối Ghi chú chân trang:**
   - **Ghi chú:** `Hóa đơn điện tử đã gửi về email của bạn` (`Inter | 12px | Regular (400) | Line-height: 18px` — tối đa 2 dòng, dài hơn cắt bằng `...`).

---

### 2. Màn hình Hóa đơn ShopeeFood (Bước 4)
*Dựng khung thứ hai kích thước **`375 x 812 px`** đặt cạnh khung trên (không chép logo hay ảnh bản quyền):*
- **Tổng thanh toán:** `145.000đ` (`H1 | 32px | Plus Jakarta Sans Bold | Line-height: 40px`)
- **Tên quán:** `Cơm Tấm Phúc Lộc Thọ` (`H2 | 24px | Plus Jakarta Sans SemiBold | Line-height: 30px`)
- **Chi tiết dòng tiền (tên trái — tiền phải thẳng hàng):**
  - `2x Cơm sườn bì chả` — `130.000đ` (`Body | 16px | Inter Regular | Line-height: 24px`)
  - `Phí giao hàng (3,5 km)` — `15.000đ` (`Body | 16px | Inter Regular | Line-height: 24px`)
- **Mã đơn & Ghi chú:** `Mã đơn: SPF-9010284` (`Caption | 12px | JetBrains Mono Medium | Line-height: 18px`) + `Đơn hàng đã được giao thành công lúc 12:15` (`Caption | 12px | Inter Regular | Line-height: 18px`).