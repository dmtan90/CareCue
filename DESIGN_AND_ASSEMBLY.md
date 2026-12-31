# CareCue — Laser-Cut Mechanical Design, Wiring & Assembly Guide

Tài liệu thiết kế cơ khí (**cắt laser mica/MDF 3 mm — không cần máy in 3D**), sơ đồ đấu dây chi tiết cho **Arduino UNO R4 WiFi**, và quy trình lắp ráp cho dự án **CareCue (28 liều/tuần, Carousel 29 ô)**.

---

## 1. Kiến trúc cơ khí 4 tầng (cắt laser mica / gỗ MDF 3 mm)

Toàn bộ phần vỏ và đĩa chia thuốc dùng vật liệu tấm phẳng **3 mm** (mica trong suốt + MDF/mica màu), ghép bằng **mộng ngón (finger-joint)**, **mộng cắm (slot-tab)** và **trụ đồng M3**.

```text
   ┌───────────────────────────────────────────────┐
   │  Tầng 4: Nắp mica trong suốt 3 mm (bản lề)    │ ← Người nhà mở 1 lần/tuần để xếp 28 liều
   ├───────────────────────────────────────────────┤
   │  Tầng 3: Đĩa xoay Carousel 29 ô (KHÔNG ĐÁY)   │ ← 28 ô thuốc (Sáng/Trưa/Chiều/Tối × 7 ngày)
   │          Ø ngoài 220 mm, Ø trong 110 mm       │   + 1 ô HOME trống, 29 vách đứng cao ~25 mm
   ├───────────────────────────────────────────────┤
   │  Tầng 2: Sàn cố định (Fixed Drop Plate)       │ ← Phẳng, kín, khoét DUY NHẤT 1 lỗ xả
   │          (1 lỗ xả quạt + cảm biến Hall HOME)  │   trùng vị trí máng trượt phía trước
   ├──────────────────┬────────────────────────────┤
   │  Hộp điện tử     │  Mặt trước nghiêng ~70°:   │ ← Tầng 1: Hộp đế MDF/mica (230×260×55 mm)
   │  28BYJ-48 ở tâm  │  • LED Matrix 12×8 (mặt)   │   Chứa stepper, ULN2003, RTC, nguồn 5V 2A,
   │  Máng trượt 35°  │  • Lưới loa 3W (PAM8403)   │   và khay lấy thuốc có cảm biến VL53L0X/IR
   └──────────────────┴────────────────────────────┘
```

### Kích thước từng ô (đảm bảo không kẹt thuốc)
* **Số ô:** `29` ô (`28` ô thuốc + `1` ô `HOME` để trống).
* **Góc mỗi ô:** `360° / 29 ≈ 12.41°`.
* **Bán kính vòng trong:** `R_in = 55 mm` (`Ø = 110 mm`).
* **Bán kính vòng ngoài:** `R_out = 105 mm` (`Ø = 210 mm`, thêm viền bảo vệ thành `Ø = 220 mm`).
* **Chiều dài theo phương bán kính:** `50 mm`.
* **Độ rộng cung tròn (chưa trừ vách 3 mm):**
  * Ở `R_in = 55 mm`: `~11.9 mm` (lòng trong `~8.9 mm`).
  * Ở `R_mid = 80 mm`: `~17.3 mm` (lòng trong `~14.3 mm`).
  * Ở `R_out = 105 mm`: `~22.7 mm` (lòng trong `~19.7 mm`).
  * Chiều cao vách: `25 mm` → chứa thoải mái **3–6 viên thuốc** thông thường mỗi liều.

