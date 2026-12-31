# CareCue — Dual-MCU Electrical Schematic, Netlist & Power Budget (Rev 2.0)

Tài liệu sơ đồ nguyên lý điện theo kiến trúc **Dual-MCU trên 1 bo `Arduino UNO R4 WiFi` duy nhất** (**không cần bo ESP32 rời, không cần DFPlayer Mini, không cần thẻ microSD**).

![CareCue Dual-MCU Electrical Schematic](./assets/carecue_schematic.png)

> File vector gốc: [`assets/carecue_schematic.svg`](./assets/carecue_schematic.svg)

---

## 1. Phân chia vai trò Dual-MCU nội bộ (`TXB0108DQSR` 3.3V ↔ 5V)

| Chip tích hợp sẵn trên UNO R4 WiFi | Vai trò chính |
|---|---|
| **`ESP32-S3-MINI-1-N8`** *(Dual-core LX7, 512 KB SRAM, **8 MB Flash**)* | **Host / Network / Storage / OTA Brain:** Host Web UI (28 ô + ghi âm giọng nói từ trình duyệt), lưu file audio nén trong **8 MB Flash (LittleFS)**, xử lý Wi-Fi/NTP/Telegram/webhook Mi Band 9 Pro, **OTA cho cả ESP32-S3 & RA4M1**, stream audio & gửi lệnh cấp cao qua **UART nội bộ**. |
| **`Renesas RA4M1`** *(Arm Cortex-M4F 48 MHz, 256 KB Flash, 32 KB SRAM, **12-bit DAC**)* | **Real-Time Motion & IO Controller:** Điều khiển stepper **29 ô**, đọc `Hall HOME`, `VL53L0X ToF`, `DS3231 RTC`, vẽ biểu cảm **LED matrix 12×8**, phát audio ra chân **`DAC (A0)`** → **`PAM8403`**, và giữ lịch an toàn offline khi ESP32/Wi-Fi khởi động lại hoặc đang OTA. |

---

## 2. Bảng đấu dây chi tiết (Netlist)

| STT | Module / Linh kiện | Chân module | Chân Arduino UNO R4 WiFi | Màu dây gợi ý | Ghi chú kỹ thuật |
|---:|---|---|---|---|---|
| 1 | **DS3231 RTC** | `SDA` | `A4 (SDA)` | Xanh dương | Bus I²C, địa chỉ **`0x68`** |
| 2 | **DS3231 RTC** | `SCL` | `A5 (SCL)` | Tím | Bus I²C (chung với VL53L0X) |
| 3 | **DS3231 RTC** | `VCC` / `GND` | `5V` / `GND` | Đỏ / Đen | Pin CR2032 giữ giờ offline |
| 4 | **VL53L0X ToF** | `SDA` | `A4 (SDA)` | Xanh dương | Bus I²C, địa chỉ **`0x29`** |
| 5 | **VL53L0X ToF** | `SCL` | `A5 (SCL)` | Tím | Bus I²C (không trùng địa chỉ) |
| 6 | **VL53L0X ToF** | `VCC` / `GND` | **`3.3V`** / `GND` | Cam / Đen | *(Tùy chọn thay thế: IR → `D3`)* |
| 7 | **PAM8403 Audio Amp** | `IN_L` | **`A0 (DAC)`** qua **tụ `1 µF`** | Xanh lá | Tụ ghép AC chặn DC; audio stream từ ESP32-S3 |
| 8 | **PAM8403 Audio Amp** | `VCC` / `GND` | **Rail `5V`** / **`GND` chung** | Đỏ / Đen | Gắn **tụ `470 µF`** sát `VCC–GND` |
| 9 | **Loa mini `3W 4Ω`** | `SPK+` / `SPK-` | PAM8403 `L+` / `L−` | Đen / Xám | Gắn mặt trước hộp |
| 10 | **Hall Sensor (A3144)** | `OUT` | `D2 (INT)` | Nâu / Vàng | `INPUT_PULLUP`; nam châm Ø5×2 mm ở ô `HOME` |
| 11 | **Hall Sensor (A3144)** | `VCC` / `GND` | `5V` / `GND` | Đỏ / Đen | Đặt dưới mặt sàn Tầng 2 |
| 12 | **ULN2003 (28BYJ-48)** | `IN1 / IN2 / IN3 / IN4` | `D8 / D9 / D10 / D11` | Xanh ngọc | Half-step easing; **nguồn 5V ngoài** |
| 13 | **ULN2003 (28BYJ-48)** | `VCC` / `GND` | **Rail `5V`** / **`GND` chung** | Đỏ / Đen | Cấp từ **adapter `5V 2A`** |

*(Ghi chú: Chân `D0 (RX1)` và `D1 (TX1)` hiện hoàn toàn rảnh để mở rộng sau này).*

---

## 3. Dự toán dòng điện (Power Budget)

| Thành phần | Điện áp | Dòng trung bình | Dòng đỉnh (Peak) |
|---|---|---:|---:|
| Arduino UNO R4 WiFi (ESP32-S3 + RA4M1 + LED Matrix) | 5V | ~120 mA | ~250 mA |
| 28BYJ-48 Stepper + ULN2003 (chỉ chạy lúc xoay đĩa) | 5V | 0 mA (nghỉ) | ~240 mA |
| PAM8403 + loa 3W (chỉ phát lúc nhắc) | 5V | ~15 mA (nghỉ) | ~500 mA |
| DS3231 RTC + VL53L0X + Hall Sensor | 3.3V / 5V | ~30 mA | ~45 mA |
| **Tổng cộng** | **5V** | **~165 mA** | **~1,035 mA** |

→ Adapter **`5V DC / 2A`** dư gần **2× công suất đỉnh**, đảm bảo không sụt áp/reset MCU.

---

## 4. Lưu ý nạp firmware lần đầu cho Dual-MCU OTA
- Lưu sẵn 1 bản backup firmware gốc `uno-r4-wifi-usb-bridge` trước khi nạp custom firmware lên `ESP32-S3-MINI-1-N8`.
- Lần đầu nạp `ESP32-S3`: chập header `ESP_DOWNLOAD` xuống `GND` rồi nạp qua `esptool`/Arduino-ESP32. Sau khi có phân vùng **OTA**, mọi cập nhật cho cả **ESP32-S3** và **RA4M1** đều làm **từ xa qua Wi-Fi**!
