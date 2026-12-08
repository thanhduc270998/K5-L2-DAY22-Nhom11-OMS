# Báo cáo nhóm Day 22 OMS — Nhóm 11

## Seat map và bộ dữ liệu

Nhóm 11 học lớp K5 L2 ca sáng, làm trên bộ đề `class-a` gồm 20 ảnh `d22_wa01.jpg` đến `d22_wa20.jpg` (kích thước `960×640`). Cả nhóm đã cài gói ảnh qua lệnh `install-pack`, giữ nguyên tệp kiểm toàn vẹn [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl) và làm chung 4 ảnh calibration (`d22_c01`–`d22_c04`) đầu buổi để thống nhất cách vẽ trước khi chia nhau làm bài. Trong 20 ảnh bài làm có 10 ảnh trống (`wa01`–`wa10`), 10 ảnh sửa từ prelabel nhiễu `work_noisy.xml` (`wa11`–`wa20`), 8 ảnh gán Pose 17 (`wa01, wa03, wa04, wa05, wa08, wa09, wa13, wa20`), cùng phần gán độc lập lượt hai trên 5 ảnh OMS (`wa08, wa11, wa13, wa15, wa17`) và 3 ảnh Pose (`wa08, wa13, wa20`).

Camera trong bộ ảnh nhìn thẳng hàng ghế sau xe Renault Zoe nên nhóm áp dụng seat map `zoe_rear_v1` ([config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json)). Theo đó, `S1` và `S2` thuộc hàng ghế trước không thấy trên ảnh (`not_present`, không gán); ba ghế hợp lệ là `S3` bên trái ảnh, `S4` ở giữa (trống trong cả 20 ảnh này) và `S5` bên phải ảnh, tính theo chỗ hông đặt trên bệ ghế.

Dữ liệu là ảnh render tổng hợp từ bộ SVIRO (DFKI), không có hành khách hay trẻ thật, phát hành theo giấy phép **CC BY-NC-SA 4.0** ([data/licenses/SVIRO.md](../../data/licenses/SVIRO.md)). Nhóm chỉ đẩy các tệp nhãn XML và hồ sơ QC lên fork public, không commit ảnh JPEG của lớp hay `work_noisy.xml`, và đã chạy `strip-metadata` để bỏ sạch thẻ `<meta>` khỏi cả bốn file XML.

## Before/after và ca khó

Sau khi gom bài gán lượt đầu của ba thành viên (TV1, TV2, TV3) vào `exports/before/` và chạy `oms_lab check`, bản `before` có 20 ảnh OMS (41 box), 8 ảnh Pose (10 skeleton), 0 `ERROR` nhưng có 8 cảnh báo `REVIEW`, trong đó 7 box trẻ chưa bật `can_review=true` (`R_CHILD_REVIEW_FLAG` tại `wa04, wa08, wa13, wa15, wa17, wa18, wa20`) và 1 `R_PENDING` tại `wa05`. Sang bản `after`, số `ERROR` giữ ở 0 và toàn bộ 7 cảnh báo `R_CHILD_REVIEW_FLAG` đã hết; 10 cảnh báo `REVIEW` còn lại gồm đúng 8 mục `R_PENDING` của 8 trẻ đã bật `can_review=true` và 2 mục `R_SCOPE` của hai ca Pose cúi/quay người.

Khi đối chiếu trực tiếp bằng mắt trên ảnh gốc giữa bản `before` và `after`, nhóm phát hiện và sửa được khá nhiều lỗi thực tế mà checker không tự bắt được:

