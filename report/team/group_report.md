# Báo cáo nhóm Day 22 OMS — Nhóm 11

## Seat map và bộ dữ liệu

- **Lớp / Ca / Gói đề:** K5 L2 — ca sáng, gói `class-a` gồm 20 ảnh bài làm `d22_wa01.jpg`–`d22_wa20.jpg` (kích thước gốc `960×640`), cài qua `python -m oms_lab install-pack` và kiểm toàn vẹn SHA-256 theo [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl).
- **Phạm vi ảnh áp dụng:**
  - 4 ảnh calibration (`d22_c01`–`d22_c04`) làm chung đầu buổi để thống nhất quy ước, không nộp.
  - 20 ảnh OMS: 10 ảnh trống (`wa01`–`wa10`) và 10 ảnh sửa từ prelabel nhiễu `work_noisy.xml` (`wa11`–`wa20`).
  - 8 ảnh Pose 17 (`pose_required=true`): `d22_wa01`, `wa03`, `wa04`, `wa05`, `wa08`, `wa09`, `wa13`, `wa20`.
  - Gán độc lập Lượt 2 (task CVAT riêng, không mở nhãn Lượt 1): 5 ảnh OMS (`wa08, wa11, wa13, wa15, wa17`) và 3 ảnh Pose (`wa08, wa13, wa20`).
- **Seat map áp dụng (`config/seat_maps/zoe_rear.json`, mã `zoe_rear_v1`):** Camera nhìn hàng ghế sau của xe Renault Zoe. `S1` (ghế lái) và `S2` (ghế phụ trước) có trạng thái `not_present` (không nhìn thấy, gán vào sẽ báo `E_SEAT_LAYOUT`). Ba ghế quan sát được là `S3` (trái ảnh), `S4` (giữa băng sau, trống trong các ảnh này) và `S5` (phải ảnh). Vị trí ghế xác định theo vị trí hông đặt lên bệ ghế.
- **Nguồn dữ liệu và giấy phép:** Tập ảnh render tổng hợp SVIRO (Renault Zoe, tập train, `capture_kind=synthetic`, không có hành khách hay trẻ thật) do DFKI / SVIRO công bố theo giấy phép **CC BY-NC-SA 4.0** ([data/licenses/SVIRO.md](../../data/licenses/SVIRO.md)). Nhóm giữ toàn bộ JPEG gói lớp, `work_noisy.xml` và thông tin tài khoản ngoài fork public, đồng thời gỡ bỏ toàn bộ khối `<meta>` khỏi 4 tệp XML nộp bài.

---

## Before/after và ca khó

### Tổng hợp so sánh `before` → `after`

| Chỉ số (`oms_lab check`) | `exports/before` | `exports/after` | Ghi chú thay đổi |
|---|---:|---:|---|
| Số ảnh OMS / Pose | 20 / 8 | 20 / 8 | Khớp 100% manifest (`960×640`) |
| Số box OMS / skeleton Pose | 41 / 10 | 41 / 10 | `after`: xóa 1 box thừa (`wa06` S5) & bổ sung 1 `child_seat` sót (`wa09` S3) |
| `ERROR` | 0 | **0** | Qua toàn bộ luật schema, bbox, seat layout, pose IDs/geom |
| `R_CHILD_REVIEW_FLAG` | 7 | **0** | Đã bật `can_review=true` cho cả 8/8 box `age=child` |
| `R_PENDING` (`can_review=true`) | 1 | 8 | Đúng 8 box trẻ tại `wa04, wa05, wa08, wa13, wa15, wa17, wa18, wa20` |
| `R_SCOPE` (`UNCERTAIN_SCOPE`) | 0 | 2 | `d22_wa03.jpg` (`9a8d59567e9aa209-p2`) và `d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`) |

### Đối chiếu hai lượt gán độc lập (Lượt 1 vs Lượt 2 của Nguyễn Thái Đức — TV4) và xử lý của trọng tài (Trương Thành Đức — TV1)

