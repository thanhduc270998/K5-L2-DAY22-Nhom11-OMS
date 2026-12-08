# Báo cáo cá nhân Day 22 OMS — Trần Trọng Hoàng Vũ (2A202603261)

## Phần việc phụ trách

- **Vai trò:** Annotator Job 3 & Job 4 (TV3).
- **Phạm vi ảnh & loại nhãn:** Sửa toàn bộ 10 ảnh OMS từ prelabel nhiễu `data/prelabels/work_noisy.xml` (`d22_wa11.jpg`–`d22_wa20.jpg`), xuất hai bản `before` và `after` trên CVAT.
- **Kiểm chéo & tài liệu:** Kiểm chéo bằng mắt nhóm ảnh trống (`d22_wa01`–`wa07`, `wa09`, `wa10`), phối hợp hoàn thiện `TEAM.md` và mục *Seat map và bộ dữ liệu* cùng *Phân công và lệnh chạy lại* trong báo cáo nhóm.

## Đóng góp và kiểm chéo

- **Đóng góp chính:** Xử lý toàn bộ lỗi có sẵn (cả lỗi checker lẫn lỗi ẩn phải nhìn ảnh) trên 10 ảnh prelabel `wa11`–`wa20`:
  - Sửa lỗi `E_SEAT_LAYOUT` (`S1 → S3`) và bổ sung người lớn bị thiếu ở `S5` trên `d22_wa11.jpg`.
  - Sửa lỗi thiếu `belt` (`E_SCHEMA`) và sửa nhãn sai lớp từ `person` sang `item` cho thùng carton/túi xách/ba lô trên `d22_wa12.jpg`, `d22_wa16.jpg`, `d22_wa19.jpg`.
  - Xóa box `person` trùng đè nhau (`R_DUP_SEAT`) trên `d22_wa14.jpg`.
  - Sửa sai tuổi `adult → child` + bổ sung `child_seat` trên `d22_wa15.jpg`, và bổ sung đủ 4 trẻ bị bỏ sót trong prelabel ở `d22_wa13.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg`, `d22_wa20.jpg`.
  - Sau khi chạy checker `before`, mở lại CVAT bật `can_review=true` cho cả 5 box trẻ (`wa13, wa15, wa17, wa18, wa20`), chuẩn hóa cờ `occluded=1` cho các box chạm mép ảnh và tinh chỉnh sát khung box `item` tại `wa13` và `wa16`.
- **Kiểm chéo cho thành viên khác:** Kiểm tra bằng mắt phần ảnh trống của TV1 & TV2 (`wa01`–`wa07, wa09, wa10`), xác nhận việc loại bỏ box thừa `S5` ở `wa06`, không bỏ sót trẻ tối ở `wa05`, và đối chiếu đầy đủ các box `child_seat` trống.
- **Ca tiêu biểu đã giải quyết:** `d22_wa13.jpg` và `d22_wa17.jpg` — vừa bổ sung trẻ bị ẩn trong prelabel (`a227a59d85cedf62-b3`, `1de5b86e08166adf-b2`) và bật `can_review=true`, vừa giữ đầy đủ `child_seat` trống ở `S5` (`wa17`) và khung box túi xách ôm sát (`[568.18, 309.87, 821.53, 521.87]` trên `wa13`) khi đối chiếu với bản độc lập của TV4.

## Bằng chứng

- 10 ảnh `d22_wa11.jpg`–`d22_wa20.jpg` trong `exports/before/oms.xml` và `exports/after/oms.xml`.
- Các mục sửa lỗi `R_CHILD_REVIEW_FLAG` và đối chiếu trong `qc/review_log.csv`: `d22_wa11.jpg`, `d22_wa13.jpg` (`a227a59d85cedf62-b3`), `d22_wa15.jpg` (`74ee075b719f8332-b1`), `d22_wa17.jpg` (`1de5b86e08166adf-b2`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b1`), `d22_wa20.jpg` (`693a2f20979fcd5f-b2`).
- Danh sách thành viên và cấu trúc bộ dữ liệu tại `TEAM.md` và `report/team/group_report.md`.