### Mẹo cắt laser để không cần máy in 3D
1. **Cách dựng đĩa Carousel không đáy (Tầng 3):**
   * Cắt **2 vòng đồng tâm** (vòng trong & vòng ngoài, cao 3 mm) có **29 rãnh chốt** (rộng `3 mm`).
   * Cắt **29 vách ngăn phẳng** (`50 × 25 mm`) có **ngàm chữ T / tab** ở 2 đầu cắm thẳng vào vòng trên và vòng dưới (giống ghép mô hình gỗ), sau đó cố định bằng **keo mica (chloroform/keo acrylic) hoặc keo nến/AB**.
   * Ở tâm đĩa gắn **1 đĩa trục chữ thập (spider hub)** bằng mica khoan lỗ đúng trục **dẹt 5 mm** của động cơ bước **28BYJ-48** (thêm 2 ốc siết M3 ngang hoặc nhỏ keo giữ chắc).
2. **Cách chống kẹt viên thuốc:**
   * Lỗ xả trên Tầng 2 cắt rộng hơn 1 ô một chút (`~13.5°`, bo tròn 4 góc bằng fillet `R = 2 mm`).
   * Máng trượt dẫn thuốc xuống khay trước làm bằng **2 miếng mica ghép góc nghiêng `35°–40°`** (bề mặt mica trơn giúp thuốc trượt thẳng, không vướng).
3. **Định vị mốc `HOME`:**
   * Dán **1 viên nam châm neodymium siêu nhỏ (Ø 5×2 mm)** dưới đáy vách ô `HOME`.
   * Gắn **cảm biến Hall A3144 (hoặc KY-003)** ngay bên dưới mặt sàn Tầng 2 (ở vị trí đối diện lỗ xả hoặc vị trí gốc cố định).

---

## 2. Sơ đồ nối dây (Arduino UNO R4 WiFi)

### Bảng phân chân (không xung đột bus)

| Module / Linh kiện | Chân module | Chân Arduino UNO R4 WiFi | Ghi chú quan trọng |
|---|---|---|---|
| **ULN2003 (28BYJ-48)** | `IN1 / IN2 / IN3 / IN4` | `D8 / D9 / D10 / D11` | Điều khiển 4 pha stepper (half-step êm). |
| | `VCC / GND` | **Nguồn 5V ngoài** / `GND` | **Không** lấy 5V stepper từ chân Arduino để tránh reset MCU. |
| **Hall Sensor (A3144)** | `OUT` | `D2` | `INPUT_PULLUP`, hỗ trợ interrupt. |
| | `VCC / GND` | `5V` / `GND` | |
| **PAM8403 Audio Amp** | `IN_L` | **`A0 (DAC)`** qua **tụ `1 µF`** | Audio stream từ **ESP32-S3 (8 MB Flash LittleFS)** qua UART nội bộ. |
| | `L+ / L−` | Loa mini `3W 4Ω` | Gắn vào mặt trước hộp. |
| | `VCC / GND` | **Nguồn 5V ngoài** / `GND` | Thêm tụ **470 µF** song song `VCC-GND` sát PAM8403. |
| **DS3231 RTC** | `SDA / SCL` | `SDA (A4) / SCL (A5)` | Địa chỉ I²C `0x68` (giữ giờ offline khi mất Wi-Fi). |
| | `VCC / GND` | `5V` (hoặc `3.3V`) / `GND` | Có pin đồng xu CR2032. |
| **VL53L0X (ToF)** | `SDA / SCL` | `SDA (A4) / SCL (A5)` | Chung bus I²C với DS3231 (`0x29` — không trùng địa chỉ). |
| | `VCC / GND` | `3.3V` / `GND` | *(Nếu dùng cảm biến IR rẻ tiền thì nối `OUT → D3`)* |
| **LED Matrix 12×8** | Tích hợp sẵn trên board | Nội bộ (`Arduino_LED_Matrix.h`) | Không tốn dây nối ngoài! |

*(Ghi chú: Đã **bỏ DFPlayer Mini và thẻ microSD rời** — toàn bộ file giọng nói nén được lưu trực tiếp trên **8 MB Flash (LittleFS)** của `ESP32-S3-MINI-1-N8` tích hợp sẵn trên UNO R4 WiFi, và chân `D0/D1` hoàn toàn rảnh.)*