- **Bất đồng quy ước seat map (`d22_wa08`, `wa11`, `wa13`, `wa15`, `wa17`, `wa20`):** TV4 gán ngược `S3 ↔ S5` theo hướng người ngồi trong xe thay vì theo phía ảnh, và quên đổi `seat` mặc định `S3` trên skeleton `S5` ở `wa08` và `wa20`. Trọng tài đối chiếu [zoe_rear.json](../../config/seat_maps/zoe_rear.json) và chốt giữ mã ghế theo Lượt 1 (`S3` trái ảnh, `S5` phải ảnh).
- **Bất đồng nhãn `belt` tại `d22_wa11.jpg`:** Lượt 1 (TV3) giữ `belt=unknown` theo prelabel; TV4 gán `belt=not_fastened` cho cả hai người `S3` và `S5`. Đối chiếu ảnh thấy rõ vùng ngực `S3` không có dây chéo và dây an toàn đỏ phía `S5` treo thẳng không cài → **chốt `not_fastened` theo TV4**.
- **Bất đồng số box và độ khít box:**
  - `d22_wa17.jpg`: TV4 bỏ sót `child_seat` trống ở `S5` (2 box so với 3 box của TV3) → **chốt giữ đủ 3 box theo Lượt 1 (TV3)**.
  - `d22_wa13.jpg`: box `item` (`S5`, túi xách) giữa TV3 và TV4 chỉ đạt `IoU = 0.590` do box TV4 kéo thừa xuống phần đệm ghế (`ybr = 618.3`) → **chốt giữ box ôm sát túi của TV3** (`[568.18, 309.87, 821.53, 521.87]`).
- **Bất đồng Pose (`d22_wa08`, `wa13`, `wa20`):** TV2 và TV4 trùng số lượng người nhưng ở `wa20` TV4 lệch điểm `8, 10` ra thành ghế → giữ bản Pose của TV2; ở `wa08` S5 chuyển điểm `14, 15` (mới ở đùi sát mép dưới) sang `outside=1`.

### Các ca lỗi soi mắt & ca Pose chưa đủ / giáp ranh scope

1. **Lỗi nặng phát hiện khi kiểm chéo mắt (đã sửa hoàn toàn trong `exports/after`):**
   - `d22_wa06.jpg`: xóa box thừa `child_seat` vẽ nhầm lên ghế xe trống ở `S5`.
   - `d22_wa09.jpg`: tăng sáng phát hiện và bổ sung nôi sơ sinh trống (`child_seat`, `S3`, `occluded=1`) ẩn trong bóng tối; kéo mở rộng box `person` `S5` từ `ybr=516.2` xuống `ybr=640.0` (tránh cắt cụt cẳng tay và 2 chân).
   - `d22_wa04.jpg`: bật `can_review=true` cho trẻ `S3` (`7fceb871ac636a18-b2`), mở rộng cạnh trái `child_seat` (`xtl: 40.51 → 26.00`) và `person` (`xtl: 14.08 → 6.00`).
   - `d22_wa03.jpg` (`9a8d59567e9aa209-p2`): sửa lỗi đặt nhầm điểm chân `15, 17` lên cánh tay áo xám; chỉnh đúng chuỗi vai–khuỷu–cổ tay (`6, 8, 10` và `7, 9, 11`) và đặt `14–17` sang `outside=1`.
   - `d22_wa05.jpg` (`ccd364e53932983f-p1`): sửa lỗi đảo chiều chẵn/lẻ do em bé nằm ngược trong nôi sơ sinh (chốt số chẵn `6, 12, 14, 16` bên phải ảnh và số lẻ `7, 13, 15, 17` bên trái ảnh).
2. **Bằng chứng các ca Pose chưa đủ / giáp ranh scope (giữ nguyên box OMS theo Guideline):**
   - **`d22_wa03.jpg` (`9a8d59567e9aa209-p2`, `S3` — `UNCERTAIN_SCOPE`, checker báo `R_SCOPE`):** Người lớn cúi và quay úp mặt về phía cửa trái nên toàn bộ 5 mốc đầu `1–5` đều `occluded`, chân cắt dưới mép (`14–17` `outside`), chỉ còn **5 điểm `visible`** (`6, 8, 10, 11, 12`). Nhóm giữ skeleton để phục vụ Coach chấm tay và không xóa box OMS.
   - **`d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`, `S5` — `UNCERTAIN_SCOPE`, checker báo `R_SCOPE`):** Người lớn cúi mạnh sang mép phải khung ảnh làm mặt (`1–4`) và tay phải ảnh (`6, 8, 10`) bị khuất/cắt ngoài khung, chân cắt dưới mép (`14–17` `outside`), chỉ còn **5 điểm `visible`** (`5` tai trái ảnh, `7, 9, 12, 13`). Nhóm giữ nguyên box OMS và ghi nhận lý do trong review log.
   - **`d22_wa05.jpg` (`ccd364e53932983f-p1`, `S3` — `OUT_OF_SCOPE` về đầu):** Ảnh rất tối, em bé nằm ngược trong nôi sơ sinh; khi tăng sáng chỉ quan sát được 6 điểm thân dưới (`12–17` `visible`) và ước lượng 2 vai (`6, 7` `occluded`), còn toàn bộ vùng đầu (`1–5`) và hai tay (`8–11`) chìm hoàn toàn trong bóng đen không đủ căn cứ định vị nên đặt `outside=1`. Không bỏ sót box `person` (`age=child`, `can_review=true`) trong OMS.

