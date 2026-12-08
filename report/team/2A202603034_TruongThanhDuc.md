# Báo cáo cá nhân Day 22 OMS — Trương Thành Đức (2A202603034)

## Phần việc phụ trách

- **Vai trò:** Trưởng nhóm / Adjudicator (TV1).
- **Cài đặt & điều phối:** Fork repo `K5-L2-DAY22-Nhom11-OMS`, thiết lập `.venv`, cài gói ảnh ca sáng `class-a` (`install-pack`), cấu hình nhãn CVAT (`cvat_oms_labels.json`, `cvat_pose_labels.json`), điều phối phân công 4 thành viên.
- **Gán nhãn Lượt 1 & sửa bản cuối:**
  - OMS Job 1 (5 ảnh trống): `d22_wa01.jpg`–`d22_wa05.jpg`.
  - Pose 17 Job 1 (4 ảnh): `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.
- **Trọng tài đối chiếu & bàn giao:** Gộp bản `before` và `after` toàn nhóm (20 OMS + 8 Pose), đối chiếu bản độc lập của Nguyễn Thái Đức (TV4) với Lượt 1 (TV2/TV3), ghi `qc/review_log.csv`, chạy `strip-metadata`, `verify-submission`, push và gắn tag `day22-submission`.

## Đóng góp và kiểm chéo

- **Kiểm chéo & đối chiếu cho thành viên khác:** Làm trọng tài (người thứ 3 không gán các ảnh double ở cả 2 lượt) đối chiếu 5 ảnh OMS (`wa08, wa11, wa13, wa15, wa17`) và 3 ảnh Pose (`wa08, wa13, wa20`) giữa Lượt 1 (Phạm Đức Việt, Trần Trọng Hoàng Vũ) và Lượt 2 độc lập (Nguyễn Thái Đức); phát hiện lỗi đảo ghế `S3 ↔ S5` ở bản TV4, chốt nhãn `belt=not_fastened` cho `d22_wa11.jpg` theo TV4, giữ đủ 3 box ở `d22_wa17.jpg` và box túi ôm sát ở `d22_wa13.jpg` theo TV3. Ngoài ra phát hiện box thừa `S5` ở `d22_wa06.jpg` và lỗi sót `child_seat` `S3` + cắt box `person` `S5` ở `d22_wa09.jpg` để TV2 sửa kịp thời trên CVAT.
- **Một ca khó đã trực tiếp giải quyết:**
  - `d22_wa05.jpg` (ảnh rất tối): kéo tăng độ sáng phát hiện em bé nằm ngược trong nôi sơ sinh bên `S3` (gán đủ `child_seat` + `person` `age=child`, `can_review=true`, `belt=unknown`). Ở bản `before` Pose (`ccd364e53932983f-p1`), do em bé nằm ngược nên bị đảo chiều số chẵn/lẻ; trong bản `after` đã sửa chuẩn chiều theo phía ảnh (chẵn `6, 12, 14, 16` phải ảnh; lẻ `7, 13, 15, 17` trái ảnh) và ghi nhận 5 mốc đầu `1–5` là `outside=1` do chìm bóng đen.
  - `d22_wa03.jpg` (`9a8d59567e9aa209-p2`, người quay đầu sang cửa trái): sửa lỗi nhầm điểm chân `15/17` trên cánh tay áo xám về đúng vai–khuỷu–cổ tay (`6, 8, 10`), chuyển chân bị cắt `14–17` sang `outside=1` và xác nhận `R_SCOPE` (`UNCERTAIN_SCOPE`).

## Bằng chứng

- Tệp nhãn nhóm đã gộp & làm sạch: `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`.
- Nhật ký đối chiếu 12 mục: `qc/review_log.csv` (trích dẫn `9a8d59567e9aa209-p2` trên `d22_wa03.jpg`, `7fceb871ac636a18-b2` trên `d22_wa04.jpg`, `ccd364e53932983f-p1` trên `d22_wa05.jpg`, cùng các mục đối chiếu `wa08, wa11, wa13, wa15, wa17, wa20`).
- Báo cáo kiểm tra tự động: `reports/before/issues.csv`, `reports/after/issues.csv`, `reports/compare/compare.json` (`n_error=0`, `0 R_CHILD_REVIEW_FLAG`), và `report/team/group_report.md`.