- `d22_wa06.jpg`: bản đầu của Việt (TV2) vẽ nhầm thêm một box `child_seat` ở ghế `S5` lên phần ghế trống của xe. Nhóm đã xóa box thừa này, chỉ giữ `child_seat` trống bên `S3`.
- `d22_wa09.jpg`: góc trái ảnh rất tối nên lượt đầu bị sót một nôi sơ sinh trống (`child_seat`, `S3`), còn box `person` ở `S5` bị cắt ngắn ở `ybr=516.2` làm mất cánh tay và hai chân. Sau khi kéo tăng sáng trên CVAT, TV2 đã vẽ bổ sung `child_seat` ở `S3` (`occluded=1`) và kéo box `person` `S5` xuống sát mép dưới `ybr=640.0`.
- `d22_wa04.jpg`: bật `can_review=true` cho bé ở `S3` (`7fceb871ac636a18-b2`), kéo rộng cạnh trái box `child_seat` từ `xtl=40.51` ra `26.00` để ôm hết thành ghế, kéo cạnh trái box `person` ra `6.00` cho trọn mũi giày, và chỉnh lại điểm cổ tay `10` bị đặt trùng khuỷu tay `8`.
- `d22_wa03.jpg`: ở bản đầu, người áo xám bên `S3` (`9a8d59567e9aa209-p2`) bị chấm nhầm điểm gối/cổ chân `15, 17` lên cánh tay áo xám; sang bản `after` đã sửa lại đúng chuỗi vai–khuỷu–cổ tay (`6, 8, 10` và `7, 9, 11`), đồng thời chuyển 4 điểm chân `14–17` của cả hai người sang `outside=1` vì ảnh chỉ thấy tới đùi.
- `d22_wa05.jpg`: em bé nằm ngược trong nôi sơ sinh nên lúc vẽ lần đầu (`ccd364e53932983f-p1`) bị lộn chiều số chẵn/lẻ. Nhóm đã đổi lại đúng quy ước phía ảnh (chẵn `6, 12, 14, 16` bên phải ảnh; lẻ `7, 13, 15, 17` bên trái ảnh) và bật `occluded=1` cho cả hai box.

Về phần đối chiếu hai lượt độc lập, Thái Đức (TV4) gán riêng 5 ảnh OMS và 3 ảnh Pose trên task trống rồi gửi Thành Đức (TV1 — người không gán các ảnh này ở cả hai lượt) đứng ra so sánh và chốt:

- Ở cả 5 ảnh OMS (`wa08, wa11, wa13, wa15, wa17`) và 2 ảnh Pose (`wa08, wa20`), Thái Đức bị ngược mã ghế `S3` với `S5` do quen nhìn theo hướng người ngồi trong xe (và quên đổi thuộc tính mặc định `seat=S3` cho skeleton `S5` trên `wa08`, `wa20`). Đối chiếu lại với `zoe_rear_v1`, trọng tài chốt giữ mã ghế theo lượt 1 (`S3` trái ảnh, `S5` phải ảnh).
- Trên `d22_wa11.jpg`, lượt 1 của Hoàng Vũ (TV3) để nguyên `belt=unknown` từ prelabel, còn bản độc lập của Thái Đức gán `belt=not_fastened` cho cả hai người. Soi lại ảnh thấy ngực người `S3` rõ không có dây chéo và dây đỏ bên `S5` đang treo thẳng dọc trụ cửa nên nhóm chốt đổi sang `not_fastened` theo Thái Đức.
- Trên `d22_wa17.jpg`, bản Thái Đức thiếu `child_seat` trống bên `S5` nên giữ đủ 3 box của TV3. Trên `d22_wa13.jpg`, box túi xách `item` ở `S5` giữa hai bản chỉ trùng `IoU = 0.590` vì bản TV4 kéo thừa xuống phần đệm ghế (`ybr=618.3`), nên nhóm giữ box ôm sát túi của TV3 (`[568.18, 309.87, 821.53, 521.87]`). Với Pose `d22_wa20.jpg`, bản TV4 bị lệch điểm `8, 10` ra ngoài tay ghế nên nhóm giữ bản Pose của TV2.

Trong 10 skeleton Pose ở bản cuối có 3 ca chưa đủ hoặc nằm sát ranh giới scope (nhóm đều giữ nguyên box OMS theo đúng guideline):

1. `d22_wa03.jpg` (`9a8d59567e9aa209-p2`, `S3` — `UNCERTAIN_SCOPE`, checker báo `R_SCOPE`): người ngồi quay úp mặt về phía cửa trái nên 5 mốc đầu `1–5` đều bị khuất (`occluded`), hai chân bị cắt dưới mép (`14–17` `outside`), chỉ còn 5 điểm `visible` (`6, 8, 10, 11, 12`).
2. `d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`, `S5` — `UNCERTAIN_SCOPE`, checker báo `R_SCOPE`): người ngồi cúi hẳn sang mép phải khung ảnh làm mặt (`1–4`) và tay phải ảnh (`6, 8, 10`) bị khuất/cắt, chân `14–17` ngoài khung, chỉ còn 5 điểm `visible` là tai `5` và `7, 9, 12, 13`.
3. `d22_wa05.jpg` (`ccd364e53932983f-p1`, `S3` — thiếu mốc đầu nên checker xếp `OUT_OF_SCOPE`): ảnh tối nặng, khi kéo sáng chỉ nhìn rõ 6 điểm thân dưới `12–17` (`visible`) và đoán được hai vai `6, 7` (`occluded`); toàn bộ phần đầu `1–5` và tay `8–11` chìm hẳn trong bóng đen không có căn cứ chấm nên nhóm đặt `outside=1` nhưng vẫn giữ đủ box `person` (`age=child`, `can_review=true`) bên OMS.

