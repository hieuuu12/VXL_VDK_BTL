# CO3009 – Hệ thống đèn giao thông 2 tuyến trên XNUCLEO-F103RB

**Môn:** Vi xử lý – Vi điều khiển (CO3009) · **Giảng viên hướng dẫn:** TS. Lê Trọng Nhân
**Lớp:** L01 · **Nhóm:** 2410997_2413963_2413841 · **Học kỳ:** HK1, năm học 2026–2027
**Bản nộp:** nhánh `main`, tag `v1.0-final`

## Thành viên

| Họ tên | MSSV | GitHub | Phụ trách |
| --- | --- | --- | --- |
| Nguyễn Đức Hiếu | 2410997 | [@hieuuu12](https://github.com/hieuuu12) | Scheduler O(1), biến dùng chung (`global`), máy trạng thái chuyển chế độ (`fsm_mode`), cấu hình `.ioc`, tích hợp `main.c` |
| La Quốc Vinh | 2413963 | [@vinhla29](https://github.com/vinhla29) | Software timer, nút nhấn, module đèn và lớp an toàn, chế độ tự động (`fsm_automatic`), chế độ bằng tay (`fsm_manual`), test plan |
| Đào Ngọc Thanh Tú | 2413841 | [@thanhtu988](https://github.com/thanhtu988) | Bus I2C, LCD, DHT20, giao diện LCD (`display`), chế độ chỉnh thời gian (`fsm_tuning`) |

## 1. Mô tả dự án

Hệ thống điều khiển đèn giao thông cho ngã tư 2 tuyến đường trên mạch XNUCLEO-F103RB (chip STM32F103RB). Toàn bộ chương trình chạy trên một scheduler O(1) với nhịp 10 ms, gồm 3 chế độ:

- **Tự động (AUTO):** 2 tuyến Đỏ – Xanh – Vàng luân phiên theo thời gian cài đặt, mặc định Đỏ 5 s, Xanh 3 s, Vàng 2 s. LCD đếm ngược số giây còn lại của từng tuyến.
- **Bằng tay (MANUAL):** đèn đứng yên ở pha hiện tại, mỗi lần nhấn nút sang đúng một pha kế, có khoá 1 s giữa hai lần nhấn.
- **Chỉnh thời gian (TUNING):** chỉnh thời gian Đỏ, Xanh, Vàng bằng nút nhấn. Khi lưu, hệ thống kiểm tra ràng buộc Đỏ = Xanh + Vàng.

LCD 16x2 hiển thị trạng thái đèn và nhiệt độ, độ ẩm đọc từ cảm biến DHT20 mỗi 2 s.

**An toàn:** tại mọi thời điểm ít nhất một tuyến Đỏ, hoặc cả hai cùng tắt, nên không bao giờ có 2 tuyến cùng Xanh. Lớp 1 là các máy trạng thái chỉ dùng các pha hợp lệ. Lớp 2 là `traffic_set_pair()`: gặp cặp màu sai thì ép cả 2 tuyến Đỏ, sáng LED PC9 và LCD hiện `SAFETY ERR`.

## 2. Kết nối phần cứng

| Thiết bị | Chân Arduino | Chân STM32 | Chế độ GPIO | User Label |
| --- | --- | --- | --- | --- |
| Đèn tuyến 1 | D3, D4 | PB3, PB5 | Output Push-Pull | `TL1_A`, `TL1_B` |
| Đèn tuyến 2 | D5, D6 | PB4, PB10 | Output Push-Pull | `TL2_A`, `TL2_B` |
| Nút 1, nút 2 | D7, D8 | PA8, PA9 | Input, Pull-up | `BTN_1`, `BTN_2` |
| Nút 3, nút 4 | D9, D10 | PC7, PB6 | Input, Pull-up | `BTN_3`, `BTN_4` |
| Nút USER | – | PC13 | Input | `BTN_USER` |
| LED heartbeat | – | PA5 | Output Push-Pull | `LED_HB` |
| LED báo lỗi an toàn | – | PC9 | Output Push-Pull | `LED_ERR` |
| LCD (PCF8574) + DHT20 | Khe I2C (màu đỏ) | PB8 = SCL, PB9 = SDA | I2C1 remap, 100 kHz | – |

- **Debug:** SYS → Debug = Serial Wire. Nhờ vậy PB3, PB4 dùng được làm GPIO.
- **Timer:** TIM2, f_TIM = 64 MHz, PSC = 6399, ARR = 99, cho ngắt 10 ms; bật TIM2 global interrupt.
- **Địa chỉ I2C:** DHT20 = 0x38; LCD được `lcd_init()` tự dò (0x27, 0x3F, 0x20–0x26, 0x39–0x3E).

Tổ hợp tín hiệu của module đèn, đo trên mạch:

| Chân A | Chân B | Màu |
| --- | --- | --- |
| 0 | 0 | Tắt |
| 1 | 1 | Đỏ |
| 0 | 1 | Vàng |
| 1 | 0 | Xanh |

## 3. Cấu trúc thư mục

```
VXL_VDK_BTL/
├── Core/
│   ├── Inc/                   file .h của từng module
│   ├── Src/
│   │   ├── main.c             khởi tạo, thêm task, vòng SCH_Dispatch_Tasks, ngắt TIM2 gọi SCH_Update   (A)
│   │   ├── scheduler.c        scheduler O(1)                                    (A)
│   │   ├── global.c           chế độ, pha, thời gian Đỏ/Xanh/Vàng dùng chung    (A)
│   │   ├── fsm_mode.c         máy trạng thái chuyển chế độ                      (A)
│   │   ├── software_timer.c   timer phần mềm theo tick 10 ms                    (B)
│   │   ├── button.c           chống dội, nhấn giữ, tự lặp khi giữ               (B)
│   │   ├── traffic_light.c    xuất đèn, kiểm tra bất biến an toàn               (B)
│   │   ├── fsm_automatic.c    chế độ tự động                                    (B)
│   │   ├── fsm_manual.c       chế độ bằng tay                                   (B)
│   │   ├── i2c_bus.c          quét và khôi phục bus I2C                         (C)
│   │   ├── lcd.c              LCD 16x2 qua PCF8574, bộ đệm và flush từng phần   (C)
│   │   ├── dht20.c            đọc DHT20 không chặn, kiểm tra CRC-8              (C)
│   │   ├── display.c          nội dung LCD theo chế độ                          (C)
│   │   ├── fsm_tuning.c       chế độ chỉnh thời gian                            (C)
│   │   └── stm32f1xx_*.c, system_stm32f1xx.c, syscalls.c, sysmem.c   (CubeMX sinh)
│   └── Startup/               startup_stm32f103rbtx.s
├── Drivers/                   HAL và CMSIS của STM32F1 (CubeMX sinh)
├── docs/                      thiết kế chung (design.md), sơ đồ máy trạng thái, màn hình LCD, test plan
├── test_pc/                   test trên PC cho các module của B (gcc, HAL giả lập)
├── test/                      test trên PC cho các module của C (gcc, phần cứng giả lập)
├── tools/check_static.sh      kiểm tra tĩnh trước khi nộp
├── VXL_VDK_BTL.ioc            cấu hình CubeMX
├── STM32F103RBTX_FLASH.ld     linker script
└── README.md
```

## 4. Build và nạp chương trình

1. Cài **STM32CubeIDE**. Nhóm dùng bản 1.7.0.
2. Clone mã nguồn và chuyển sang bản nộp:
   ```bash
   git clone https://github.com/hieuuu12/VXL_VDK_BTL.git
   cd VXL_VDK_BTL
   git checkout v1.0-final
   ```
3. Mở STM32CubeIDE → **File → Open Projects from File System** → chọn thư mục `VXL_VDK_BTL` → **Finish**.
4. Cấu hình trong `.ioc` đã đúng sẵn: board NUCLEO-F103RB, SYS → Debug = Serial Wire, I2C1 ở PB8/PB9, TIM2 10 ms. Không cần bấm Generate Code.
5. Chọn project, nhấn **Ctrl+B**. Kết quả đúng: `0 errors, 0 warnings`.
6. Cắm mạch vào máy tính qua cổng USB (ST-LINK). Chọn **Run → Run As → STM32 Cortex-M C/C++ Application** → **OK**. Console báo `Download verified successfully` là chương trình đã chạy.

Nếu nạp lỗi:

| Hiện tượng | Cách xử lý |
| --- | --- |
| `Failed to start GDB server`, `No device found on target` | Run → Debug Configurations → tab Debugger → Reset behaviour = **Connect under reset**. Giữ nút RESET trên mạch, bấm Run, thả RESET khi Console bắt đầu chạy. |
| Nạp được 1 lần rồi không nạp được nữa | Kiểm tra SYS → Debug = Serial Wire, rồi làm theo video của môn học: https://www.youtube.com/watch?v=qxaW6FMiVWQ |
| LCD sáng nền nhưng không có chữ, hoặc ra ký tự lạ | Kiểm tra dây LCD ở khe I2C, rồi nhấn RESET. LCD chỉ được khởi tạo lúc chip khởi động. |

**Kiểm tra tĩnh** (Git Bash, ở thư mục gốc repo): `bash tools/check_static.sh`. Script kiểm tra không có lệnh HAL trong các file `fsm_*.c`, không còn `HAL_Delay` trong task, và không module nào ghi thẳng ra chân đèn.

**Test trên PC** (không cần mạch, cần gcc, trên Windows dùng MSYS2 hoặc WSL):
- Module của B: `cd test_pc && make`
- Module của C: `sh test/pc/run.sh`

## 5. Hướng dẫn vận hành

**Khởi động:** sau khi cấp nguồn hoặc nhấn RESET, cả hai tuyến Đỏ 1 s, sau đó vào chế độ tự động với thời gian mặc định 5/3/2 s. LED PA5 nháy đều (sáng 0,5 s, tắt 0,5 s) cho biết scheduler đang chạy.

**Chuyển chế độ:** nút B1 chuyển theo vòng **AUTO → MANUAL → TUNING → AUTO**. Chỉ B1 đổi chế độ; các nút khác chỉ có tác dụng bên trong một chế độ.

| Nút | AUTO | MANUAL | TUNING |
| --- | --- | --- | --- |
| B1 (D7) | Sang MANUAL | Sang TUNING | Về AUTO (Đỏ–Đỏ 1 s trước) |
| B2 (D8) | – | Sang pha kế (khoá 1 s) | Chọn đèn cần chỉnh: Đỏ → Xanh → Vàng |
| B3 (D9) | – | – | +1 s, giữ ≥ 1 s thì tăng liên tục |
| B4 (D10) | – | – | −1 s, giữ ≥ 1 s thì giảm liên tục |
| USER (PC13) | Đổi trang LCD | Đổi trang LCD | Lưu (kiểm tra ràng buộc) |

**AUTO:** chu kỳ Đỏ1–Xanh2 (3 s) → Đỏ1–Vàng2 (2 s) → Xanh1–Đỏ2 (3 s) → Vàng1–Đỏ2 (2 s), rồi lặp lại. Thời gian Đỏ của một tuyến bằng Xanh + Vàng của tuyến kia.

**MANUAL:** khi vào, đèn giữ nguyên pha đang chạy và không tự đổi nữa. Mỗi lần nhấn B2 đèn sang đúng một pha kế theo vòng trên, nên tuyến đang Xanh luôn qua Vàng rồi tuyến kia mới được Xanh. Sau mỗi lần nhấn, B2 bị khoá 1 s; nhấn trong lúc khoá bị bỏ qua.

**TUNING:** khi vào, cả hai tuyến chuyển Đỏ và nháy 1 Hz. Giá trị được chỉnh trên một bản tạm; dấu `*` trên LCD nghĩa là còn thay đổi chưa lưu. Khi nhấn USER, hệ thống kiểm tra:
- Đỏ = Xanh + Vàng;
- Xanh ≥ 1 s và Vàng ≥ 1 s;
- Đỏ ≤ 99 s.

Hợp lệ thì LCD hiện `SAVED` 2 s và thời gian mới được áp dụng khi về AUTO. Sai thì LCD hiện lỗi 2 s (`ERR: R!=G+Y`, `ERR: G,Y >= 1s` hoặc `ERR: R > 99s`), thời gian đang dùng giữ nguyên. Về AUTO khi chưa lưu thì bản tạm bị bỏ.

Ví dụ đổi thời gian thành Đỏ 6, Xanh 4, Vàng 2: từ AUTO nhấn B1 hai lần để vào TUNING → B3 một lần (Đỏ = 6) → B2 (chọn Xanh) → B3 một lần (Xanh = 4) → USER (hiện `SAVED`) → B1 về AUTO.

**Màn hình LCD:**

| Chế độ | Dòng 1 | Dòng 2 |
| --- | --- | --- |
| AUTO | `AUTO 1:R05 2:G03` (màu và số giây còn lại từng tuyến) | `T:28.5C H:65.2%` hoặc `SET R05 G03 Y02` (nhấn USER để đổi) |
| MANUAL | `MAN R1 - G2` | `T:28.5C H:65.2%` hoặc `SET R05 G03 Y02` |
| TUNING | `TUNE >RED  : 05s` (đèn đang chọn) | `R05 G03 Y02 *` |

Dòng 2 hiện `T:--.-C H:--.-%` khi chưa đọc được DHT20.

**Đèn báo:** LED PA5 nháy là hệ thống đang chạy. LED PC9 sáng và LCD hiện `SAFETY ERR` là lớp an toàn vừa chặn một cặp màu sai.

**Lưu ý:**
- Cắm hoặc rút module khi đã rút cáp USB. Nếu lỡ cắm khi mạch đang chạy, nhấn RESET.
- Thời gian đã lưu nằm trong RAM: nhấn RESET thì quay về 5/3/2 s.

Video demo: https://drive.google.com/file/d/1gFq_R_9GX2UwvB8K3fiPOY30rIaSRRGL/view?usp=drivesdk

## 6. Thiết kế tóm tắt

Hệ thống chia 4 lớp: phần cứng (GPIO, I2C1, TIM2) → scheduler O(1) → module phụ trợ (software timer, nút, đèn, LCD, DHT20) → máy trạng thái. Chỉ module phụ trợ và `main.c` được gọi hàm HAL; các file `fsm_*.c` chỉ gọi hàm của module.

**Scheduler:** danh sách task sắp theo thời điểm chạy, mỗi task lưu `Delay` tương đối so với task đứng trước. `SCH_Update()` (gọi trong ngắt TIM2) chỉ giảm `Delay` của task đầu, nên là O(1). Task có `Period = 0` là one-shot, chạy một lần rồi tự bị xoá.

| Task | Delay (tick) | Period (tick) | File |
| --- | --- | --- | --- |
| `timer_run` | 0 | 1 | software_timer.c |
| `button_read` | 0 | 1 | button.c |
| `fsm_mode_run` | 1 | 1 | fsm_mode.c |
| `display_update` | 3 | 25 | display.c |
| `lcd_flush` | 5 | 1 | lcd.c |
| `dht20_trigger` | 100 | 200 | dht20.c |
| `heartbeat` (PA5) | 0 | 50 | main.c |
| `blink_red` (chỉ trong TUNING) | 50 | 50 | fsm_mode.c |
| `dht20_read` (one-shot) | 8 | 0 | dht20.c |
| `msg_clear` (one-shot) | 200 | 0 | display.c |

Tick = 10 ms. Chi tiết thiết kế, bảng chuyển chế độ và hợp đồng API giữa các file nằm trong `docs/design.md`.

## 7. Quy ước

- Tên file chữ thường, nối bằng gạch dưới (`fsm_automatic.c`). Tên hàm dạng `<module>_<hành_động>()` (`button_read()`, `traffic_set_pair()`).
- Biến toàn cục có tiền tố `g_` (`g_mode`, `g_time_red`), hằng số viết hoa (`TIME_RED_DEFAULT`).
- Không gọi HAL trong `fsm_*.c`. Không dùng `HAL_Delay` sau khi scheduler chạy; chỉ `lcd_init()` và `dht20_init()` dùng lúc khởi động.
- Code tự viết trong `main.c` chỉ nằm giữa các cặp `USER CODE BEGIN` / `USER CODE END`.
- Nhánh: `main` chứa bản nộp, `dev` là nhánh tích hợp, mỗi phần việc một nhánh `feature/...` và vào `dev` qua Pull Request. Mỗi thành viên commit bằng tài khoản của mình.
