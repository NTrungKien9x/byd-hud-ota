================================================================================
  GM DPS CHECKSUM TOOL v2.7.0 — HƯỚNG DẪN SỬ DỤNG / USER GUIDE / 使用说明
  Copyright © NTK's
  ECM (E37..E98/MR140 + Full Flash) | TCM | FSCM | BCM | IPC/HVAC/K41 |
  HMI 2.5 / P16 LE | Global-B 0301 | Vehicle Features | DTC | 864B RSA | PIN/OBD
================================================================================

MỤC LỤC / CONTENTS / 目录:
  [1] TIẾNG VIỆT (Vietnamese)
  [2] ENGLISH
  [3] 简体中文 (Simplified Chinese)


================================================================================
[1] TIẾNG VIỆT — HƯỚNG DẪN SỬ DỤNG ĐẦY ĐỦ
================================================================================

1. GIỚI THIỆU
   GM DPS Checksum Tool v2.7.0 (Bản quyền © NTK's) là công cụ độc lập 1 file duy
   nhất chạy trên Windows 32/64-bit (.NET Framework 4.5 trở lên — đã tích hợp sẵn
   trong Windows 10/11, biên dịch x86 để nạp trực tiếp mọi driver J2534 32-bit),
   hỗ trợ trọn bộ công việc trên gói lập trình GM DPS:
   - Kiểm tra & tính lại Checksum tự động cho ECM (E37..E98 + Full Flash + Delphi
     MR140/HV240), TCM (T43/T76/T87), FSCM (OS 0x200 & Cal 3), BCM, IPC/HVAC/K41
     và các module Global-A Little-Endian (HMI 2.5 MyLink, IPC P16 RH850, ARM).
   - Kích hoạt tính năng xe (Vehicle Feature Activator — quy tắc đã xác minh từ
     file GM thật: HMI 2.5 VIM, Astra J FogLight, Malibu BCM, Astra K A11 UVC):
     tự nhận diện PN/Slot, hiển thị rõ file & offset bản bung + byte Zin -> Mod,
     tự động bung -> vá -> tính lại Checksum -> đóng gói lại & xác minh hậu ghi.
   - Giải nén & đóng gói chuẩn E84 RLE (FF..00) và FFFF_0001 LZMA1 (FF..01,
     dict 4KB chuẩn bootloader GM) cho calibration ECM E80/E84/E92/E98.
   - Tra cứu & Bật/Tắt trực tiếp mã lỗi DTC (E80 / E84 / E88 / E98, gồm cả gói
     E84 RLE, FFFF_0001 LZMA1 và Full Flash) kèm tự động tính lại Checksum & nén lại.
   - Đọc Mã PIN & VIN qua cổng OBD-II (cáp J2534: Bosch MDI, Scanmatik SM2, Autel
     MaxiFlash...) VÀ đọc PIN & VIN 100% offline từ file Dump EEPROM / D-Flash.
   - Soi & xác thực chữ ký 864B GM RSA-2048 đủ 3 lớp (SHA-256 + File Sig + Root),
     hỗ trợ đầy đủ Global-A & Global-B (GB_BCM, E88, EPS_TRW đa segment, I3L/I35L...).
   - Tính mã Seed-Key GM 2-byte offline (768 thuật toán chuẩn dllsecurity.dll).
   - Tự kiểm tra & cập nhật phiên bản mới qua OTA có xác thực SHA-256.

   Giao diện hỗ trợ 3 ngôn ngữ (Tiếng Việt / English / 简体中文), chuyển đổi tức
   thì ở góc trên bên phải và tự động lưu vào Windows Registry.

--------------------------------------------------------------------------------
2. CÁC MODULE & THUẬT TOÁN HỖ TRỢ
--------------------------------------------------------------------------------
   - ECM & TCM ACDelco (E37 / E38 / E39 / E40 / E67 / E78 / E80 / E83 / E84 / E92 / E98 / Bolt EV / T43 / T76 / T87 — Calibration & Full Flash 3-6MB):
     + Tự động giải nén & nén lại cả 2 chuẩn nén GM DPS:
       * E84 RLE (header FF FF FF FF 00 00 00 00)
       * FFFF_0001 LZMA1 Alone (header FF FF FF FF 00 00 00 01, dict 4KB — Equinox, Malibu Premier...)
     + Tự động nhận diện offset CS1 theo đời hộp: +0x20 (E78..E98/T87), +0x1E (E37/E38/E67/E40), +0x1D (A108), +0x1C (TCM T43/T76 & P12).
     + Hỗ trợ file Full Flash nguyên khối 3MB (E78/E83), 4MB (E80), 6MB (E84): tự động tách & kiểm tra/sửa toàn bộ segment (8102..8506: SB0..SB3 + CS1 + CS2) và tra cứu/bật-tắt DTC trực tiếp trên 1 file Full Flash duy nhất.
     + Xác thực read-only CS1 + CS2 trên file OS ACDelco (header copy 0x80 cho Slave/Monitor CPU OS 0x2007 E38/E39, 0x100 T43/T76, 0x200 FSCM 20791915/20964291 và 0x800 E39/E78/E80/E84/E92/E98) — không bao giờ ghi đè OS RSA.
     + Hỗ trợ đầy đủ FSCM Cal 3 (0x8304 0x2001 2KB đuôi AA 55 55 AA — CS1 CRC-16/ARC trên 256B đầu [0x02..0x100), CS2 toàn file) và xác thực read-only Delphi MR140/HV240 (Aveo/Lacetti 256KB zero-sum Cal 0x30000..0x38000 & Flash 0x00002..0x40000).
     + Nhận diện & bảo vệ read-only gói Bosch ME17/EDC17/MED17 TriCore, Delphi MT80.1, Siemens/Continental Simtec 76.1, Hitachi/Jatco CVT TCM, B218L/SOD Radar, K177 HV Battery (Bolt EV) và K17 EBCM ABS.
     + Level-2 Safety Monitor Blocks (u16BE sum -> bù 2 u32BE):
       * 37 hồ sơ cố định đã xác minh (E84/E80/E78/E83/E39/E92/E98/E88/Bolt EV cả 0x8506 lẫn 0x8304 SB3 — gồm E39 12648987 [2012 SRX 3.6L LFX], E39 12646229, E88 24117101/24117109 — tính lại chính xác ngay cả khi sửa trực tiếp bên trong vùng Safety Block).
       * Tự động dò Safety Block cho các bản 0x8506 (3 khối E80/E84 & 1 khối E98/Bolt EV) và 0x8304 12KB (SB3).
     + Tính CS1 (CRC-16/ARC, Little-Endian) và CS2 @ +0x0000 (Bù 2 u16 BE).

   - ECM ACDelco E88 & Global-B GB_BCM (04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2):
     + Tự động giải nén container 04020000 chuẩn LZMA1 Alone (Trax E88, ZR5, 19MY K34, Tahoe 2022 Global-B BCM...).
     + Hỗ trợ động header 0301 đa segment (delta 0, 12, 20..132; pad 0/4/8B) — kiểm tra đủ 4 lớp: CS1, CS2, Header SHA-256 và RSA-2048 PKCS#1 v1.5 (chỉ đọc).

   - BCM GM Global-A (Calibration & OS, hỗ trợ RAW và GZip):
     + Tính checksum @ +0x0000 theo chuẩn Bù 1 u16 Big-Endian (~sum_u16_BE).

   - IPC GM UDB / HVAC (K33) / Park Assist (K41) — Calibration & OS:
     + Tính checksum @ +0x0000 theo chuẩn Bù 2 u16 Big-Endian (-sum_u16_BE).

   - GM Global-A Little-Endian (HMI 2.5 MyLink, IPC P16 RH850, Module ARM):
     + Tính checksum @ +0x0000 theo chuẩn Bù 2 u16 Little-Endian (-sum_u16_LE), hỗ trợ cả file độ dài lẻ (HMI 2.5, đệm byte cao 0x00) lẫn độ dài chẵn (IPC P16 Equinox, Impala ARM).

   - Container 0301 ký RSA-2048 (GB_BCM / IPC_C4B / I35L / I3L / LOWRADIO / BYOM2 / EPS_NXT / EPS_TRW...):
     + Kiểm tra 3–4 lớp: Inner CS (nếu có), Header SHA-256 và chữ ký RSA-2048 (chỉ đọc).

   - Bảng cấu hình GM Config Table (ZX / AB / AC / AD / AA / BA / FA / GA...):
     + Nhận diện Part Number, mã bảng, số bản ghi và bỏ qua an toàn (không dùng CS).

   - Chế độ "Tự động nhận diện (Auto)":
     + Không đoán bừa: file lạ sẽ được gắn "BỎ QUA (Unknown)" để người dùng chọn
       chế độ thủ công nếu cần. Tự động bỏ qua DPS Utility, .tbl, .xml, .cfg,
       .cfx, .txt, .bak, DLL/EXE (kiểm tra PE thật) và ZIP lồng nhau.
     + Đọc trực tiếp gói GM DPS .zip (tương thích cả gói bị sai header EOCD).

--------------------------------------------------------------------------------
3. KIỂM TRA & SỬA CHECKSUM (GIAO DIỆN CHÍNH)
--------------------------------------------------------------------------------
   Bước 1: Chạy GM_DPS_ChecksumTool.exe, giữ "Chế độ ECU" ở "Tự động nhận diện".
   Bước 2: Kéo thả file lẻ, cả thư mục, hoặc gói GM DPS (.zip) vào cửa sổ (hoặc
           dùng các nút "Thêm File...", "Thêm Thư mục...", "Mở gói DPS (.zip)").
   Bước 3: Xem cột "Trạng thái":
           - HỢP LỆ (OK)   : Checksum chuẩn, sẵn sàng nạp qua GM DPS.
           - SAI CHECKSUM  : File đã chỉnh sửa, cần bấm sửa lại checksum.
           - HỢP LỆ / SAI (RSA): File ký số RSA-2048 (chỉ kiểm tra, không sửa).
           - BỎ QUA        : Utility / OS RSA / bảng cấu hình / file không hỗ trợ.
           Bấm vào từng dòng để xem chi tiết địa chỉ offset và giá trị Cũ -> Mới
           ở khung nhật ký phía dưới.
   Bước 4: Tùy chọn lưu:
           - [x] Tự sao lưu file gốc (.bak) khi ghi đè (khuyên bật).
           - [ ] Lưu thành file mới (*_CS_OK) thay vì ghi đè file gốc.
   Bước 5: Bấm "Sửa Checksum & Lưu". Công cụ ghi file tạm -> xác minh lại lần 2
           (cả file lẻ lẫn từng mục trong .zip) -> sao lưu .bak -> ghi nguyên tử
           thay thế file đích và báo "ĐÃ SỬA (OK)".

--------------------------------------------------------------------------------
4. GIẢI NÉN & ĐÓNG GÓI FILE ECM E80/E84 NÉN DPS (vd: 25202941, 25201740, 12691910)
--------------------------------------------------------------------------------
   Dùng khi chỉnh sửa map/thông số bằng WinOLS, 010 Editor, HxD:
   - Bước 1: Bấm "Giải nén E80/E84" -> chọn file nén DPS -> lưu ra file .raw.
   - Bước 2: Chỉnh sửa file .raw bằng trình sửa Hex / WinOLS.
   - Bước 3: Bấm "Nén + CS E80/E84" -> chọn file .raw vừa sửa -> công cụ tự tính
             lại đầy đủ Safety Block (nếu có) + CS1 + CS2, nén lại đúng 1 lớp
             E84 RLE, chạy kiểm tra round-trip và lưu thành file nạp thẳng DPS.
   - Cảnh báo: nếu Part Number chưa có hồ sơ Safety Block đã xác minh, tool chỉ
     tính CS1 + CS2 và hiện cảnh báo rõ.

--------------------------------------------------------------------------------
5. TRA CỨU & BẬT/TẮT MÃ LỖI DTC TRỰC TIẾP (NÚT "Tra cứu DTC")
--------------------------------------------------------------------------------
   Hỗ trợ đầy đủ ACDelco E38 / E67 (PowerPC Book-E 32-bit), E80, E84, E98 và E88
   (cả bản 5-segment 0x8405 lẫn 6-segment 0x8506 như 19MY K34 và Full Flash 3-6MB),
   tự động đối chiếu lệnh máy lbzx chuẩn xác & chặn đúng cuối bảng OBD (không lẫn rác).

   Cách dùng:
   - Bước 1: Kéo thả gói ECM .zip đầy đủ (hoặc nạp cả file OS + Calibration) vào
             cửa sổ chính, sau đó bấm nút "Tra cứu DTC".
   - Bước 2: Nhập mã cần tìm (vd: P0420 hoặc P0135,P0420,U0122 hoặc nhập "all"
             để liệt kê toàn bộ bảng DTC) rồi bấm "Tìm DTC".
   - Bước 3: Bật/Tắt DTC trực tiếp ngay trên bảng:
             * Bấm thẳng vào cột "Status (ON / OFF)" của dòng muốn đổi để chọn:
               - TẮT - OFF (0x00)
               - BẬT - ON Type 5 (0x05) / Type 6 (0x06) / Type 3 (0x03) / Type 1 (0x01)
               - BẬT - Gốc (0xXX) (giữ lại đúng byte zin nếu mã dùng giá trị khác)
             * Hoặc chọn nhiều dòng cùng lúc rồi bấm "Tắt chọn (OFF)" / "Bật chọn (ON)".
             * Có thể tìm tiếp mã khác: các sửa đổi trước được giữ nguyên trong
               danh sách chờ (dòng đổi màu vàng cam, hiện bộ đếm "Đang chờ lưu").
             * Bấm "Hoàn tác" nếu muốn hủy toàn bộ sửa đổi chưa lưu.
   - Bước 4: Bấm "Lưu & Checksum (N)" (ghi cập nhật trực tiếp vào file/ZIP kèm
             sao lưu .bak) hoặc "Lưu file mới..." (xuất ra *_DTC_MOD.zip mới).
             Tool tự động giải nén RLE -> sửa byte DTC -> tính lại toàn bộ
             Checksum -> nén lại -> kiểm tra hậu ghi và làm mới bảng chính.

   Lưu ý quan trọng về địa chỉ Offset & nút "Xuất .raw":
   - Cột "Unpacked (.raw) Off" là địa chỉ trong file .raw ĐÃ GIẢI NÉN RLE. Nếu
     mở trực tiếp file .fzl / .bin đang nén trong 010 Editor / HxD sẽ KHÔNG khớp
     byte. Hãy bấm nút "Xuất .raw" ngay trong cửa sổ DTC để xuất file giải nén
     ra đối chiếu chuẩn 1:1.
   - Các file calibration có chữ ký RSA-2048 (0301, vd E88) tự động khóa chỉ đọc
     [RSA] ở cột Status để bảo vệ hộp (vẫn dùng được "Xuất .raw" để nghiên cứu).

--------------------------------------------------------------------------------
5B. TÌM KIẾM & THAY ĐỔI GIỚI HẠN VÒNG TUA MÁY (NÚT "Giới hạn RPM")
--------------------------------------------------------------------------------
   Hỗ trợ tự động tìm kiếm và chỉnh sửa bảng giới hạn vòng tua máy chuẩn GM
   ACDelco EOSC (Engine Overspeed Control, hệ số u16 BE / 8.0 RPM đã xác minh
   trực tiếp từ A2L GM chính hãng) trên các dòng ECM:
   - EOSC-13 (0x8506 / 0x8607): ACDelco E39 (đời mới) / E78 / E80 / E83 / E84 / E92 / E98
     và Full Flash 3-6MB (hỗ trợ cả file RAW, GZip, E84 RLE và FFFF_0001 LZMA1).
   - EOSC-11 (0x8506): ACDelco E39 đời đầu 2010..2012 (11 số G1..G6 + EVT1/2 + N/R/P,
     bảng trần 17x17 + 1x17 Dầu + 1x17 Nước và ExtremeHyst Hi/Lo @ +0x2FE).
   - EOSC-9 (0x8506): ACDelco E38 / E67 (PowerPC Book-E).
   - E88 / Global-B ký RSA-2048 (0301): tự động nhận diện và hiển thị chỉ đọc
     [RSA] để bảo vệ hộp.

   Cách dùng:
   - Bước 1: Kéo thả gói ECM .zip / file 0x8506 / Full Flash vào cửa sổ chính
             rồi bấm nút "Giới hạn RPM" (hoặc bấm "Mở File / ZIP..." ngay trong
             cửa sổ Giới hạn RPM).
   - Bước 2: Xem các thông số đã tìm thấy kèm offset bản bung:
             * Gear 1..8 / EVT1 / EVT2 (vòng tua chạy), Neutral (N), Park (P),
               Reverse (R).
             * Cắt nhiên liệu cứng Hard Fuel Cut (KeEOSC_n_RPM_EngExtremeHystHi/Lo).
             * Bảng trần theo nhiệt độ nước làm mát & dầu động cơ (17x17 & 3x17).
   - Bước 3: Nhập nhanh "Vòng tua Chạy (Drive)", "Đỗ / Mo (P / N)", "Số lùi (R)"
             rồi bấm "Áp dụng nhanh", HOẶC sửa trực tiếp từng dòng ở cột "Mới".
             Khuyên giữ bật 2 tùy chọn đồng bộ (ExtremeHyst Hi/Lo và bảng trần
             Nhiệt độ Nước/Dầu) để vòng tua mới không bị các bảng phụ kìm lại.
   - Bước 4: Bấm "Lưu & Checksum" hoặc "Lưu file mới..." (*_RPM_MOD). Tool tự
             bung -> cập nhật byte u16BE -> tính lại toàn bộ Checksum (SB + CS1
             + CS2) -> nén lại -> kiểm tra hậu ghi.

--------------------------------------------------------------------------------
5C. ĐIỀU CHỈNH QUẠT KÉT NƯỚC — THỜI GIAN CHẠY & NHIỆT ĐỘ NƯỚC (NÚT "Quạt két nước")
--------------------------------------------------------------------------------
   Hỗ trợ tự động dò tìm & điều chỉnh chuẩn GM ACDelco FANC / THMC (đã xác minh
   trực tiếp từ A2L GM chính hãng) trên segment 0x8102 & Full Flash 3-6MB của
   các dòng ECM E38/E67, E39, E78, E80, E83, E84, E92, E98:
   - Thẻ ① Thời gian chạy quạt theo Nhiệt độ nước (Afterrun — FANC-V1/V2/E39):
     * Thời gian chạy tối đa (KeFANC_t_AftRunTimeMax) & 5 mức thời gian chạy
       (KaFANC_t_AfterRunTime[0..4], đơn vị giây, độ phân giải 0.05s).
     * Ngưỡng nhiệt độ nước mát bật quạt & duy trì/ngắt quạt cho cả 2 chế độ
       Thường và Tốc độ cao (KeFANC_T_AftRunStartHi, KaFANC_T_AftRunContTemp,
       KeFANC_T_AftRunHiStartHi, KaFANC_T_AftRunHiContTemp — độ C).
     * Công suất % quạt chạy tiếp (KeFANC_Pct_AftRunFan / Hi).
   - Thẻ ② Tốc độ Quạt (%) theo Nhiệt độ Nước mát khi nổ máy:
     * Chỉnh trục nhiệt độ nước mát 17 điểm (°C — có nút dịch nhanh cả trục,
       vd -5°C để quạt bật sớm hơn) và % công suất quạt (THMC 3×17 trên
       E78/E80/E84/E92/E98 & FANC 17 điểm trên E38/E39).
   - Bấm "Lưu & Checksum" hoặc "Lưu file mới..." (*_FAN_MOD) để tự bung -> ghi
     thông số -> tính lại Checksum -> đóng gói lại & xác minh hậu ghi.

--------------------------------------------------------------------------------
5D. TẮT / BẬT CHỨC NĂNG AUTO START-STOP (A) (NÚT "Tắt Start-Stop (A)")
--------------------------------------------------------------------------------
   Hỗ trợ tự động dò tìm & vô hiệu hóa sạch chức năng Auto Start-Stop (A) theo
   chuẩn khối GM ACDelco ASSR (Auto Stop Start Request — đã xác minh từ A2L GM
   chính hãng) trên segment 0x8506 & Full Flash 3-6MB của các dòng ECM E39A,
   E78, E80, E83, E84, E92, E98 (RAW / GZip / E84_RLE / FFFF_0001 LZMA1):
   - Cơ chế an toàn 100% (KHÔNG báo lỗi DTC, KHÔNG đèn Check, KHÔNG lỗi nút (A)):
     * Nâng ngưỡng điện áp ắc quy 12V tối thiểu cho phép Auto Stop
       (KeASSR_U_AStop12VBatVoltMin) và ngưỡng dự báo đề máy SOF
       (KeASSR_U_AStop12VBatSOFMin) từ ~12.0V / 7.6V lên 20.0V (lớn hơn điện áp
       máy phát ~14.5V) để ECU tự ức chế tắt máy tạm thời tại đèn đỏ.
     * Tùy chọn ức chế kép kèm ngưỡng nhiệt độ ngoài trời tối thiểu
       (KeASSR_T_AStopAmbTempMin = 90°C) trên các hộp E80 / E98 / E78 có hỗ trợ.
   - Bấm "TẮT Auto Start-Stop (A) — An toàn (20V)" hoặc "Bật lại Zin (ON)", sau
     đó bấm "Lưu & Tính lại Checksum" hoặc "Lưu thành file mới..." (*_StartStopOff)
     để tự tính lại toàn bộ SB0..SB2 + CS1 + CS2, đóng gói lại & xác minh hậu ghi.
   - Tự động chặn sửa các file ký số RSA-2048 (0301) ở chế độ chỉ đọc.

--------------------------------------------------------------------------------
6. SOI & XÁC THỰC CHỮ KÝ 864B GM RSA-2048 3 LỚP (NÚT "Soi 864B RSA")
--------------------------------------------------------------------------------
   Phân tích chi tiết cấu trúc khối chữ ký GM 0301 (864B / 876B / 880B) hỗ trợ
   tự động giải nén GZip và 04020000+LZMA1:
   - Mục ① Nạp file: kéo thả hoặc chọn 1 file gộp hoàn chỉnh; HOẶC dùng Chế độ
     Tách bằng cách chọn khối chữ ký 864B ở dòng 1 và file Payload .bin ở dòng 2.
   - Mục ② Root Public Key (tùy chọn, để kiểm Lớp 3): nạp Root Public Key của hộp
     ECU (hỗ trợ cả 4 định dạng: PEM / Modulus HEX / Raw 256B / HexView-TLV) hoặc
     bấm "Tự động nạp" để tự quét file root key trong cùng thư mục.
   - Bấm "▶ Kiểm tra chữ ký" để xác thực toàn phần:
     * Lớp 0: Inner Payload Checksum u16BE (nếu là UDB).
     * Lớp 1: Payload SHA-256 (32B) đối chiếu phần thân dữ liệu.
     * Lớp 2: File Signature RSA-2048 (256B) xác thực bằng Leaf Key nhúng.
     * Lớp 3: Root Signature RSA-2048 (256B) xác thực Leaf Key với Root Key hộp.
     * Tự động chẩn đoán nguyên nhân lỗi (vd: đã sửa payload & tính lại SHA-256
       nhưng chưa ký lại File Signature) và in bản đồ chú thích từng vùng byte.
   - Công cụ tiện ích 1 bấm:
     * "Copy HEX": chọn nhanh vùng cần sao chép (SHA-256, Leaf PubKey 256B,
       Root Sig 256B, File Sig 256B, hoặc toàn bộ khối Header 864B).
     * "Xuất Leaf Key": lưu Leaf Public Key ra .pem / .hex / .bin.
     * "PEM ↔ HEX": chuyển đổi qua lại giữa PEM chuẩn và chuỗi Modulus HEX 256B.
     * "Tự ký (Hộp Unlock)...": CHỈ dành cho hộp ECU đã unlock / thay Root Key
       trong Bootloader (có cảnh báo đỏ; hộp zin sẽ từ chối file tự ký).

--------------------------------------------------------------------------------
7. TÍNH SEED-KEY GM 2-BYTE OFFLINE (NÚT "Seed-Key GM")
--------------------------------------------------------------------------------
   - Nhập Seed 2-byte dạng Hex (1..4 ký tự, vd: 1A2B).
   - Chọn bảng thuật toán: Bảng 0 (0x03xx GMLAN/Global-A), Bảng 1 (0x04xx/0x13xx),
     Bảng 2 (0x00xx Class-2) hoặc "Cả 3 bảng".
   - Nhập Algo ID (00..FF, số thập phân 0..255, mã 4 hex như 0355, hoặc bấm
     "Hiện 256 Algo" để tra toàn bộ). Bấm "Sao chép Key" để copy kết quả.
   - Lưu ý: Hỗ trợ đầy đủ 768 thuật toán 2-byte khớp 100% dllsecurity.dll.
     Seed 5-byte (Global-B / VIP) dùng khóa MAC máy chủ GM nên không tính offline.

--------------------------------------------------------------------------------
7B. ĐỌC MÃ PIN & CHẨN ĐOÁN OBD J2534 / FILE DUMP (NÚT "Đọc PIN / OBD")
--------------------------------------------------------------------------------
   Gồm 2 thẻ tách biệt:
   - Thẻ 1 — OBD-II Trực tiếp (J2534 PassThru):
     * Tự động phát hiện mọi cáp J2534 đã cài trên máy (Bosch MDI, Scanmatik SM2
       USB, Autel MaxiFlash VCI/JVCI/VCMI, Mongoose, Tactrix...). Bấm "Test Driver"
       để kiểm tra nạp DLL 32-bit.
     * Chọn 1 trong 16 hộp mục tiêu (BCM K9 0x40 Algo EA, ECM K20 0x11 Algo 8F,
       TCM K71, IPC P16 0x60 Algo 37/5F/D6/EE, EPS K43 Algo 38, EBCM K17, SDM K36,
       Radio A11, HMI 2.5 K74, HVAC K33, Park Assist K41 0xBB Algo 00, FSCM K27,
       HV Battery K177, TDM/Immo K114B, CGM K56) hoặc bấm "Quét hộp ECU" để quét tự
       động toàn xe (GMLAN 0x101 1A B0 + UDS 0x7DF + HV Wakeup 0x100 trên SW-CAN).
     * "▶ Đọc VIN/Seed": chỉ đọc điện áp ắc-quy, VIN (1A 90 / 22 F1 90 / 09 02),
       Part Number, MEC và Seed 2-byte/5-byte (không ghi vào xe).
     * "Mở 0x27 & PIN": hỗ trợ mở khóa bằng thuật toán 2-byte tích hợp (tự điền
       Algo từ XML GM chuẩn) hoặc Key 2B/5B nhập tay, dừng ngay nếu hộp báo sai Key
       để tránh khóa 10 phút; tùy chọn quét bộ nhớ chỉ đọc 0x23 dò mã PIN 4 số.
     * "Đọc DTC (OBD)" & "Xóa DTC": đọc mã lỗi trực tiếp từ hộp qua UDS 0x19 02 FF,
       GMLAN 0xA9 81 (lắng nghe CAN 0x5E8) và OBD-II 0x03/0x07; xóa lỗi UDS 0x14 /
       GMLAN 0x04 kèm hộp thoại xác nhận an toàn.
   - Thẻ 2 — Đọc PIN & VIN từ File Dump EEPROM / D-Flash (100% Offline):
     * Kéo thả hoặc chọn file Dump EEPROM/Flash:
       + ECM ACDelco E84 / E80 / E78 / E83 (128KB/64KB/Full Flash): xác thực
         2 bank (+0x00504 & +0x10504) khớp tuyệt đối kèm VIN (+0x004B0).
       + BCM Continental/Bosch Global-A 24C32/95320 (HTMIKRON 64B blocks): giải mã
         chính xác PIN @ +0x00A7 (gồm cả BCM mới/virgin) & VIN @ +0x01E8.
       + BCM / IPC Global-A khác (24C16, 24C32, 95160, 95320, 24C64, D-Flash): tự dò
         chuỗi PIN 4 số ASCII song bản (mirror) và dạng đảo bit XOR 0xFF.

--------------------------------------------------------------------------------
8. CẬP NHẬT TỰ ĐỘNG OTA (NÚT "Cập nhật OTA")
--------------------------------------------------------------------------------
   - Mỗi lần mở ứng dụng, phần mềm tự động kiểm tra ngầm xem có phiên bản mới
     hay không. Nếu đã mới nhất hoặc không có mạng, phần mềm chạy im lặng không
     làm phiền.
   - Khi có bản mới (hoặc khi người dùng chủ động bấm nút "Cập nhật OTA"):
     * Hiển thị hộp thoại phiên bản mới, dung lượng, danh sách tính năng mới
       và 3 lựa chọn: "Cập nhật ngay" / "Để sau" / "Bỏ qua bản này".
     * Khi chọn "Cập nhật ngay", công cụ tải bản mới, tự xác thực SHA-256 và
       header PE (MZ), tạo bản dự phòng .exe.old tự hồi phục nếu lỗi, rồi tự
       cập nhật và khởi động lại vào phiên bản mới.
   - Không cần file cấu hình đi kèm — chỉ cần giữ/gửi đúng 1 file .exe duy nhất.

--------------------------------------------------------------------------------
9. SỬ DỤNG QUA DÒNG LỆNH (CLI — CHO KỸ THUẬT VIÊN / SCRIPT)
--------------------------------------------------------------------------------
   - Kiểm tra checksum (chỉ đọc, không sửa):
       GM_DPS_ChecksumTool.exe --verify [--mode=auto|ecm|fullflash|bcm|ipc|gmle] "file" "goi.zip"
   - Sửa checksum (ghi nguyên tử + kiểm tra hậu ghi + tạo .bak trừ khi --no-backup):
       GM_DPS_ChecksumTool.exe --fix [--no-backup] [--mode=auto|ecm|fullflash|bcm|ipc|gmle] "file" "goi.zip"
   - Kiểm tra & Kích hoạt tính năng xe (Vehicle Features):
       GM_DPS_ChecksumTool.exe --features-kb
       GM_DPS_ChecksumTool.exe --features "goi_bcm_hoac_ecm.zip"
       GM_DPS_ChecksumTool.exe --feature-apply=hmi25-vim-lockout,hmi25-vim-speed [--revert] [--no-backup] "goi_hmi.zip"
   - Tra cứu vị trí mã lỗi DTC:
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "goi_ecm.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "goi_ecm.zip"
   - Bật/Tắt DTC & tự động tính lại checksum + nén lại:
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,U0122:05 [--no-backup] "goi_e80_e84.zip"
       (hỗ trợ :OFF / :ON hoặc byte hex bất kỳ như :00, :05, :06; chặn file RSA)
   - Tìm kiếm & Thay đổi Giới hạn Vòng tua máy (RPM Limiter — EOSC):
       GM_DPS_ChecksumTool.exe --rpm "goi_ecm.zip" "Flash-5740-Ori.bin"
       GM_DPS_ChecksumTool.exe --rpm-set=drive=7000,pn=5000,rev=5000,sync=1 [--no-backup] "goi_ecm.zip"
   - Điều chỉnh Quạt két nước (FANC / THMC):
       GM_DPS_ChecksumTool.exe --fan "goi_ecm.zip" "Flash-5740-Ori.bin"
       GM_DPS_ChecksumTool.exe --fan-set=time=180,temp_on=98,temp_cont=94,shift_c=-5 [--no-backup] "goi_ecm.zip"
   - Kiểm tra & Tắt/Bật Auto Start-Stop (A) (GM ACDelco ASSR):
       GM_DPS_ChecksumTool.exe --startstop "goi_ecm.zip" "Flash-5740-Ori.bin"
       GM_DPS_ChecksumTool.exe --startstop-set=off [--no-backup] "goi_ecm.zip"
       GM_DPS_ChecksumTool.exe --startstop-set=off,volt=20,temp=1 [--no-backup] "goi_ecm.zip"
       GM_DPS_ChecksumTool.exe --startstop-set=on [--no-backup] "goi_ecm.zip"
   - Xác thực chữ ký 864B RSA-2048 3 lớp:
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "file_hoac_goi.zip"
   - Tính Seed-Key GM 2-byte:
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - Đọc mã PIN & VIN offline từ file Dump EEPROM/Flash:
       GM_DPS_ChecksumTool.exe --pin "EEPROM-5740.bin" "bcm_24c16.bin"
   - Liệt kê & kiểm tra các driver cáp OBD J2534 đã cài trên máy:
       GM_DPS_ChecksumTool.exe --obd-list
   - Kiểm tra cập nhật OTA qua CLI:
       GM_DPS_ChecksumTool.exe --ota-check="duong_dan_hoac_url_manifest" [--ota-verify-pkg]
   - Xem trợ giúp:
       GM_DPS_ChecksumTool.exe --help

   Mã thoát (Exit Code):
     0 = Hợp lệ / đã bỏ qua an toàn / thực thi thành công.
     1 = Lỗi cú pháp, lỗi đọc/ghi/giải nén, chặn file RSA, thiếu file hoặc lỗi OTA.
     2 = Vẫn còn file sai checksum hoặc sai chữ ký RSA.
   Lưu ý: Vì là ứng dụng Windows (WinExe), khi gọi trong cmd/script muốn chờ mã
   thoát hãy dùng:  start /wait "" GM_DPS_ChecksumTool.exe --verify "file"
   hoặc chuyển hướng đầu ra (> ket_qua.txt).

--------------------------------------------------------------------------------
10. LƯU Ý AN TOÀN
--------------------------------------------------------------------------------
   - Luôn lưu giữ bản sao gốc (.bak hoặc gói DPS nguyên bản) trước khi nạp xe.
   - Không cố sửa đổi file ECM OS/Boot hoặc container 0301 ký RSA-2048 khi hộp
     chưa unlock Bootloader; công cụ đã tự động bảo vệ các file này.
   - Checksum hợp lệ chỉ đảm bảo hộp chấp nhận file về mặt kiểm tra toàn vẹn,
     không thay thế việc kiểm thử an toàn calibration trên xe thực tế.


================================================================================
[2] ENGLISH — COMPLETE USER GUIDE
================================================================================

1. OVERVIEW
   GM DPS Checksum Tool v2.7.0 (Copyright © NTK's) is a standalone single-file
   Windows utility (.NET Framework 4.5+, built as x86 to load all 32-bit SAE
   J2534 PassThru drivers natively on both 32-bit and 64-bit Windows):
   - Automatic checksum verification & recalculation for ECM (E37..E98 + Full Flash
     + Delphi MR140/HV240), TCM (T43/T76/T87), FSCM (OS 0x200 & Cal 3), BCM,
     IPC/HVAC/K41, and GM Global-A Little-Endian modules (HMI 2.5, IPC P16, ARM).
   - Vehicle Feature Activator & Offset Knowledge Base (verified GM real-file
     rules across HMI 2.5 VIM, Astra J FogLight, Malibu BCM, plus RSA-2048
     read-only reference for Astra K A11 UVC): unpacks -> patches exact bytes ->
     recalculates checksums -> repacks & verifies!
   - E84 RLE (FF..00) & FFFF_0001 LZMA1 (FF..01, 4 KB dict) unpacking & repacking.
   - Interactive DTC Locator & Switch Editor (E80 / E84 / E88 / E98 — RAW, RLE,
     FFFF_0001 LZMA1, and Full Flash) with automatic checksum recalculation & repack.
   - Live OBD-II PIN & Diagnostic Reader via SAE J2534 PassThru (Bosch MDI,
     Scanmatik SM2, Autel MaxiFlash) PLUS 100% offline EEPROM / D-Flash PIN reader.
   - 864B GM 0301 3-Layer RSA-2048 Signature Verifier & Inspector (Global-A & Global-B).
   - Offline GM 2-byte Seed-Key calculator (768 dllsecurity.dll algorithms).
   - Quiet SHA-256-verified Auto-OTA updater.

   UI supports 3 languages (Tiếng Việt / English / 简体中文), switchable anytime
   at the top-right corner (saved in Windows Registry).

--------------------------------------------------------------------------------
2. SUPPORTED MODULES & ALGORITHMS
--------------------------------------------------------------------------------
   - ACDelco ECM & TCM (E37 / E38 / E39 / E40 / E67 / E78 / E80 / E83 / E84 / E92 / E98 / Bolt EV / T43 / T76 / T87 — Calibration & 3-6MB Full Flash):
     + Unpacks & re-packs both GM DPS compression formats: E84 RLE (FF..00) and FFFF_0001 LZMA1 Alone (FF..01, 4 KB dict).
     + Auto-detects CS1 offset per generation: +0x20 (E78..E98/T87), +0x1E (E37/E38/E67/E40), +0x1D (A108), +0x1C (TCM T43/T76 & P12).
     + Full Flash dump support (3MB E78/E83, 4MB E80, 6MB E84), FSCM Cal 3 partial-range CS1 (0x02..0x100), read-only OS header-copy verification (0x80 0x2007 Slave OS E38/E39, 0x100 T43/T76, 0x200 FSCM, 0x800 E39/E78..E98), and Delphi MR140/HV240 256KB zero-sum verification.
     + Read-only identification for Bosch ME17/EDC17/MED17, Delphi MT80.1, Simtec 76.1, Hitachi/Jatco CVT TCM, B218L Radar, K177 HV Battery, and K17 EBCM ABS.
     + Level-2 Safety Monitor Blocks: 37 verified pinned profiles (0x8506 & 0x8304 SB3 across E39..E98, E88 & Bolt EV, including E39 12648987 [2012 SRX LFX] & 12646229) plus dynamic auto-detection for 0x8506 (3-block & 1-block) and 0x8304 (SB3).

   - ACDelco E88 & Global-B GB_BCM (04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2):
     + Supports dynamic multi-segment 0301 headers (delta 0, 12..132; pad 0/4/8B) with 4-layer read-only verification (CS1, CS2, SHA-256, RSA-2048).

   - GM Global-A BCM (raw & GZip): +0x0000 16-bit Big-Endian 1's complement (~sum).
   - GM UDB IPC / HVAC (K33) / Park Assist (K41): +0x0000 16-bit Big-Endian 2's complement (-sum).
   - GM Global-A Little-Endian (HMI 2.5 MyLink, IPC P16 RH850, ARM modules): +0x0000 16-bit Little-Endian 2's complement (-sum, supporting both odd & even lengths).
   - GM 0301 RSA-Signed Containers (GB_BCM / IPC_C4B / I35L / I3L / LOWRADIO / BYOM2 / EPS_NXT / EPS_TRW...): 3-4 layer read-only verification.

   - GM Config/Record Tables (ZX / AB / AC / AD / AA / BA / FA / GA...):
     + Identifies Part Number, tag, and record count and skips safely (no checksum).

   - "Auto Detect" Mode:
     + Never guesses unknown formats; safely skips DPS Utility, .tbl, .xml, .cfg,
       .cfx, .txt, .bak, Windows PE DLL/EXE, and nested ZIPs.
     + Opens GM DPS .zip archives directly (tolerating non-standard EOCD headers).

--------------------------------------------------------------------------------
3. VERIFYING & FIXING CHECKSUMS (MAIN GUI)
--------------------------------------------------------------------------------
   Step 1: Run GM_DPS_ChecksumTool.exe and keep "ECU Mode" on "Auto Detect".
   Step 2: Drag & drop files, folders, or GM DPS (.zip) archives onto the window
           (or use "Add Files...", "Add Folder...", "Open DPS (.zip)").
   Step 3: Review "Status":
           - VALID (OK)  : Checksum is valid and ready for GM DPS.
           - INVALID     : Modified file needing checksum recalculation.
           - VALID/BAD (RSA): RSA-2048 signed (verify-only, untouched on Fix).
           - SKIPPED     : Utility / RSA OS / config table / unsupported format.
           Click any row to inspect exact offsets and Old -> Expected hex below.
   Step 4: Choose save options:
           - [x] Auto backup original (.bak) when overwriting (recommended).
           - [ ] Save as new file (*_CS_OK) instead of overwriting.
   Step 5: Click "Fix & Save". The tool writes a temp file, runs post-write
           verification (standalone and per-entry inside .zip), backs up .bak,
           and atomically replaces the target.

--------------------------------------------------------------------------------
4. UNPACKING & REPACKING E80/E84 DPS FILES (e.g., 25202941, 25201740, 12691910)
--------------------------------------------------------------------------------
   - Click "Unpack E80/E84" -> pick the DPS-compressed file -> save as .raw.
   - Edit the .raw binary in WinOLS / 010 Editor / HxD.
   - Click "Pack + CS E80/E84" -> pick your edited .raw -> recalculates Safety
     Blocks (if applicable) + CS1 + CS2, compresses back to single-layer E84 RLE,
     verifies round-trip integrity, and saves a DPS-ready calibration.

--------------------------------------------------------------------------------
5. INTERACTIVE DTC LOCATOR & SWITCH EDITOR ("Find DTC")
--------------------------------------------------------------------------------
   Supports ACDelco E38/E67/E39 (PowerPC Book-E), E80, E84, E98, Full Flash, and E88
   (both 5-segment 0x8405 and 6-segment 0x8506 layouts) with disassembly-exact lbzx
   offset resolution and monotonic OBD table boundary detection.

   Steps:
   - Step 1: Load the full ECM .zip (or both OS + Calibration files) into the
             main window, then click "Find DTC".
   - Step 2: Enter code(s) (e.g., P0420 or P0135,P0420,U0122 or "all") and click "Search".
   - Step 3: Toggle DTC switches right inside the grid:
             * Click the "Status (ON / OFF)" cell to pick:
               - OFF - Disabled (0x00)
               - ON - Type 5 (0x05) / Type 6 (0x06) / Type 3 (0x03) / Type 1 (0x01)
               - ON - Stock (0xXX) (preserves non-standard OEM reporting bytes)
             * Or select multiple rows and click "Disable Sel" / "Enable Sel".
             * Pending changes persist across searches (highlighted in amber with
               a live counter); click "Reset" to discard unsaved edits.
   - Step 4: Click "Save & Fix CS (N)" (updates file/ZIP with optional .bak) or
             "Save As..." (writes a new *_DTC_MOD.zip). The tool automatically
             unpacks RLE, applies edits, recalculates checksums, repacks, and
             re-verifies integrity.

   Important notes on Offsets & "Export .raw":
   - "Unpacked (.raw) Off" refers to the DECOMPRESSED binary. Opening a packed
     .fzl/.bin directly in 010 Editor / HxD will NOT match those bytes. Click
     "Export .raw" inside the DTC window to dump the unpacked file for 1:1 inspection.
   - RSA-2048 signed calibrations (0301, e.g. E88) are locked read-only [RSA] in
     the Status column to protect the ECU ("Export .raw" remains available).

--------------------------------------------------------------------------------
5B. ENGINE RPM LIMITER FINDER & EDITOR ("RPM Limiter")
--------------------------------------------------------------------------------
   Automatically locates and edits GM ACDelco EOSC (Engine Overspeed Control,
   u16 BE / 8.0 RPM verified against official GM A2L) rev limiter tables across:
   - EOSC-13 (0x8506 / 0x8607): E39 (late) / E78 / E80 / E83 / E84 / E92 / E98 and
     3-6MB Full Flash (RAW, GZip, E84 RLE, and FFFF_0001 LZMA1).
   - EOSC-11 (0x8506): Early ACDelco E39 (2010..2012, 11 gear slots + 17x17/1x17/1x17
     ceiling maps + ExtremeHyst Hi/Lo @ +0x2FE).
   - EOSC-9 (0x8506): E38 / E67 (PowerPC Book-E).
   - RSA-2048 signed E88 / Global-B (0301): detected read-only [RSA] for safety.
   - Quick-set Drive, Park/Neutral, and Reverse RPM or edit individual gears &
     Hard Fuel Cut (ExtremeHyst Hi/Lo) in the grid, with automatic sync of
     Coolant/Oil Temp ceiling maps (17x17 / 3x17) + full checksum & repack.

--------------------------------------------------------------------------------
5C. COOLING FAN CONTROL — RUNTIME & COOLANT TEMP ("Cooling Fan")
--------------------------------------------------------------------------------
   Locates and edits GM ACDelco FANC / THMC cooling fan calibrations (verified
   against official GM A2L) in segment 0x8102 & 3-6MB Full Flash across E38/E67,
   E39, E78, E80, E83, E84, E92, and E98:
   - Tab ① Afterrun Fan Runtime & Coolant Temp: adjust max runtime, 5-stage run
     times (seconds), Normal/High start & continue coolant temperatures (°C),
     and afterrun fan duty (%).
   - Tab ② Engine-Running Coolant Temp -> Fan Duty %: shift the 17-point coolant
     temperature axis (°C) and edit fan duty % across THMC 3×17 & FANC 17-pt.
   - Atomic save with automatic checksum recalculation, repack & verification.

--------------------------------------------------------------------------------
5D. AUTO START-STOP (A) DISABLE / RESTORE ("Auto Start-Stop")
--------------------------------------------------------------------------------
   Locates and cleanly disables GM ACDelco ASSR (Auto Stop Start Request)
   calibrations (verified from official GM A2L) in segment 0x8506 & 3-6MB Full
   Flash across E39A, E78, E80, E83, E84, E92, and E98:
   - 100% Safe Industry-Standard Inhibit (ZERO DTC, ZERO CEL, ZERO (A) fault):
     raises KeASSR_U_AStop12VBatVoltMin & KeASSR_U_AStop12VBatSOFMin from stock
     (~12.0V / 7.6V) to 20.0V (above alternator output) so ECM cleanly inhibits
     Auto-Stop. Optional dual-inhibit with KeASSR_T_AStopAmbTempMin = 90°C on
     E80/E98/E78.
   - 1-click Disable (20V) / Restore Stock (12.0V) with atomic save, automatic
     SB0..SB2 + CS1 + CS2 checksum recalculation, repack & post-write verify.
   - Blocks modifications on RSA-2048 signed (0301) files (read-only).

--------------------------------------------------------------------------------
6. 864B GM 0301 3-LAYER RSA-2048 VERIFIER ("864B RSA")
--------------------------------------------------------------------------------
   Inspects and verifies GM 0301 signature blocks (864B / 876B / 880B), with
   automatic GZip and 04020000+LZMA1 unwrapping:
   - Section ① Load File: full combined file OR Split Mode (864B signature block
     in line 1 + separate Payload .bin in line 2). Drag & drop supported.
   - Section ② ECU Root Public Key (optional, Layer 3): accepts PEM, Modulus HEX,
     Raw 256B, or HexView-TLV; click "Auto-Load" to scan the current folder.
   - Click "▶ Verify Signature" to verify:
     * Layer 0: Inner UDB u16BE checksum (when present).
     * Layer 1: Payload SHA-256 (32B).
     * Layer 2: File Signature RSA-2048 (256B, embedded Leaf Public Key).
     * Layer 3: Root Signature RSA-2048 (256B, verified against supplied Root Key).
     * Displays root-cause diagnosis (e.g., SHA-256 updated without re-signing)
       plus an annotated 6-region header byte map.
   - 1-Click Utilities:
     * "Copy HEX": copies pure HEX for SHA-256, Leaf PubKey, Root Sig, File Sig,
       or the full 864B Header.
     * "Export Leaf Key": exports the embedded Leaf Public Key (.pem/.hex/.bin).
     * "PEM ↔ HEX": converts between standard SPKI PEM and 256B Modulus HEX.
     * "Re-Sign (Unlocked)...": ONLY for ECUs with unlocked/patched bootloader
       Root Keys (red warning shown; stock ECUs reject custom-signed files).

--------------------------------------------------------------------------------
7. GM 2-BYTE SEED-KEY GENERATOR ("GM Seed-Key")
--------------------------------------------------------------------------------
   - Enter a 2-byte Hex Seed (e.g., 1A2B), pick Table 0 (0x03xx), Table 1
     (0x04xx/0x13xx), Table 2 (0x00xx), or All 3 Tables, and specify Algo ID
     (00..FF, 0..255, 4-hex spec like 0355, or click "List 256 Algos").
   - Bit-exact across all 768 GM dllsecurity.dll algorithms. 5-byte Global-B
     seeds require GM server MAC/passphrase and cannot be derived offline.

--------------------------------------------------------------------------------
7B. GM PIN CODE & LIVE OBD-II J2534 / DUMP READER ("PIN & OBD")
--------------------------------------------------------------------------------
   - Tab 1 — Live OBD-II (SAE J2534 PassThru):
     * Auto-detects installed J2534 adapters (Bosch MDI, Scanmatik SM2, Autel
       MaxiFlash VCI/JVCI/VCMI, Mongoose, Tactrix) with 1-click "Test DLL".
     * Supports HS-CAN (500 kbps) & SW-CAN (33.3 kbps J2534-2 with HV Wakeup 0x100)
       across 16 presets (BCM K9 Algo EA, ECM K20 Algo 8F, TCM K71, IPC P16 Algo
       37/5F/D6/EE, EPS K43 Algo 38, EBCM, SDM, Radio, HMI 2.5 K74, HVAC, Park
       Assist K41, FSCM K27, HV Battery K177, TDM/Immo, CGM) plus "Scan ECUs".
       Reads VBatt, VIN, Part Number, ECU Addr, MEC, 2B/5B Seed, optional 0x27
       unlock + read-only 0x23 memory PIN scan, plus Live "Read DTC" (UDS 0x19 02,
       GMLAN 0xA9 81 on CAN 0x5E8, OBD-II 0x03/0x07) and confirmed "Clear DTC".
   - Tab 2 — Offline EEPROM / D-Flash Dump PIN Reader:
     * Drag & drop ECM E84/E80/E78/E83 dumps (+0x504/+0x10504 & VIN+0x54),
       verified Continental/Bosch Global-A BCM 24C32/95320 HTMIKRON dumps
       (PIN @ +0x00A7, VIN @ +0x01E8), or generic Global-A BCM/IPC EEPROMs.

--------------------------------------------------------------------------------
8. SAFE AUTO-OTA UPDATER ("OTA Update")
--------------------------------------------------------------------------------
   - Quietly checks for a newer release in the background on every startup
     (stays completely silent when up to date or offline).
   - When a newer version exists (or when clicking "OTA Update"):
     * Shows the new version, package size, localized changelog, and 3 actions:
       "Update Now" / "Remind Later" / "Skip Version".
     * Enforces mandatory 64-char SHA-256 + Windows PE (MZ) verification, keeps
       a .exe.old rollback backup, swaps the executable, and relaunches cleanly.
   - Zero external config files needed — works from the single standalone .exe.

--------------------------------------------------------------------------------
9. COMMAND-LINE INTERFACE (CLI — FOR AUTOMATION / SCRIPTS)
--------------------------------------------------------------------------------
   - Verify checksums (read-only):
       GM_DPS_ChecksumTool.exe --verify [--mode=auto|ecm|fullflash|bcm|ipc|gmle] "file" "pkg.zip"
   - Fix checksums (atomic write + post-verify + .bak unless --no-backup):
       GM_DPS_ChecksumTool.exe --fix [--no-backup] [--mode=auto|ecm|fullflash|bcm|ipc|gmle] "file" "pkg.zip"
   - Scan / Apply / Revert Vehicle Features (+ Knowledge Base):
       GM_DPS_ChecksumTool.exe --features-kb
       GM_DPS_ChecksumTool.exe --features "bcm_or_ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --feature-apply=hmi25-vim-lockout,hmi25-vim-speed [--revert] [--no-backup] "hmi_pkg.zip"
   - Locate DTC switches:
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "ecm_pkg.zip"
   - Toggle DTC switches + auto-fix checksum & repack:
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,U0122:05 [--no-backup] "e80_e84.zip"
       (supports :OFF / :ON or any hex byte like :00, :05, :06; blocks RSA files)
   - Locate / Edit Engine RPM Limiter (GM ACDelco EOSC):
       GM_DPS_ChecksumTool.exe --rpm "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --rpm-set=drive=7000,pn=5000,rev=5000,sync=1 [--no-backup] "ecm_pkg.zip"
   - Locate / Edit Cooling Fan Runtime & Coolant Temp (GM ACDelco FANC/THMC):
       GM_DPS_ChecksumTool.exe --fan "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --fan-set=time=180,temp_on=98,temp_cont=94,shift_c=-5 [--no-backup] "ecm_pkg.zip"
   - Locate / Disable / Restore Auto Start-Stop (A) (GM ACDelco ASSR):
       GM_DPS_ChecksumTool.exe --startstop "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --startstop-set=off [--no-backup] "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --startstop-set=on [--no-backup] "ecm_pkg.zip"
   - Verify 864B 3-Layer RSA-2048 signatures:
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "file_or_pkg.zip"
   - Compute GM 2-byte Seed-Key:
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - Extract PIN & VIN offline from EEPROM/Flash dump(s):
       GM_DPS_ChecksumTool.exe --pin "EEPROM-5740.bin" "bcm_24c16.bin"
   - List & test installed 32-bit J2534 PassThru OBD adapters:
       GM_DPS_ChecksumTool.exe --obd-list
   - Check OTA manifest via CLI:
       GM_DPS_ChecksumTool.exe --ota-check="<url_or_path>" [--ota-verify-pkg]
   - Print help:
       GM_DPS_ChecksumTool.exe --help

   Exit codes:
     0 = All valid / safely skipped / completed successfully.
     1 = Usage error, I/O or decompression error, RSA write blocked, or OTA error.
     2 = Invalid checksum or RSA signature remains.
   Note: Because this is a WinExe app, use  start /wait "" GM_DPS_ChecksumTool.exe ...
   or redirect stdout (> out.txt) in batch scripts to wait for the exit code.

--------------------------------------------------------------------------------
10. SAFETY NOTES
--------------------------------------------------------------------------------
   - Always keep untouched original backups (.bak or original DPS .zip) before flashing.
   - Never force-modify RSA-signed ECM OS/Boot or 0301 files on locked stock ECUs.
   - A valid checksum guarantees integrity acceptance only, not on-vehicle safety.


================================================================================
[3] 简体中文 — 完整使用说明
================================================================================

1. 软件简介
   GM DPS 校验和工具 v2.7.0（版权所有 © NTK's）是一款单文件独立运行的 Windows
   工具（支持 Win10/11 内置 .NET Framework 4.5+，采用 x86 编译以原生直接加载
   全部 32 位 J2534 OBD 诊断盒驱动），涵盖 GM DPS 刷写包常用全套功能：
   - ECM (E37..E98/MR140 及 Full Flash) / TCM / FSCM / BCM / IPC / HVAC / K41 /
     小端模块 (HMI 2.5、P16 仪表、ARM) 校验和自动验证与修复。
   - 车辆功能激活与偏移知识库（内置实测验证规则：HMI 2.5 行车视频 VIM、雅特 J
     雾灯、迈锐宝 BCM 及雅特 K A11 UVC RSA 只读参考），一键自动解压、修改、
     重算校验和并打包校验（支持一键恢复原厂）。
   - E84 RLE (FF..00) 与 FFFF_0001 LZMA1 (FF..01, 4KB 字典) 一键解压与打包校验。
   - DTC 故障码定位与直接开关编辑（E80 / E84 / E88 / E98），自动重算校验和并打包。
   - OBD-II 实车读 PIN / VIN 诊断（支持 J2534: Bosch MDI、Scanmatik SM2、Autel VCI）
     以及 100% 离线芯片数据 EEPROM / D-Flash 读 PIN 码与 VIN。
   - GM 864B (0301) 三层 RSA-2048 验签与结构分析（全面兼容 Global-A 与 Global-B）。
   - GM 2 字节种子密钥离线计算器（完整 768 套 dllsecurity.dll 算法）。
   - 安全静默 OTA 在线自动检测与 SHA-256 强校验更新。

   右上角随时切换三语界面（Tiếng Việt / English / 简体中文），自动记忆设置。

--------------------------------------------------------------------------------
2. 支持的模块与算法
--------------------------------------------------------------------------------
   - ACDelco ECM 与 TCM（E37..E98 / Bolt EV / T43 / T76 / T87 标定与 3-6MB Full Flash）：
     + 自动解压与重新打包 E84 RLE（FF..00）及 FFFF_0001 LZMA1（FF..01, 4KB 字典）。
     + 自动识别各代 CS1 偏移：+0x20（E78..E98/T87）、+0x1E（E37/E38/E67/E40）、+0x1D（A108）、+0x1C（TCM T43/T76 & P12）。
     + 支持 3-6MB Full Flash 分段修复、FSCM Cal 3 (0x02..0x100) 校验、ACDelco OS（0x80 从核 0x2007 / 0x100 / 0x200 / 0x800 头部副本）及德尔福 MR140/HV240 256KB 零和校验。
     + 自动只读保护识别博世 ME17/EDC17/MED17、德尔福 MT80.1、西门子 Simtec 76.1、日立 CVT TCM、B218L 雷达、K177 电池包及 K17 EBCM。
     + 36 组已验证安全块内置配置（含 E39 12646229、0x8506 与 0x8304 SB3）+ 自动安全块检测。

   - ACDelco E88 与 Global-B GB_BCM（04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2）：
     + 支持多段 0301 容器（delta 0, 12..132; pad 0/4/8B），完整四层只读校验。

   - 通用 Global-A BCM（RAW/GZip）：+0x0000 16位大端反码（~sum）。
   - 通用 UDB IPC / HVAC (K33) / 泊车模块 (K41)：+0x0000 16位大端补码（-sum）。
   - 通用 Global-A 小端模块（HMI 2.5、P16 仪表 RH850、ARM 模块）：+0x0000 16位小端补码（支持奇偶字节长度）。
   - 通用 0301 RSA 签名容器（GB_BCM / IPC_C4B / I35L / I3L / LOWRADIO / BYOM2 / EPS_NXT / EPS_TRW 等）：三至四层只读校验。
   - 通用配置记录表（ZX / AB / AC / AD / AA / BA / FA / GA 等）：自动识别并安全跳过。
   - “自动识别”模式绝不盲猜；自动跳过 Utility、.tbl、.xml、.cfg、.bak、PE 可执行
     文件及嵌套 ZIP；兼容 GM DPS 常见的非标准 EOCD .zip 压缩包。

--------------------------------------------------------------------------------
3. 校验和验证与修复（主界面步骤）
--------------------------------------------------------------------------------
   第 1 步：运行 GM_DPS_ChecksumTool.exe，保持“ECU 模式”为“自动识别 (推荐)”。
   第 2 步：直接拖入单文件、文件夹或 GM DPS (.zip) 刷写包（或点上方添加按钮）。
   第 3 步：查看“状态”列：
            - 校验通过 (OK)：校验和正确，可直接导入 GM DPS 刷写。
            - 校验错误     ：文件被修改但未更新校验和，需点击修复。
            - 有效/无效 (RSA)：RSA-2048 签名容器（仅校验，修复时自动跳过）。
            - 已跳过       ：Utility / RSA 系统文件 / 配置表 / 未知格式。
            点击任意行即可在底部日志栏查看精确偏移地址及原值 -> 计算值。
   第 4 步：勾选保存选项：自动备份原文件 (.bak) 或另存为新文件 (*_CS_OK)。
   第 5 步：点击“修复校验并保存”。先写临时文件并二次校验（含 .zip 内每个修改项），
            确认无误后原子替换并显示“已修复 (OK)”。

--------------------------------------------------------------------------------
4. ECM E80/E84 压缩标定文件专用流程（如 25202941、25201740、12691910）
--------------------------------------------------------------------------------
   - 点击“解压 E80/E84” -> 选择 DPS 压缩文件 -> 保存为 .raw。
   - 用 WinOLS / 010 Editor / HxD 修改 .raw 文件。
   - 点击“打包+校验 E80/E84” -> 选择修改后的 .raw -> 自动计算安全块 + CS1 + CS2，
     重新压缩为单层 E84 RLE 并执行往返校验，保存为可直接刷写的 DPS 文件。

--------------------------------------------------------------------------------
5. DTC 故障码定位与直接开关编辑（“故障码定位”按钮）
--------------------------------------------------------------------------------
   完整支持 ACDelco E38 / E67 / E39 (PowerPC Book-E)、E80 / E84 / E98 / Full Flash 与 E88
   （含 5 段 0x8405 与 6 段 0x8506），通过反汇编 lbzx 精确定位偏移并截断表尾。

   使用步骤：
   - 第 1 步：先在主界面拖入完整 ECM .zip（或同时加载 OS + 标定文件），点击“故障码定位”。
   - 第 2 步：输入故障码（如 P0420 或 P0135,P0420,U0122 或输入 all 查看全部），点“查找”。
   - 第 3 步：直接切换故障码开关：
              * 直接点击“Status (ON / OFF)”列下拉框选择：
                - 关闭 OFF (0x00)
                - 开启 ON - Type 5 (0x05) / Type 6 (0x06) / Type 3 (0x03) / Type 1 (0x01)
                - 开启 - 原厂 (0xXX)（保留原车特殊标志字节）
              * 也支持多选行后点击“关闭选中 (OFF)”或“开启选中 (ON)”。
              * 连续搜索多个故障码时，待保存修改会自动累计（橙色高亮显示数量），
                点击“撤销修改”可全部还原。
   - 第 4 步：点击“保存并校验 (N)”（直接更新原文件/.zip 并按勾选备份 .bak）或
              “另存为...”生成新的 *_DTC_MOD.zip。软件自动解压 -> 改字节 -> 重算
              全部校验和 -> 重新打包并二次验证。

   关于偏移地址与“导出 .raw”的重要提示：
   - “Unpacked (.raw) Off”为解压 E84 RLE 后的偏移地址。直接用 010 Editor / HxD 打开
     压缩态的 .fzl/.bin 字节不会一致；请点击窗口内的“导出 .raw”导出解压文件 1:1 核对。
   - 带 RSA-2048 签名的 0301 标定文件（如 E88）在 Status 列自动锁定只读 [RSA] 防变砖
     （仍可点击“导出 .raw”进行研究）。

--------------------------------------------------------------------------------
5B. 发动机转速限制查找与修改（“转速限制”按钮）
--------------------------------------------------------------------------------
   自动定位并编辑 GM ACDelco EOSC（u16 大端 / 8.0 RPM，已由原厂 A2L 验证）转速限制表：
   - 支持 EOSC-13 (E39 后期/E78/E80/E83/E84/E92/E98 及 3-6MB 全闪存，含 E84 RLE 与
     FFFF_0001 LZMA1)、EOSC-11 (早期 E39 11 挡位)、EOSC-9 (E38/E67) 及 E88 0301 RSA 只读查看。
   - 支持快速设置行驶挡 (Drive)、P/N 空挡、倒挡转速或逐项编辑各挡位与硬断油阈值
     (ExtremeHyst Hi/Lo)，并自动同步水温/油温上限图谱、重算全部校验和并重新打包。

--------------------------------------------------------------------------------
5C. 冷却风扇控制 — 运行时间与水温阈值调节（“冷却风扇”按钮）
--------------------------------------------------------------------------------
   自动识别并编辑 GM ACDelco FANC / THMC 冷却风扇标定（0x8102 与 3-6MB 全闪存，
   覆盖 E38/E67、E39、E78、E80、E83、E84、E92、E98）：
   - ① 熄火延转风扇 (Afterrun)：调节最大运行时间、5 挡延转时长（秒）、常规/高速
     启动与维持关闭水温 (°C) 及占空比 (%)。
   - ② 运行时水温-风扇占空比曲线：整体平移水温轴 (°C) 或逐点调整 THMC 3×17 /
     FANC 17 点占空比 (%)，保存自动重算校验和并打包验证。

--------------------------------------------------------------------------------
5D. 自动启停 (A) 关闭与恢复（“启停关闭 (A)”按钮）
--------------------------------------------------------------------------------
   自动识别 GM ACDelco ASSR（0x8506 标定与 3-6MB 全闪存，支持 E39A、E78、E80、
   E83、E84、E92、E98）：
   - 100% 安全无故障方案：将 KeASSR_U_AStop12VBatVoltMin 与 KeASSR_U_AStop12VBatSOFMin
     由原厂 ~12.0V / 7.6V 提升至 20.0V（高于发电机 14.5V），实现无 DTC、无故障灯、
     无 (A) 报错关闭自动启停；支持 E80/E98/E78 环境温度双重抑制 (90°C) 及一键恢复原厂。
   - 保存时自动重算 SB0..SB2 + CS1 + CS2 校验和并重新打包验证；自动拦截 RSA-2048 (0301)。

--------------------------------------------------------------------------------
6. 864B 三层 RSA-2048 验签与结构分析（“864B 验签”按钮）
--------------------------------------------------------------------------------
   支持完整校验 GM 0301 签名块（864B / 876B / 880B），自动解包 GZip 与 0402+LZMA1：
   - ① 载入文件：支持单个完整文件，或拆分模式（第 1 栏选 864B 签名块，第 2 栏选载荷 bin）。
   - ② 根公钥（可选，用于验第 3 层根签名）：支持 PEM / 模数 HEX / 256B 原始 / HexView-TLV，
       支持“自动加载”扫描同目录根公钥文件。
   - 点击“▶ 开始验签”依次验证：
     * 第 0 层：内部 UDB 16位补码（如存在）；第 1 层：载荷 SHA-256；
     * 第 2 层：文件签名 RSA-2048（内嵌叶子公钥）；第 3 层：根公钥签名 RSA-2048；
     * 自动输出智能失败诊断（如“载荷与 SHA-256 已更新但尚未重新签名”）及 6 段字节地图。
   - 快捷工具：一键“复制HEX”（SHA-256 / 叶子公钥 / 根签名 / 文件签名 / 864B 完整头）、
     “导出叶子公钥”（.pem/.hex/.bin）、“PEM ↔ HEX”互转，以及仅限已解锁/替换根公钥模块
     使用的“自签 (仅解锁模块)...”（带醒目红字警告）。

--------------------------------------------------------------------------------
7. GM 2 字节种子密钥计算（“GM 种子密钥”按钮）
--------------------------------------------------------------------------------
   - 输入 2 字节十六进制种子（如 1A2B），选择算法表 0 (0x03xx)、表 1 (0x04xx/0x13xx)、
     表 2 (0x00xx) 或全部 3 张表，输入算法 ID（00..FF / 0..255 / 0355 或“列出 256 算法”）。
   - 完整覆盖 dllsecurity.dll 全部 768 套 2 字节算法。5 字节 Global-B 需在线服务器授权。

--------------------------------------------------------------------------------
7B. 防盗 PIN 码读取 — OBD-II J2534 实车 & 离线芯片数据（“读 PIN / OBD”按钮）
--------------------------------------------------------------------------------
   - 选项卡 1 — OBD-II 实车读取 (SAE J2534 PassThru)：
     * 自动识别已安装的 32 位 J2534 诊断盒（Bosch MDI、Scanmatik SM2、Autel MaxiFlash
       VCI/JVCI/VCMI 等），支持一键“测试驱动”。
     * 支持 HS-CAN 500k 与 SW-CAN 33.3k（含 0x100 高压唤醒），内置 16 个模块预设及
       XML 学习的默认 SecurityAlgoNo（BCM K9 0xEA、ECM K20 0x8F、IPC P16 0x37/5F/D6/EE、
       EPS K43 0x38、K41 泊车 0x00、HMI 2.5 K74、FSCM K27、K177 电池等）与「扫描全车模块」；
       支持读取电瓶电压/VIN/零件号/MEC/种子、0x27 解锁与 0x23 读内存扫 PIN，以及实车
       「读取故障码」(UDS 0x19 / GMLAN 0xA9 0x5E8 / OBD-II 0x03) 与二次确认「清除故障码」。
   - 选项卡 2 — 离线芯片数据 EEPROM / D-Flash 读 PIN 与 VIN：
     * 直接拖入 ECM E84/E80/E78/E83 数据（+0x00504/+0x10504 及 VIN+0x54）、已验证
       Continental/Bosch Global-A BCM 24C32/95320 (HTMIKRON, PIN @ +0x00A7, VIN @ +0x01E8)
       或其他 BCM/IPC 芯片数据（24C16/24C32/95160/95320/24C64 镜像与 XOR 0xFF 检测）。

--------------------------------------------------------------------------------
8. 安全 OTA 自动更新（“OTA 更新”按钮）
--------------------------------------------------------------------------------
   - 每次启动软件时后台静默检测新版本；已是最新或断网时完全无打扰。
   - 发现新版本（或手动点击“OTA 更新”）时弹出精简更新框，显示版本号、更新包大小、
     更新日志及“立即更新 / 稍后提醒 / 跳过此版本”。
   - 下载后强制核验 64 位 SHA-256 与 Windows PE (MZ) 文件头，自动保留 .exe.old 备份，
     替换后自动重启至新版本。无需附带任何配置文件，单 exe 即可直接分发使用。

--------------------------------------------------------------------------------
9. 命令行模式（CLI — 供批量脚本调用）
--------------------------------------------------------------------------------
   - 校验（只读）：
       GM_DPS_ChecksumTool.exe --verify [--mode=auto|ecm|bcm|ipc] "文件" "包.zip"
   - 修复校验和（原子写入 + 二次验证，默认生成 .bak）：
       GM_DPS_ChecksumTool.exe --fix [--no-backup] [--mode=auto|ecm|bcm|ipc] "文件" "包.zip"
   - 查找 DTC 位置：
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "ecm_pkg.zip"
   - 直接开关 DTC 并自动重算校验和打包：
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,U0122:05 [--no-backup] "e80_e84.zip"
       （支持 :OFF / :ON 或任意十六进制字节如 :00、:05、:06；自动拦截 RSA 文件）
   - 查找与修改发动机转速限制 (RPM Limiter — EOSC)：
       GM_DPS_ChecksumTool.exe --rpm "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --rpm-set=drive=7000,pn=5000,rev=5000,sync=1 [--no-backup] "ecm_pkg.zip"
   - 查找与修改冷却风扇运行时间与水温阈值 (FANC/THMC)：
       GM_DPS_ChecksumTool.exe --fan "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --fan-set=time=180,temp_on=98,temp_cont=94,shift_c=-5 [--no-backup] "ecm_pkg.zip"
   - 查找与关闭/恢复自动启停 (A) (GM ACDelco ASSR)：
       GM_DPS_ChecksumTool.exe --startstop "ecm_pkg.zip" "fullflash.bin"
       GM_DPS_ChecksumTool.exe --startstop-set=off [--no-backup] "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --startstop-set=on [--no-backup] "ecm_pkg.zip"
   - 864B 三层 RSA-2048 验签：
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "文件或包.zip"
   - GM 2 字节种子密钥：
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - 离线芯片数据读取 PIN 与 VIN：
       GM_DPS_ChecksumTool.exe --pin "EEPROM-5740.bin" "bcm_24c16.bin"
   - 列出并检测已安装的 J2534 OBD 驱动：
       GM_DPS_ChecksumTool.exe --obd-list
   - 检查 OTA 清单：
       GM_DPS_ChecksumTool.exe --ota-check="<清单地址或路径>" [--ota-verify-pkg]
   - 查看帮助：
       GM_DPS_ChecksumTool.exe --help

   返回码：0 = 全部通过/已跳过/成功；1 = 参数/读写/解压/RSA 拦截/OTA 错误；2 = 仍有校验/签名错误。
   提示：在批处理脚本中等待返回码请使用  start /wait "" GM_DPS_ChecksumTool.exe ...  或重定向输出。

--------------------------------------------------------------------------------
10. 安全注意事项
--------------------------------------------------------------------------------
   - 刷写实车前请务必保留原车备份文件（.bak 或原始 DPS 压缩包）。
   - 请勿对未解锁模块的 RSA 签名 OS/Boot 或 0301 文件强行修改；本工具已自动保护。
   - 校验和通过仅代表文件完整性正确，不代表标定内容已在实车验证安全。

================================================================================
  Copyright © NTK's  —  GM DPS Checksum Tool v2.7.0
================================================================================