## QC và quyết định bàn giao

Phiếu QC 4 và nhật ký đối chiếu của nhóm nằm tại [qc/qc_form.csv](../../qc/qc_form.csv) (8/8 câu đều `yes`, người kiểm: Nguyễn Thái Đức) và [qc/review_log.csv](../../qc/review_log.csv) (12 vấn đề đã ghi lý do và xử lý xong ở trạng thái `fixed`, người chốt: Trương Thành Đức).

Trên `exports/after/oms.xml` hiện có 41 box gồm 20 `person` (12 người lớn, 8 trẻ em), 15 `child_seat` (trong đó có 7 ghế trẻ trống tại `wa06 S3`, `wa07 S3`, `wa09 S3`, `wa16 S5`, `wa17 S5`, `wa18 S5`, `wa20 S3`) và 6 `item` đều là hộp hoặc túi/ba lô có cạnh ngắn nhỏ nhất `182.5 px`. Cả 8 box trẻ đều đã bật `can_review=true`, không có box nào chạm mép khung mà quên bật `occluded=1`. Về `belt`, 19 người có bằng chứng rõ không cài dây (`not_fastened`) và 1 ca quá tối ở `wa05` để `unknown` (`0` cảnh báo `R_BELT_OCC`). Toàn bộ 10 skeleton trong `exports/after/pose.xml` đều mang nhãn `person` và khớp đúng ghế với box `person` tương ứng trong `oms.xml`.

Từ kết quả chạy checker (`n_error = 0`, `0 R_CHILD_REVIEW_FLAG`), đối chiếu 2 lượt độc lập và rà mắt đủ 20 ảnh, nhóm đề xuất **Release**. Lý do là nhóm đã xử lý hết lỗi cấu trúc, không bỏ sót hay gán sai lớp/tuổi cho trẻ (kể cả ca tối như `wa05`, `wa09`, `wa13`), không còn lỗi lặp lại sau vòng sửa, phiếu QC 4 có bằng chứng đủ 8 mục và các ca Pose thiếu điểm nhìn thấy đều đã ghi rõ nguyên nhân. Tỷ lệ lỗi `n_bad/n` chính thức trên gold sẽ do Coach chấm theo bộ gold riêng của ca sáng `class-a`; phần `belt` gold chưa có nhãn duyệt (`belt_adjudicated=false`) nên nhóm trình bày bằng chứng quan sát trực tiếp trong phiếu QC 4.

## Phân công và lệnh chạy lại

Chi tiết chia việc của 4 thành viên xem ở [TEAM.md](../../TEAM.md) và 4 báo cáo cá nhân:

- [2A202603034_TruongThanhDuc.md](2A202603034_TruongThanhDuc.md) — Trương Thành Đức (TV1)
- [2A202603265_PhamDucViet.md](2A202603265_PhamDucViet.md) — Phạm Đức Việt (TV2)
- [2A202603261_TranTrongHoangVu.md](2A202603261_TranTrongHoangVu.md) — Trần Trọng Hoàng Vũ (TV3)
- [2A202603293_NguyenThaiDuc.md](2A202603293_NguyenThaiDuc.md) — Nguyễn Thái Đức (TV4)

Trong quá trình làm, nhóm dùng CVAT chạy cục bộ, bộ công cụ `oms_lab` của bài lab, và có dùng AI để hỏi lệnh CLI cũng như hỗ trợ so nhanh file XML giữa các thành viên; toàn bộ nhãn trên ảnh đều do nhóm tự mở kiểm lại bằng mắt và chịu trách nhiệm.

Các lệnh PowerShell dùng để chạy lại kiểm tra từ gốc repo (sau khi cài gói `class-a` và kích hoạt `.venv`):

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m oms_lab preflight --config config/lab.yaml

.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
.\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml

.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
.\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare

.\.venv\Scripts\python.exe -m oms_lab strip-metadata
.\.venv\Scripts\python.exe -m oms_lab verify-submission
```
