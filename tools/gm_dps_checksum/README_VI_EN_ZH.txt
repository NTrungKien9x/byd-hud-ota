================================================================================
  GM DPS CHECKSUM TOOL v1.5.0 — HƯỚNG DẪN SỬ DỤNG / USER GUIDE / 使用说明
  Copyright © NTK's
  Supported: GM ECM (E78/E80/E83/E84/E88 LZMA+0301+RSA/E92), BCM, IPC, 864B 3-Layer RSA, DTC Switch Editor, Seed-Key & OTA
================================================================================

MỤC LỤC / CONTENTS / 目录:
  [1] TIẾNG VIỆT (Vietnamese)
  [2] ENGLISH
  [3] 简体中文 (Simplified Chinese)


================================================================================
[1] TIẾNG VIỆT — HƯỚNG DẪN SỬ DỤNG
================================================================================

1. GIỚI THIỆU
   GM DPS Checksum Tool v1.5.0 (Bản quyền © NTK's) là phần mềm chạy độc lập trên
   Windows 64-bit, yêu cầu .NET Framework 4.5 trở lên (Windows 10/11 đã có sẵn),
   dùng để kiểm tra/sửa checksum tập tin calibration & gói GM DPS (.zip),
   tra cứu & bật/tắt trực tiếp mã lỗi DTC (E80/E84/E88), soi chữ ký 864B RSA-2048
   3 lớp, tính Seed-Key GM 2-byte offline và tự kiểm tra cập nhật OTA.

2. CÁC MODULE & THUẬT TOÁN HỖ TRỢ
   - ECM ACDelco (E78 / E80 / E83 / E84 / E92 — Calibration):
     + Tự động giải nén & nén lại định dạng E84 RLE (header FF FF FF FF 00 00 00 00).
     + Level-2 Safety Monitor Blocks: hỗ trợ cố định 25202941 (E84 SB0..SB2),
       25202953 (E84 SB3), 12691910 (E80 SB0..SB2) VÀ tự động dò chuỗi 3 khối
       Safety Block (SB0..SB2) cho các calibration E80 segment 0x8506 khác (vd
       24111389). Các mã khác chưa có hồ sơ SB được cảnh báo và chỉ tính CS1/CS2.
     + Tính CS1 @ +0x0020 (CRC-16/ARC, Little-Endian) và CS2 @ +0x0000 (Bù 2 u16 BE).
     + Tự động BỎ QUA file ECM OS/Boot có chữ ký RSA để tránh làm hỏng file.
   - Tra cứu & Bật/Tắt mã lỗi DTC trực tiếp (nút "Tra cứu DTC" / CLI --dtc= / --dtc-set=):
     + Hỗ trợ đầy đủ E80, E84 và E88 (cả gói 5-segment 0x8405 lẫn 6-segment 0x8506
       như 19MY K34), tự chặn chính xác cuối bảng OBD tăng dần (không lẫn rác đuôi).
     + Bấm thẳng vào cột "Status (ON / OFF)" để bật/tắt từng mã DTC (0x00 / 0x05 /
       0x06 / 0x03 / 0x01 / giá trị gốc), sau đó bấm "Lưu & Checksum" để tự giải nén,
       sửa byte, tính lại Safety+CS1+CS2 và nén lại vào file/ZIP (có sao lưu .bak).
     + Nút "Xuất .raw" xuất file đã giải nén E84 RLE để mở đối chiếu trực tiếp bằng
       010 Editor / HxD tại đúng địa chỉ "Unpacked (.raw) Off". File ký RSA-2048 (0301)
       được khóa chỉ đọc để bảo vệ hộp.
   - Soi & Xác thực chữ ký 864B GM RSA-2048 3 lớp (nút "Soi 864B RSA" / CLI --rsa-verify):
     + Kiểm tra đủ 3 lớp: Payload SHA-256, File Signature RSA-2048 (Leaf Key nhúng) và
       Root Signature RSA-2048 (khi nạp Root Public Key dạng PEM / Modulus HEX / Raw 256B
       / HexView-TLV). Hỗ trợ cả chế độ File gộp lẫn Chế độ Tách (864B + Payload .bin),
       chẩn đoán nguyên nhân lỗi, Copy Pure HEX 1 bấm, Export Leaf PubKey, đổi PEM <-> HEX,
       và tùy chọn tự ký lại CHỈ dành cho hộp đã unlock/patch Root Key trong Bootloader.
   - Cập nhật OTA an toàn (nút "Cập nhật OTA" / ota_config.json / CLI --ota-check=):
     + Tự kiểm tra bản mới ở nền mỗi lần mở app (chỉ hỏi người dùng, không tự cài ép).
     + Bắt buộc khớp SHA-256 64 ký tự và header Windows PE (MZ), tạo bản dự phòng .exe.old
       tự hồi phục nếu lỗi. Có nút "Tạo update.json" để phát hành bản cập nhật mới.
   - BCM GM Global-A (Calibration & OS, hỗ trợ cả file thường và file nén GZip):
     + Tính checksum @ +0x0000 theo chuẩn Bù 1 u16 Big-Endian (~sum_u16_BE).
   - IPC GM UDB (Đồng hồ táp-lô — Calibration & OS):
     + Tính checksum @ +0x0000 theo chuẩn Bù 2 u16 Big-Endian (-sum_u16_BE).
   - ECM ACDelco E88 (04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2):
     + Tự động giải nén container 04020000 chuẩn LZMA1 Alone bên trong gói DPS E88
       (vd Trax 2023/2024: 1_12742599 OS & 2..6_xxxx Calibration).
     + Kiểm tra đầy đủ 4 lớp: CS1 (CRC-16/ARC LE bao gồm vùng header trừ 2 byte CS1
       & CS2), CS2 (Bù 2 u16 BE), Header SHA-256 và chữ ký RSA-2048 PKCS#1 v1.5.
     + Lưu ý: chỉ hỗ trợ KIỂM TRA toàn phần (không thể ký lại RSA-2048 khi thiếu
       private key của GM). Container 04020000 không phải LZMA1 được bỏ qua an toàn.
   - Tra cứu mã lỗi DTC (nút "Tra cứu DTC" / CLI --dtc=P0420 hoặc --dtc=all):
     + Tự động đọc cặp OS + Calibration (E88 1_12742599+5_xxxx và E84 12698395+25201724),
       xác định chính xác tên file, offset vùng bảng bật/tắt DTC và giá trị hiện tại.
   - Tính Seed-Key GM (nút "Seed-Key GM" / CLI --seedkey --seed=1A2B):
     + Hỗ trợ đầy đủ chuẩn 2-byte Global-A / GMLAN / Class-2 (768 thuật toán =
       256 Algo x 3 bảng 0x03xx, 0x04xx/0x13xx, 0x00xx theo chuẩn dllsecurity.dll).
     + Seed 5-byte (Global-B/VIP) dùng MAC/PassPhrase máy chủ GM nên không tính offline.
   - Bảng cấu hình / bản ghi GM Config Table (ZX / AB / AC / AD / AA / FA, vd 84618075, 42699220):
     + Nhận diện rõ Part Number, tag, số bản ghi và bỏ qua an toàn vì file không có checksum/CRC.
   - Chế độ "Tự động" KHÔNG đoán bừa: file không nhận diện được sẽ bị BỎ QUA
     (Unknown) và yêu cầu chọn chế độ ECU thủ công. Gợi ý theo tên file chỉ xét
     TÊN FILE (không xét đường dẫn thư mục) và theo nguyên từ (bcm / ipc / odo /
     ecm / ecu).
   - Hỗ trợ đọc trực tiếp gói GM DPS .zip (kể cả gói bị lỗi header EOCD phổ biến).

3. CÁCH SỬ DỤNG GIAO DIỆN (GUI)
   Bước 1: Chạy file GM_DPS_ChecksumTool.exe.
           Đổi ngôn ngữ bất kỳ lúc nào ở góc trên bên phải:
           Tiếng Việt / English / 简体中文 (lựa chọn được lưu trong Registry).
   Bước 2: Chọn chế độ ECU (mặc định nên để "Tự động nhận diện (Auto)").
   Bước 3: Kéo thả trực tiếp file lẻ, cả thư mục, hoặc gói GM DPS (.zip) vào
           cửa sổ phần mềm (hoặc bấm nút "Thêm File...", "Thêm Thư mục...",
           "Mở gói DPS (.zip)"). Mục trùng lặp được tự động loại bỏ.
   Bước 4: Xem kết quả trên bảng:
           - HỢP LỆ (OK)   : Checksum đã đúng, sẵn sàng nạp DPS.
           - SAI CHECKSUM  : File đã chỉnh sửa chưa tính lại checksum.
           - BỎ QUA        : File Utility / RSA / không rõ định dạng / không dùng checksum cal.
           Bấm vào từng dòng để xem chi tiết địa chỉ offset & giá trị cũ/mới
           ở khung nhật ký phía dưới.
   Bước 5: Chọn tùy chọn lưu:
           - [x] Tự sao lưu file gốc (.bak) khi ghi đè (khuyên dùng).
            - [ ] Lưu thành file mới (*_CS_OK) thay vì ghi đè. Khi bật, sau khi sửa
                  dòng trong bảng được chuyển sang trỏ tới file/gói *_CS_OK mới
                  (file gốc trên đĩa giữ nguyên), nên bấm "Kiểm tra (Verify)" sẽ
                  đọc lại đúng file mới.
   Bước 6: Bấm "Sửa Checksum & Lưu". Phần mềm ghi ra file tạm, xác minh lại lần 2
           (cả file lẻ lẫn từng mục bên trong gói .zip), sao lưu .bak rồi mới thay
           thế file gốc (ghi nguyên tử) và báo "ĐÃ SỬA (OK)". Nếu có file lỗi,
           phần mềm cảnh báo rõ và giữ nguyên nhật ký lỗi.

4. QUY TRÌNH RIÊNG CHO FILE ECM E84 NÉN DPS (vd: 25202941, 25201740)
   - Bấm "Giải nén E84 (.raw)" -> chọn file E84 nén DPS -> lưu ra file .raw.
   - Chỉnh sửa file .raw bằng HxD / WinOLS / trình hex bất kỳ.
   - Bấm "Nén + CS E84 (DPS)" -> chọn file .raw vừa sửa -> phần mềm tự tính đủ
     Safety Block + CS1 + CS2, nén lại đúng chuẩn E84 RLE (một lớp duy nhất) và
      kiểm tra round-trip trước khi lưu thành file sẵn sàng nạp qua GM DPS.
    - CẢNH BÁO: nếu Part Number E84 chưa có hồ sơ Safety Block đã xác minh
      (khác 25202941 / 25202953), phần mềm CHỈ tính CS1 + CS2 (không tự tính
      SB0..SB3) và hiện hộp thoại cảnh báo thay vì thông báo thành công.

5. SỬ DỤNG QUA DÒNG LỆNH (CLI — TÙY CHỌN CHO KỸ THUẬT VIÊN)
   Cú pháp: GM_DPS_ChecksumTool.exe --verify|--fix [--no-backup]
            [--mode=auto|ecm|bcm|ipc] "file1" "goi.zip" "file2" ...
   - Kiểm tra nhiều file / gói .zip cùng lúc (chỉ đọc, không ghi):
       GM_DPS_ChecksumTool.exe --verify "file_cal" "goi_dps.zip"
   - Sửa checksum (file lẻ hoặc gói .zip): ghi nguyên tử + xác minh sau khi ghi,
     tự tạo file .bak trước (trừ khi dùng --no-backup):
       GM_DPS_ChecksumTool.exe --fix "file_cal" "goi_dps.zip"
   - Ép chế độ ECU: --mode=ecm | bcm | ipc (mặc định auto).
    - --help (hoặc -h, /?): hiển thị hướng dẫn. Thứ tự tham số linh hoạt, ví dụ:
        GM_DPS_ChecksumTool.exe "file_cal" --verify
    - --verify và --fix KHÔNG được dùng cùng lúc (báo lỗi, mã thoát 1, không ghi file).
   - Tra cứu / Bật-tắt DTC:
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "goi_ecm.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "goi_ecm.zip"
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,P0442:05 "goi_e80_e84.zip"
   - Soi chữ ký 864B RSA-2048 3 lớp:
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "file_hoac_goi.zip"
   - Kiểm tra cập nhật OTA:
       GM_DPS_ChecksumTool.exe --ota-check="https://.../update.json" [--ota-verify-pkg]
   - Tính Seed-Key GM 2-byte:
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - Thư mục KHÔNG được hỗ trợ trong CLI (hãy truyền từng file hoặc gói .zip).
    Mã thoát: 0 = tất cả hợp lệ / bị bỏ qua; 1 = sai cú pháp, lỗi đọc/ghi (kể cả
    ghi gói .zip thất bại), lỗi giải nén, đường dẫn không tồn tại hoặc là thư mục;
    2 = vẫn còn file sai checksum. Mã 1 được ưu tiên hơn mã 2 khi xảy ra cả hai.
   Lưu ý: file chạy ở dạng ứng dụng Windows (WinExe). Khi gõ lệnh trong cmd /
   PowerShell, phần mềm tự gắn vào cửa sổ dòng lệnh để in kết quả, nhưng dấu nhắc
   lệnh có thể trả về ngay. Để chờ mã thoát hãy dùng:
       start /wait "" GM_DPS_ChecksumTool.exe --verify "file"
   hoặc chuyển hướng / pipe đầu ra (> ket_qua.txt, | more) khi dùng trong script.

6. LƯU Ý AN TOÀN
   - Luôn giữ bản sao lưu nguyên bản (.bak hoặc gói gốc) trước khi nạp lên xe.
   - Phần mềm không sửa chữ ký RSA trong ECM OS/Boot; chỉ chỉnh sửa các file
     Calibration (hoặc IPC/BCM không khóa RSA).
   - Checksum đúng KHÔNG đồng nghĩa với việc nội dung calibration đã được thử
     nghiệm an toàn trên xe thật.


================================================================================
[2] ENGLISH — USER GUIDE
================================================================================

1. OVERVIEW
   GM DPS Checksum Tool v1.5.0 (Copyright © NTK's) is a standalone 64-bit Windows
   utility (.NET Framework 4.5+, built into Windows 10/11) to verify/fix GM ECU
   calibration checksums, unpack E80/E84/E88 DPS archives, locate & toggle DTC
   switches directly, inspect 864B 3-Layer RSA-2048 signatures, compute GM 2-byte
   Seed-Key pairs offline, and check safe SHA-256-verified OTA updates.

2. SUPPORTED MODULES & ALGORITHMS
   - ACDelco ECM (E78 / E80 / E83 / E84 / E92 — Calibration):
     + Automatically unpacks & re-packs E84 RLE format (FF FF FF FF 00 00 00 00).
     + Level-2 Safety Monitor Blocks: verified pinned profiles for 25202941 (E84 SB0..SB2),
       25202953 (E84 SB3), 12691910 (E80 SB0..SB2) PLUS dynamic 3-block SB0..SB2 auto-detection
       for E80 segment 0x8506 calibrations (e.g., 24111389). Unverified profiles check CS1/CS2
       only and warn clearly.
     + Recalculates CS1 @ +0x0020 (CRC-16/ARC, Little-Endian) and
       CS2 @ +0x0000 (16-bit Big-Endian 2's complement).
     + Automatically SKIPS RSA-signed ECM OS/Boot files to prevent bricking.
   - Interactive DTC Locator & Switch Editor ("Find DTC" / CLI --dtc= & --dtc-set=):
     + Supports E80, E84, and E88 (both 5-segment 0x8405 and 6-segment 0x8506 layouts)
       with exact monotonic OBD table boundary detection.
     + Click the "Status (ON / OFF)" column to toggle DTCs directly (0x00 / 0x05 / 0x06 /
       0x03 / 0x01 / stock OEM byte), then click "Save & Fix CS" to unpack, patch, recalculate
       Safety+CS1+CS2, and atomically repack into the file or DPS .zip (with .bak backup).
     + Includes 1-click "Export .raw" so hex editors match "Unpacked (.raw) Off" 1:1.
       RSA-2048 (0301) calibrations are strictly read-only.
   - 864B GM 0301 3-Layer RSA-2048 Verifier ("864B RSA" / CLI --rsa-verify):
     + Verifies Payload SHA-256, File Signature (embedded leaf key), and optional Root
       Signature against ECU Root Public Key (PEM / Modulus HEX / Raw 256B / HexView-TLV).
     + Supports Full & Split (864B + payload.bin) modes, smart root-cause diagnostics,
       1-click Pure HEX copy, Leaf PubKey export, PEM <-> HEX conversion, and optional
       custom re-signing strictly for unlocked/patched bootloader ECUs.
   - Safe OTA Auto-Updater ("OTA Update" / ota_config.json / CLI --ota-check=):
     + Quiet background check on startup prompting the user (never force-installs).
     + Enforces 64-char SHA-256 + Windows PE (MZ) verification and .exe.old rollback backup.
       Includes a 1-click "Generate update.json" publisher helper.
   - GM Global-A BCM (Calibration & OS, supports both raw and GZip-compressed):
     + Recalculates @ +0x0000 using 16-bit Big-Endian 1's complement (~sum).
   - GM UDB IPC (Instrument Cluster — Calibration & OS):
     + Recalculates @ +0x0000 using 16-bit Big-Endian 2's complement (-sum).
   - ACDelco E88 (04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2):
     + Unpacks 04020000 LZMA1 Alone streams automatically (e.g., 2023/2024 Trax E88).
     + Verifies all 4 layers: inner CS1 (CRC-16/ARC LE), inner CS2 (BE 2's comp),
       header SHA-256, and RSA-2048 PKCS#1 v1.5 signature.
     + Note: Verification only (re-signing RSA-2048 requires GM's private key). Non-LZMA
       04020000 containers remain safely skipped.
   - DTC Offset Locator ("Find DTC" button / CLI --dtc=P0420 or --dtc=all):
     + Pairs OS + Calibration segments (E88 1_12742599+5_xxxx and E84 12698395+25201724)
       to locate the exact file, inner/unpacked offset, and current enable byte(s).
   - GM 2-Byte Seed-Key ("GM Seed-Key" button / CLI --seedkey --seed=1A2B):
     + Supports all 768 GM Global-A / GMLAN / Class-2 2-byte algorithms (256 algos x
       3 tables: 0x03xx, 0x04xx/0x13xx, 0x00xx, bit-exact with dllsecurity.dll).
     + 5-byte Global-B seeds require GM server MAC/passphrase and cannot run offline.
   - GM 0301 RSA-Signed Containers (IPC_C4B / I35L / I3L / LOWRADIO / BYOM2 / EPS_NXT / EPS_MAN, GZip supported):
     + Full 3-layer verification: Inner Payload 16-bit BE 2's complement (when UDB),
       Header SHA-256 @ +0x1E (or +0x2A), and RSA-2048 PKCS#1 v1.5 signature check
       against the header modulus @ +0x58/+0x258.
     + Note: Verification only — RSA-2048 cannot be re-signed without GM's private key.
   - GM Config/Record Tables (ZX / AB / AC / AD / AA / FA, e.g., 84618075, 42699220):
     + Reports exact Part Number, tag, and record count and safely skips (no checksum/CRC field).
   - "Auto" mode never guesses: an unrecognized file is SKIPPED (Unknown) and you
     must choose the ECU mode manually. File-name hints look at the FILE NAME only
     (never the folder path) and match whole words (bcm / ipc / odo / ecm / ecu).
   - Safely skips non-calibration files: DPS Utility, .tbl, .xml, .cfg, .cfx,
     .txt, .bak, .dll/.exe (full PE structure check), real XML (<?xml),
     non-LZMA 04020000 encrypted containers and nested ZIP archives.
   - Opens GM DPS .zip archives directly (including archives with non-standard
     EOCD disk entry headers).

3. HOW TO USE (GUI)
   Step 1: Launch GM_DPS_ChecksumTool.exe.
           Switch UI language anytime at the top-right corner:
           Tiếng Việt / English / 简体中文 (your choice is saved in the Registry).
   Step 2: Keep "ECU Mode" on "Auto Detect (Recommended)" (or pick manually).
   Step 3: Drag & drop files, folders, or GM DPS (.zip) packages into the window
           (or click "Add Files...", "Add Folder...", "Open DPS (.zip)").
           Duplicate entries are removed automatically.
   Step 4: Review the table:
           - VALID (OK) : Checksum is valid and ready for GM DPS.
           - INVALID    : Modified file requiring checksum recalculation.
           - SKIPPED    : Utility / RSA-signed / unknown format / unsupported container.
           Click any row to inspect exact offsets and Old -> Expected hex values
           in the log panel below.
   Step 5: Choose save behavior:
           - [x] Auto backup original (.bak) when overwriting (recommended).
            - [ ] Save as new file (*_CS_OK) instead of overwriting. When enabled,
                  the fixed table row is switched to the new *_CS_OK file/package
                  (the original on disk is left untouched), so "Verify All"
                  re-reads the new file.
   Step 6: Click "Fix & Save". The tool writes a temporary file, re-verifies it
           (standalone files AND every patched entry inside a .zip), creates the
           .bak, then atomically replaces the original and marks entries as
           "FIXED (OK)". If any file fails, a clear warning is shown and the
           error log is preserved.

4. DEDICATED WORKFLOW FOR COMPRESSED ECM E84 FILES (e.g., 25202941)
   - Click "Unpack E84 (.raw)" -> select the DPS E84 file -> save as .raw.
   - Edit the .raw binary in HxD / WinOLS / any hex editor.
   - Click "Pack + CS E84 (DPS)" -> select your edited .raw file -> the tool
     recalculates Safety Blocks + CS1 + CS2, re-compresses to a single E84 RLE
      layer, runs a round-trip check, and saves a GM DPS-ready file.
    - WARNING: if the E84 part number has no verified Safety Block profile
      (anything other than 25202941 / 25202953), only CS1 + CS2 are
      recalculated (SB0..SB3 are NOT) and a warning dialog is shown instead of
      the plain success message.

5. COMMAND-LINE INTERFACE (CLI — OPTIONAL)
   Syntax: GM_DPS_ChecksumTool.exe --verify|--fix [--no-backup]
           [--mode=auto|ecm|bcm|ipc] "file1" "package.zip" "file2" ...
   - Verify several files / .zip packages at once (read-only):
       GM_DPS_ChecksumTool.exe --verify "cal_file" "dps_package.zip"
   - Fix checksums (standalone files or .zip packages): atomic write with
     post-write verification; a .bak copy is created first (unless --no-backup):
       GM_DPS_ChecksumTool.exe --fix "cal_file" "dps_package.zip"
   - Force the ECU layout: --mode=ecm | bcm | ipc (default: auto).
    - --help (or -h, /?) prints the usage text. Argument order is flexible, e.g.:
        GM_DPS_ChecksumTool.exe "cal_file" --verify
    - --verify and --fix are mutually exclusive (error, exit code 1, nothing written).
   - Locate / Toggle DTC switches:
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "ecm_package.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "ecm_package.zip"
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,P0442:05 "e80_e84_pkg.zip"
   - Verify 864B 3-Layer RSA-2048 signatures:
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "file_or_pkg.zip"
   - Check OTA manifest:
       GM_DPS_ChecksumTool.exe --ota-check="https://.../update.json" [--ota-verify-pkg]
   - Compute GM 2-byte Seed-Key:
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - Directories are NOT supported by the CLI (pass individual files or .zip packages).
    Exit codes: 0 = everything valid / skipped; 1 = usage error, I/O error
    (including a failed .zip write), decompression error, missing path or
    directory given; 2 = an invalid checksum remains. Code 1 takes precedence
    over 2 when both occur.
   Note: the EXE is a Windows (WinExe) application. In cmd / PowerShell it attaches
   to the parent console to print results, but the prompt may return immediately.
   To wait for the exit code use:
       start /wait "" GM_DPS_ChecksumTool.exe --verify "file"
   or redirect / pipe the output (> result.txt, | more) when scripting.

6. SAFETY NOTES
   - Always keep original backups (.bak or original DPS archive) before flashing.
   - RSA-signed ECM OS/Boot segments are intentionally skipped; only modify
     calibration files (or non-RSA IPC/BCM files).
   - A valid checksum does NOT mean the calibration content has been tested
     as safe on a real vehicle.


================================================================================
[3] 简体中文 — 使用说明
================================================================================

1. 软件简介
   GM DPS 校验和工具 v1.5.0（版权所有 © NTK's）是一款适用于 64 位 Windows 的独立
   工具（内置于 Win10/11 的 .NET Framework 4.5+），支持 GM ECM (E78/E80/E84/E88)、
   BCM、IPC 校验和验证与修复、DTC 故障码定位与直接开关编辑、864B 三层 RSA-2048 验签、
   GM 2字节种子密钥离线计算及安全 OTA 自动更新。

2. 支持的模块与校验算法
   - ACDelco ECM（E78 / E80 / E83 / E84 / E92 — 标定文件）：
     + 自动解压并重新压缩 E84 RLE 格式（文件头 FF FF FF FF 00 00 00 00）。
     + 二级安全监控块：已内置验证配置 25202941 (E84 SB0..SB2)、25202953 (E84 SB3)、
       12691910 (E80 SB0..SB2)，并支持 E80 0x8506 段三安全块 (SB0..SB2) 自动检测（如
       24111389）。其余未验证零件号仅校验 CS1/CS2 并提示警告。
     + 自动计算 CS1 @ +0x0020（CRC-16/ARC，小端）及 CS2 @ +0x0000（16位大端补码）。
     + 自动跳过带 RSA 数字签名的 ECM OS/Boot 文件，防止误改导致模块变砖。
   - DTC 故障码定位与直接开关编辑（“故障码定位” / CLI --dtc= 与 --dtc-set=）：
     + 完整支持 E80 / E84 / E88（含 5 段 0x8405 与 6 段 0x8506 如 19MY K34），精准
       截断递增 OBD 表尾，彻底杜绝尾部乱码偏移。
     + 直接点击“Status (ON / OFF)”列即可切换故障码开启/关闭（0x00 / 0x05 / 0x06 /
       0x03 / 0x01 / 原厂值），点击“保存并校验”自动解压、修改、重算安全块+CS1+CS2 并
       原子打包回原文件或 .zip（自动保留 .bak 备份）。
     + 提供一键“导出 .raw”，方便在 010 Editor / HxD 中按“Unpacked (.raw) Off”核对。
       带 RSA-2048 签名的 0301 文件自动锁定只读以防变砖。
   - 864B 通用 0301 三层 RSA-2048 验签工具（“864B 验签” / CLI --rsa-verify）：
     + 完整验证三层：载荷 SHA-256、文件签名（内嵌叶子公钥）及根公钥签名（支持 PEM /
       模数 HEX / 原始 256B / HexView-TLV），支持完整文件与拆分模式（864B + 载荷 bin）、
       三语智能失败诊断、一键复制纯 HEX、导出叶子公钥、PEM <-> HEX 互转，以及仅限已解锁
       Bootloader 模块使用的自定义重签功能。
   - 安全 OTA 自动更新（“OTA 更新” / ota_config.json / CLI --ota-check=）：
     + 启动时静默后台检测新版本并弹窗询问（绝不静默强装），强制校验 64 位 SHA-256 与
       Windows PE (MZ) 文件头，自动保留 .exe.old 备份支持回滚，内置一键生成 update.json。
   - 通用 Global-A BCM（标定与系统文件，同时支持原始文件与 GZip 压缩文件）：
     + 按 16 位大端反码（~sum_u16_BE）计算 +0x0000 校验和。
   - 通用 UDB IPC 仪表（标定与系统文件）：
     + 按 16 位大端补码（-sum_u16_BE）计算 +0x0000 校验和。
   - ACDelco E88（04020000 + LZMA1 -> 0301 RSA-2048/SHA-256 -> CS1/CS2）：
     + 自动解压 E88 DPS 包中的 04020000 LZMA1 容器（如 2023/2024 Trax E88）。
     + 完整校验 4 层：内部 CS1 (CRC-16/ARC 小端)、CS2 (16位大端补码)、SHA-256
       及 RSA-2048 PKCS#1 v1.5 签名（仅校验；无 GM 私钥无法重新签发 RSA）。
   - DTC 故障码位置定位（“故障码定位”按钮 / CLI --dtc=P0420 或 --dtc=all）：
     + 自动配对 OS + 标定文件（E88 与 E84），输出精确文件名、内部/解压偏移及当前数值。
   - GM 种子密钥计算（“GM 种子密钥”按钮 / CLI --seedkey --seed=1A2B）：
     + 完整支持通用 Global-A / GMLAN / Class-2 2 字节算法（256 算法 x 3 张表共 768 个，
       与 dllsecurity.dll 完全一致）。5 字节 Global-B 需在线服务器授权，无法离线生成。
   - 通用 0301 RSA 签名容器（IPC_C4B / I35L / I3L / LOWRADIO / BYOM2 / EPS_NXT / EPS_MAN，支持 GZip）：
     + 完整三层校验：内部 UDB 载荷 16 位大端补码、头部 SHA-256（@+0x1E 或 +0x2A）
       以及基于头部公钥的 RSA-2048 PKCS#1 v1.5 数字签名验证（@+0x58/+0x258）。
     + 注意：仅支持完整校验；缺少通用私钥无法重新签发 RSA-2048 签名。
   - 通用配置/记录表（ZX / AB / AC / AD / AA / FA，例如 84618075、42699220）：
     + 精确识别零件号、标签和记录数并安全跳过（文件本身无校验和/CRC）。
   - “自动”模式绝不乱猜：无法识别的文件会被跳过（Unknown），需要您手动选择
     ECU 模式。文件名提示只检查文件名本身（不检查文件夹路径），并按完整单词
     匹配（bcm / ipc / odo / ecm / ecu）。
   - 自动安全跳过无需标定校验和的文件：DPS Utility 引导文件、.tbl、.xml、.cfg、
     .cfx、.txt、.bak、.dll/.exe（完整 PE 结构检查）、真正的 XML（<?xml）、
     非 LZMA1 的 04020000 加密容器以及嵌套 ZIP。
   - 支持直接读取并修复 GM DPS .zip 刷写包（已兼容 GM DPS 常见的 EOCD 头异常）。

3. 图形界面（GUI）使用步骤
   第 1 步：双击运行 GM_DPS_ChecksumTool.exe。
            可在窗口右上角随时切换界面语言：Tiếng Việt / English / 简体中文。
            （首次启动会自动适配系统语言，选择会保存到注册表。）
   第 2 步：保持“ECU 模式”为“自动识别 (推荐)”，也可按需手动指定 ECM / BCM / IPC。
   第 3 步：直接将单个文件、整个文件夹或 GM DPS (.zip) 刷写包拖拽到软件窗口中
            （或点击“添加文件...”、“添加文件夹...”、“打开 DPS 包 (.zip)”）。
            重复的条目会被自动去除。
   第 4 步：查看列表状态：
            - 校验通过 (OK)：校验和正确，可直接用于 GM DPS 刷写。
            - 校验错误     ：文件已修改但校验和未更新，需要修复。
            - 已跳过       ：Utility 引导文件 / RSA 签名文件 / 未知格式 / 不支持的容器。
            点击任意一行，可在下方日志窗口查看精确的偏移地址及原值/计算值。
   第 5 步：选择保存方式：
            - [x] 覆盖写入时自动备份原文件 (.bak)（推荐勾选）。
             - [ ] 另存为新文件 (*_CS_OK) 而不覆盖原文件。启用后，修复完成时列表中的
                   对应条目会切换为指向新的 *_CS_OK 文件/刷写包（磁盘上的原文件保持
                   不变），因此点击“全部校验”会重新读取新文件。
   第 6 步：点击“修复校验并保存”。软件先写入临时文件并二次验证（单个文件以及
            .zip 内每个被修改的条目），再创建 .bak 备份，最后原子替换原文件，
            确认无误后状态变为“已修复 (OK)”。如有文件失败会明确提示并保留错误日志。

4. ECM E84 压缩标定文件专用流程（例如 25202941）
   - 点击“解压 E84 (.raw)” -> 选择 DPS 压缩的 E84 文件 -> 保存为 .raw 文件。
   - 使用 HxD / WinOLS 或任意十六进制编辑器修改 .raw 文件。
   - 点击“打包+校验 E84 (DPS)” -> 选择修改后的 .raw 文件 -> 软件自动计算全部
     安全块 + CS1 + CS2，重新压缩为单层 E84 RLE 并执行往返校验，保存为可直接
      导入 GM DPS 刷写的文件。
    - 警告：若 E84 零件号没有已验证的安全块配置（即不是 25202941 / 25202953），
      软件仅重新计算 CS1 + CS2（不会重算 SB0..SB3），并弹出警告对话框，而不是
      普通的成功提示。

5. 命令行模式（CLI — 供高级用户批量脚本调用）
   语法：GM_DPS_ChecksumTool.exe --verify|--fix [--no-backup]
         [--mode=auto|ecm|bcm|ipc] "文件1" "刷写包.zip" "文件2" ...
   - 同时校验多个文件 / .zip 刷写包（只读，不写入）：
       GM_DPS_ChecksumTool.exe --verify "标定文件" "刷写包.zip"
   - 修复校验和（单个文件或 .zip 刷写包）：原子写入并在写入后二次验证，
     会先创建 .bak 备份（使用 --no-backup 可跳过）：
       GM_DPS_ChecksumTool.exe --fix "标定文件" "刷写包.zip"
   - 强制指定 ECU 布局：--mode=ecm | bcm | ipc（默认 auto）。
    - --help（或 -h、/?）：显示用法说明。参数顺序灵活，例如：
        GM_DPS_ChecksumTool.exe "标定文件" --verify
    - --verify 与 --fix 互斥，不可同时使用（报错，返回码 1，不会写入任何文件）。
   - 查找 / 直接开关 DTC：
       GM_DPS_ChecksumTool.exe --dtc=P0420,P0615 "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --dtc=all "ecm_pkg.zip"
       GM_DPS_ChecksumTool.exe --dtc-set=P0420:00,P0442:05 "e80_e84_pkg.zip"
   - 864B 三层 RSA-2048 验签：
       GM_DPS_ChecksumTool.exe --rsa-verify [--root=root.pem] [--payload=pay.bin] "文件或包.zip"
   - 检查 OTA 更新清单：
       GM_DPS_ChecksumTool.exe --ota-check="https://.../update.json" [--ota-verify-pkg]
   - 计算 GM 2 字节种子密钥：
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --table=0 --algo=55
       GM_DPS_ChecksumTool.exe --seedkey --seed=1A2B --algo=all
   - CLI 不支持文件夹（请传入单个文件或 .zip 刷写包）。
    返回码：0 = 全部通过 / 已跳过；1 = 参数错误、读写错误（含 .zip 写入失败）、
    解压错误、路径不存在或传入了文件夹；2 = 仍存在校验错误。两者同时出现时
    优先返回 1。
   提示：本程序为 Windows (WinExe) 应用。在 cmd / PowerShell 中运行时会附加到父
   控制台输出结果，但命令提示符可能会立即返回。若需等待返回码，请使用：
       start /wait "" GM_DPS_ChecksumTool.exe --verify "文件"
   或在脚本中重定向 / 管道输出（> result.txt、| more）。

6. 安全注意事项
   - 刷写实车前请务必保留原车备份文件（.bak 或原始 DPS 压缩包）。
   - 请勿强行修改带 RSA 签名的 ECM OS/Boot 文件；本工具已自动保护跳过。
   - 校验和正确并不代表标定内容已在真实车辆上验证为安全。

================================================================================
  Copyright © NTK's  —  GM DPS Checksum Tool v1.5.0
================================================================================
