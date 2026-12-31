# CareCue — Electrical Schematic, Netlist & Power Budget

Tài liệu sơ đồ nguyên lý điện (**vector SVG** + **PNG độ phân giải cao**) dành cho dự án **CareCue (Arduino UNO R4 WiFi / Renesas RA4M1)**.

![CareCue Electrical Schematic](./assets/carecue_schematic.png)

> File vector gốc để phóng to không vỡ nét hoặc chỉnh sửa: [`assets/carecue_schematic.svg`](./assets/carecue_schematic.svg)

---

## 1. Bảng đấu dây chi tiết (Netlist)

| STT | Module / Linh kiện | Chân module | Chân Arduino UNO R4 WiFi | Màu dây gợi ý | Ghi chú kỹ thuật |
|---:|---|---|---|---|---|
| 1 | **DS3231 RTC** | `SDA` | `A4 (SDA)` | Xanh dương | Bus I²C, địa chỉ **`0x68`** |
| 2 | **DS3231 RTC** | `SCL` | `A5 (SCL)` | Tím | Bus I²C (chung với VL53L0X) |
| 3 | **DS3231 RTC** | `VCC` / `GND` | `5V` / `GND` | Đỏ / Đen | Lắp pin CR2032 để giữ giờ offline |
| 4 | **VL53L0X ToF** | `SDA` | `A4 (SDA)` | Xanh dương | Bus I²C, địa chỉ **`0x29`** |
| 5 | **VL53L0X ToF** | `SCL` | `A5 (SCL)` | Tím | Bus I²C (không trùng địa chỉ DS3231) |
| 6 | **VL53L0X ToF** | `VCC` / `GND` | **`3.3V`** / `GND` | Cam / Đen | *(Tùy chọn thay thế: cảm biến IR → `OUT` nối `D3`)* |
| 7 | **DFPlayer Mini** | `TX` | `D0 (RX1)` | Xanh lá | Hardware `Serial1` (không đụng USB debug) |
| 8 | **DFPlayer Mini** | `RX` | `D1 (TX1)` qua **trở `1 kΩ`** | Xanh lá | Bảo vệ chân RX 3.3V & giảm rè |
| 9 | **DFPlayer Mini** | `VCC` / `GND` | **Rail `5V`** / **`GND` chung** | Đỏ / Đen | Gắn **tụ `470 µF`** sát `VCC–GND` |
| 10 | **Loa mini `3W 4Ω`** | `SPK+` / `SPK-` | DFPlayer `SPK_1` / `SPK_2` | Đen / Xám | Gắn mặt trước vỏ hộp |
| 11 | **Hall Sensor (A3144)** | `OUT` | `D2 (INT)` | Nâu / Vàng | Cấu hình `INPUT_PULLUP`; nam châm Ø5×2 mm ở ô `HOME` |
| 12 | **Hall Sensor (A3144)** | `VCC` / `GND` | `5V` / `GND` | Đỏ / Đen | Đặt dưới mặt sàn Tầng 2 |
| 13 | **ULN2003 (28BYJ-48)** | `IN1 / IN2 / IN3 / IN4` | `D8 / D9 / D10 / D11` | Xanh ngọc | Half-step sequence cho chuyển động êm |
| 14 | **ULN2003 (28BYJ-48)** | `VCC` / `GND` | **Rail `5V`** / **`GND` chung** | Đỏ / Đen | Cấp từ **adapter `5V 2A` ngoài** |

---

## 2. Dự toán dòng điện (Power Budget)

| Thành phần | Điện áp | Dòng trung bình | Dòng đỉnh (Peak) |
|---|---|---:|---:|
| Arduino UNO R4 WiFi (RA4M1 + ESP32-S3 Wi-Fi + LED Matrix) | 5V | ~120 mA | ~250 mA |
| 28BYJ-48 Stepper + ULN2003 (chỉ chạy lúc xoay đĩa) | 5V | 0 mA (nghỉ) | ~240 mA |
| DFPlayer Mini + loa 3W (chỉ phát lúc nhắc) | 5V | ~20 mA (nghỉ) | ~500 mA |
| DS3231 RTC + VL53L0X + Hall Sensor | 3.3V / 5V | ~30 mA | ~45 mA |
| **Tổng cộng** | **5V** | **~170 mA** | **~1,035 mA** |

→ Adapter **`5V DC / 2A` (`2,000 mA`)** dư gần **2× công suất đỉnh**, đảm bảo stepper xoay và loa phát cùng lúc không bị sụt áp/reset MCU.

---

## 3. Lưu ý khi vẽ lại bằng Fritzing (nếu cần cho bài nộp cuối)
- Giữ nguyên địa chỉ I²C (`0x68` cho DS3231, `0x29` cho VL53L0X) để không cần sửa code.
- Thể hiện rõ **common GND** giữa adapter `5V 2A`, `ULN2003`, `DFPlayer Mini`, và `Arduino UNO R4 WiFi`.
- Nhớ ghi chú **tụ `470 µF`** sát nguồn DFPlayer và **điện trở nối tiếp `1 kΩ`** ở đường `D1 (TX1) → DFPlayer RX`.