---

## QC và quyết định bàn giao

- **Tài liệu bằng chứng QC:**
  - Phiếu QC 4 (8 mục): [qc/qc_form.csv](../../qc/qc_form.csv) — **8/8 mục đạt `yes`** (người kiểm: Nguyễn Thái Đức).
  - Nhật ký review & đối chiếu: [qc/review_log.csv](../../qc/review_log.csv) — **12 mục đã xử lý (`fixed`)** (người chốt: Trương Thành Đức).
- **Tóm tắt kiểm định bản cuối (`exports/after/`):**
  - Đủ 20 ảnh OMS với 41 box (`20 person` = 12 `adult` + 8 `child`, `15 child_seat` gồm 7 ghế trống, `6 item` cạnh ngắn nhỏ nhất `182.5 px`) và 8 ảnh Pose với 10 skeleton khớp 100% `(image, seat)` với box `person`.
  - `oms_lab check --fail-on-confirmed-errors` trả về `0 ERROR` và `0 R_CHILD_REVIEW_FLAG`; toàn bộ 10 cảnh báo `REVIEW` (8 `R_PENDING` của trẻ + 2 `R_SCOPE` của `wa03` S3, `wa09` S5) đều đã được xác minh trên ảnh gốc và ghi lý do.
  - Nhãn `belt` (`19 not_fastened`, `1 unknown` ở `wa05`, `0 R_BELT_OCC`) đã được đối chiếu bằng mắt và giải thích rõ trong phiếu QC (do gold SVIRO để `belt_adjudicated=false`).
- **Quyết định bàn giao đề xuất:** **Release**
  - **Căn cứ theo [RUBRIC.md](../../RUBRIC.md#release-hold-và-rework):** Không còn lỗi cấu trúc/schema (`ERROR = 0`), không còn lỗi bỏ sót hay gán sai lớp/tuổi cho trẻ (đã rà mắt toàn bộ 20 ảnh kể cả ảnh tối `wa05`, `wa09`, `wa13`, `wa16`), không có chuỗi ≥ 3 lỗi lặp kiểu sau khi sửa toàn bộ 12 mục trong `review_log.csv`, phiếu QC 4 hoàn thiện đủ 8/8 mục có bằng chứng và các ca pose giáp ranh scope đều đã giải trình đầy đủ. *(Tỷ lệ lỗi box `n_bad/n` chính thức trên gold sẽ do Coach chấm bằng gold riêng của ca sáng `class-a`.)*

---

## Phân công và lệnh chạy lại

- **Bảng phân công & báo cáo từng thành viên:** xem [TEAM.md](../../TEAM.md) và 4 báo cáo cá nhân:
  - [2A202603034_TruongThanhDuc.md](2A202603034_TruongThanhDuc.md) (TV1 — Trưởng nhóm / Adjudicator)
  - [2A202603265_PhamDucViet.md](2A202603265_PhamDucViet.md) (TV2 — Annotator Job 2 & Pose Job 2)
  - [2A202603261_TranTrongHoangVu.md](2A202603261_TranTrongHoangVu.md) (TV3 — Sửa Prelabel `wa11`–`wa20`)
  - [2A202603293_NguyenThaiDuc.md](2A202603293_NguyenThaiDuc.md) (TV4 — Double Annotator & QC4 Lead)
- **Công cụ & nguồn tham khảo đã dùng (theo [RULES.md](../../RULES.md)):** CVAT local (CVAT for images 1.1), bộ công cụ `oms_lab` của repo đề, và hỗ trợ AI (Antigravity) để giải thích lệnh CLI, chạy kịch bản đọc/đối chiếu XML và kiểm tra đồng bộ định dạng; cả 4 thành viên đã trực tiếp gán nhãn trên CVAT, đối chiếu trên ảnh gốc và chịu trách nhiệm về nhãn cuối cùng.

### Lệnh chạy lại kiểm tra (PowerShell từ gốc repo, sau khi kích hoạt `.venv`)

```powershell
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m oms_lab preflight --config config/lab.yaml

# Chuẩn hóa và kiểm tra bản before
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
.\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml

# Chuẩn hóa, kiểm tra bản after và so sánh before/after
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
.\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# Gỡ metadata CVAT và nghiệm thu toàn bộ bài nộp
.\.venv\Scripts\python.exe -m oms_lab strip-metadata
.\.venv\Scripts\python.exe -m oms_lab verify-submission
```
