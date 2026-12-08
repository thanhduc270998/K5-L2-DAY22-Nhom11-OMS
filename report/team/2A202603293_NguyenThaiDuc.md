# Báo cáo cá nhân Day 22 OMS — Nguyễn Thái Đức (2A202603293)

## Phần việc phụ trách

- **Vai trò:** Double Annotator & QC4 Lead (TV4).
- **Phạm vi ảnh gán độc lập Lượt 2 (trên 2 task CVAT riêng, ảnh trống, không xem nhãn Lượt 1 hay `work_noisy.xml`):**
  - Double OMS (5 ảnh): `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`.
  - Double Pose 17 (3 ảnh): `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- **QC 4 & kiểm tra chéo:** Sau khi hoàn tất xuất bản độc lập, thực hiện kiểm chéo mắt phần TV1 (`d22_wa01`–`wa05` OMS & Pose), chạy bộ kiểm tra `oms_lab`, chủ trì điền đủ 8 câu `qc/qc_form.csv` kèm bằng chứng và viết mục *QC và quyết định bàn giao*.

## Đóng góp và kiểm chéo

- **Đóng góp từ gán độc lập Lượt 2:** Cung cấp bộ nhãn độc lập giúp trọng tài (Trương Thành Đức) đối chiếu khách quan hai lượt gán. Đáng chú ý, ở `d22_wa11.jpg`, bản gán độc lập của mình đánh nhãn `belt=not_fastened` cho cả hai người thay vì giữ nguyên `unknown` từ prelabel của Lượt 1 — sau khi đối chiếu lại ảnh gốc, nhóm đã chốt cập nhật sang `not_fastened` trong `exports/after/oms.xml`. Đồng thời qua đối chiếu, mình cũng phát hiện và rút kinh nghiệm lỗi hiểu nhầm quy ước ghế `S3 ↔ S5` theo hướng trong xe thay vì theo phía ảnh (`zoe_rear_v1`), lỗi bỏ sót `child_seat` trống ở `d22_wa17.jpg` và box túi kéo rộng ở `d22_wa13.jpg`.
- **Kiểm chéo cho thành viên khác:** Rà soát bằng mắt toàn bộ 5 ảnh OMS & 4 ảnh Pose của Trương Thành Đức (`d22_wa01`–`wa05`), xác nhận bản `after` đã khắc phục triệt để các lỗi ở `wa03` (Pose `S3`), `wa04` (`can_review=true` & mở rộng `child_seat`) và `wa05` (đảo ngược chẵn/lẻ Pose).
- **Hoàn thiện QC 4:** Kiểm đếm đầy đủ toàn bộ 41 box (`20 person` = 12 adult + 8 child, `15 child_seat` gồm 7 ghế trống, `6 item` cạnh ngắn ≥ `182.5 px`) và 10 skeleton Pose trên `exports/after/`, xác minh 8/8 câu QC 4 đạt `yes` trong `qc/qc_form.csv` làm căn cứ đề xuất quyết định **Release**.

## Bằng chứng

- Phiếu QC 4 hoàn chỉnh 8 mục: `qc/qc_form.csv` (người kiểm: Nguyễn Thái Đức).
- Các mục đối chiếu bản gán độc lập trong `qc/review_log.csv`: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg`.
- Kết quả checker & so sánh: `reports/before/issues.csv`, `reports/after/issues.csv` (`n_error=0`, `0 R_CHILD_REVIEW_FLAG`), `reports/compare/compare.json`, và mục *QC và quyết định bàn giao* trong `report/team/group_report.md`.