### Sơ đồ khối nguồn (Rất quan trọng để chạy ổn định)

```text
Adapter 5V 2A
  ├──► USB-C / 5V Rail ──► Arduino UNO R4 WiFi (ESP32-S3 + RA4M1)
  ├──► 5V Rail ──────────► ULN2003 (28BYJ-48 stepper)
  ├──► 5V Rail + tụ 470µF ► PAM8403 Audio Amp (loa 3W)
  └──► GND chung (bắt buộc nối tất cả GND lại với nhau!)
```

> **Lưu ý an toàn điện:** Nếu cấp nguồn cho **Arduino UNO R4 WiFi** qua cổng **USB-C** để tiện nạp code khi test, vẫn phải nối **chung `GND`** giữa adapter 5V (cấp cho stepper/PAM8403) và `GND` của Arduino.

---

## 3. Quy trình lắp ráp từng bước vào vỏ mica/MDF

1. **Bước 1 — Sơn/dán nhãn & lắp mặt trước:**
   * Gắn **Arduino UNO R4 WiFi** lên mặt nghiêng phía trước bằng **4 trụ đồng M3 (cao 10 mm)**, khoét ô chữ nhật phía trước khớp đúng vùng **LED matrix 12×8** (che bằng mica khói/mờ mỏng giúp ánh sáng LED dịu và đẹp hơn).
   * Gắn **loa 3W** ngay cạnh lỗ khoét lưới âm thanh.
2. **Bước 2 — Lắp cụm điện tử trong Tầng 1:**
   * Bắt cố định **ULN2003**, **DS3231 RTC**, **PAM8403 Audio Amp**, và **protoboard phân phối nguồn 5V/GND** lên đáy hộp.
   * Bắt **động cơ bước 28BYJ-48** đúng tâm mặt dưới Tầng 2 (sàn cố định) sao cho trục thò thẳng lên trên.
3. **Bước 3 — Lắp máng trượt & cảm biến lấy thuốc:**
   * Ghép máng trượt mica góc nghiêng `35°–40°` dẫn từ lỗ xả của Tầng 2 thẳng xuống khay hứng thuốc phía trước.
   * Gắn **VL53L0X ToF** (hoặc IR) nhìn chéo vào khay lấy thuốc để phát hiện khi thuốc rơi xuống và khi người già nhấc thuốc ra.
4. **Bước 4 — Gắn cảm biến `HOME` & đĩa xoay Carousel (Tầng 3):**
   * Gắn **Hall sensor** dưới mặt sàn Tầng 2; dán nam châm nhỏ ở vách ô `HOME` trên đĩa xoay.
   * Đặt đĩa xoay **29 ô** lên trục stepper (thêm 2–3 vòng đệm Teflon/mica trơn hoặc băng dính trơn ở 4 điểm đỡ ngoài rìa để đĩa xoay êm, không bị xệ khi chứa đầy thuốc).
   * Dán nhãn rõ **1–28** (`T2` → `CN`, mỗi ngày 4 ký hiệu: **Sáng / Trưa / Chiều / Tối**).
5. **Bước 5 — Cắm dây, kiểm tra trước khi đóng nắp:**
   * Cắm dây theo bảng chân ở mục 2, buộc gọn bằng dây rút để không cọ vào trục xoay.
   * Chạy sketch test lần lượt: *(1) Quét I²C thấy `0x68` và `0x29` → (2) Homing & xoay đủ 29 bước không kẹt → (3) Thử rơi thuốc giả (đậu/kẹo) qua lỗ xả → (4) Phát audio qua `DAC A0` + `PAM8403` → (5) Kiểm tra LED Matrix + Web UI & ghi âm trên ESP32-S3*.
6. **Bước 6 — Đóng nắp mica trong suốt (Tầng 4):**
   * Lắp nắp bản lề + chốt giữ đơn giản (tránh người lẫn trí tự mở nhầm nhiều ô).
