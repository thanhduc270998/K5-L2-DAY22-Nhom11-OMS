# Báo cáo cá nhân Day 22 OMS — Phạm Đức Việt (2A202603265)

## Phần việc phụ trách

- **Vai trò:** Annotator Job 2 & Pose Job 2 (TV2).
- **Phạm vi ảnh & loại nhãn:**
  - OMS Job 2 (5 ảnh trống): `d22_wa06.jpg`, `d22_wa07.jpg`, `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa10.jpg`.
  - Pose 17 Job 2 (4 ảnh): `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- **Hoạt động review & báo cáo:** Sửa lại các lỗi trên CVAT cho bản `after`, kiểm chéo nhóm ảnh prelabel không double của TV3, và đóng góp nội dung mục *Before/after và ca khó* trong báo cáo nhóm.

## Đóng góp và kiểm chéo

- **Đóng góp chính:** Hoàn thiện bản gán OMS cho 5 ảnh trống (`wa06`–`wa10`) và 5 skeleton Pose 17 trên 4 ảnh (`wa08` 2 người, `wa09` 1 người, `wa13` trẻ sơ sinh, `wa20` trẻ nhỏ). Bản Pose trên `d22_wa13.jpg` và `d22_wa20.jpg` được đối chiếu với bản độc lập của TV4 và được trọng tài chọn giữ làm bản chốt cuối cùng.
- **Kiểm chéo cho thành viên khác:** Rà soát bằng mắt 6 ảnh sửa prelabel không nằm trong tập double của Trần Trọng Hoàng Vũ (`d22_wa12`, `wa14`, `wa16`, `wa18`, `wa19`, `wa20`), xác nhận đã sửa sạch các lỗi bẫy trong `work_noisy.xml` (đổi `person → item` ở `wa12, wa16, wa19`, xóa box trùng `wa14`, bổ sung đủ trẻ ở `wa18, wa20` và bật `can_review=true`).
- **Ca đã trực tiếp sửa và giải quyết:**
  - `d22_wa09.jpg`: ở bản `before`, do góc trái tối nên bị sót nôi sơ sinh trống tại `S3` và box `person` `S5` bị cắt ngắn ở `ybr=516.2` (mất cẳng tay và 2 chân). Ở bản `after`, mình đã kéo tăng sáng trên CVAT, bổ sung box `child_seat` trống `S3` (`[64.7, 324.1, 385.7, 640.0]`, `occluded=1`), kéo dài box `person` `S5` xuống sát mép dưới `ybr=640.0`, đồng thời chuyển `14, 15` trên Pose `S5` (`bfbfd55b1e3ce714-p1`) sang `outside=1` vì đầu gối nằm ngoài khung ảnh (ghi nhận `R_SCOPE` hợp lệ với 5 điểm `visible` + mốc tai `5`).
  - `d22_wa06.jpg` & `d22_wa08.jpg`: xóa box thừa `child_seat` `S5` ở `wa06`, bật `can_review=true` cho trẻ `S3` (`2e0451039b057f52-b2`) và chuyển điểm `14, 15` vùng đùi trên Pose `S5` của `wa08` sang `outside=1`.

## Bằng chứng

- Các ảnh OMS & Pose phụ trách trong `exports/before/{oms,pose}.xml` và `exports/after/{oms,pose}.xml`: `d22_wa06.jpg`–`d22_wa10.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.
- Mã annotation & bản ghi liên quan trong `qc/review_log.csv`: `d22_wa06.jpg`, `d22_wa08.jpg` (`2e0451039b057f52-b2`), `d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`), `d22_wa13.jpg`, `d22_wa20.jpg`.
- Phần đối chiếu `Before/after và ca khó` trong `report/team/group_report.md`.

