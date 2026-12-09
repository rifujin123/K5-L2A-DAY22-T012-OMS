# Báo cáo cá nhân Day 22 OMS — Nguyễn Trường Giang (2A202603073)

- **Thành viên:** Nguyễn Trường Giang (`truonggiangbg00-ctrl`)
- **MSSV:** `2A202603073`
- **Nhóm / Ca:** T012 — L2A ca sáng (gói `class-a`: `d22_wa01.jpg`–`d22_wa20.jpg`, nguồn SVIRO Renault Zoe hàng sau, giấy phép CC BY-NC-SA 4.0)
- **Seat map áp dụng:** `config/seat_maps/zoe_rear.json` (`zoe_rear_v1`: chỉ `S3`, `S4`, `S5` là `observable`; `S1`, `S2` là `not_present`)

## Phần việc phụ trách

Vai trò **Gán ảnh trống B** theo bảng phân công tại [README.md](../../README.md) và [TEAM.md](../../TEAM.md):

1. **Gán nhãn OMS (box và thuộc tính `seat`, `age`, `belt`, `can_review`, `occluded`)** từ ảnh trống cho **5 ảnh** (`w06`–`w10`):
   - `d22_wa06.jpg`: 1 `child_seat` (`seat=S3`, `occluded=1`, ghế trẻ em trống).
   - `d22_wa07.jpg`: 1 `child_seat` (`seat=S3`, `occluded=1`, nôi sơ sinh trống).
   - `d22_wa08.jpg`: 1 `child_seat` (`seat=S3`, `occluded=1`), 1 `person` (`seat=S3`, `age=child`, `belt=not_fastened`, `can_review=true`, `occluded=0`), 1 `person` (`seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
   - `d22_wa09.jpg`: 1 `child_seat` (`seat=S3`, `occluded=1`, nôi sơ sinh trống trong vùng tối), 1 `person` (`seat=S5`, `age=adult`, `belt=not_fastened`, `can_review=false`, `occluded=1`).
   - `d22_wa10.jpg`: 2 `item` — 1 thùng carton (`seat=S3`, `occluded=0`) và 1 balo tối màu (`seat=S5`, `occluded=0`).
   - **Tổng OMS:** 9 box trên 5 ảnh (4 `child_seat`, 3 `person`, 2 `item`).

2. **Gán nhãn Pose 17 điểm** (skeleton `person` theo phía ảnh: ID 1 mũi, ID chẵn 2–16 bên phải ảnh, ID lẻ 3–17 bên trái ảnh; kèm thuộc tính `seat`) cho **4 ảnh** (`w08`, `w09`, `w13`, `w20`):
   - `d22_wa08.jpg`: 2 skeleton — trẻ em ở `seat=S3` (14 `visible`, 3 `occluded`, 0 `outside`, `IN_SCOPE`) và người lớn ở `seat=S5` (12 `visible`, 1 `occluded`, 4 `outside` là khớp gối và cổ chân `14–17`, `IN_SCOPE`).
   - `d22_wa09.jpg`: 1 skeleton — người lớn nghiêng phải ở `seat=S5` (6 `visible`: `5, 7, 9, 11, 12, 13`, 1 `occluded`: `6`, 10 `outside`: `1–4, 8, 10, 14–17`, `IN_SCOPE`).
   - `d22_wa13.jpg`: 1 skeleton — trẻ sơ sinh nằm trong nôi ở `seat=S3` (16 `visible`, 1 `occluded`: `5`, 0 `outside`, `IN_SCOPE`).
   - `d22_wa20.jpg`: 1 skeleton — trẻ em ngồi ghế trẻ ở `seat=S5` (16 `visible`, 1 `occluded`: `4`, 0 `outside`, `IN_SCOPE`).
   - **Tổng Pose:** 5 skeleton trên 4 ảnh (5/5 đạt `IN_SCOPE`).

3. **Khởi tạo môi trường gói dữ liệu và task CVAT local:**
   - Khôi phục manifest starter `data/manifests/images.jsonl`, tạo `qc/pack_manifest.jsonl` và `work/images.jsonl` khớp SHA-256 của toàn bộ 20 ảnh `class-a`.
   - Tạo hai task đúng quy cách trên CVAT local (`http://localhost:8080`): `class-a-T012-OMS` (Task #39, 20 ảnh, segment size 5, 4 job; đã nạp sẵn prelabel `work_noisy.xml` cho `w11`–`w20` và bài gán `w06`–`w10`) và `class-a-T012-Pose` (Task #40, 8 ảnh pose, segment size 4, 2 job; đã nạp bài gán `w08`, `w09`, `w13`, `w20`).

## Đóng góp và kiểm chéo

### Đối chiếu thuộc tính `seat` với `viewer1102` trên `w13` và `w20`
- Khi đối chiếu ảnh gốc `d22_wa13.jpg` và `d22_wa20.jpg` với tệp prelabel `data/prelabels/work_noisy.xml`:
  - **`d22_wa13.jpg` (`image_uid=a227a59d85cedf62`):** Prelabel chỉ có `child_seat` ở `S3` và `item` (túi xách) ở `S5`, **cố ý bỏ sót `person` trẻ sơ sinh nằm trong nôi ở `S3`**. Skeleton pose đã được gán với `seat=S3` và đã ghi chú để `viewer1102` bổ sung box `person` (`seat=S3`, `age=child`, `can_review=true`) trong bản OMS cuối.
  - **`d22_wa20.jpg` (`image_uid=693a2f20979fcd5f`):** Prelabel chỉ có hai `child_seat` ở `S3` và `S5`, **cố ý bỏ sót `person` trẻ em ngồi trên ghế trẻ ở `S5`** (ghế `S3` là nôi trống). Skeleton pose đã được gán với `seat=S5` và đã ghi chú để `viewer1102` bổ sung box `person` (`seat=S5`, `age=child`, `can_review=true`) để khớp liên kết `(image_uid, seat)` khi chạy `verify-submission`.

### Các ca khó đã xử lý
1. **`d22_wa09.jpg` — Đối tượng chìm trong vùng tối và tư thế nghiêng sát mép phải:**
   - Ở ảnh gốc, ghế `S3` rất tối và dễ bị tưởng là ghế trống; sau khi tăng sáng/giãn tương phản đã xác nhận có một nôi sơ sinh trống (`child_seat`, `seat=S3`, bbox `[65, 342, 376, 639]`, `occluded=1`).
   - Với người lớn ở `S5`, thân người nghiêng sâu sang mép phải khung hình khiến khuôn mặt (`1–4`) bị cắt khỏi ảnh (`outside=1`), nhưng tai trái ảnh (`ID 5`, `(930, 368)`) và 5 khớp khác (`7, 9, 11, 12, 13`) nhìn rõ, đạt đúng ngưỡng `6 visible + ≥1 mốc đầu` (`IN_SCOPE`); dây an toàn đỏ phía sau lưng ghế S5 rủ thẳng không thắt nên gán `belt=not_fastened`.
2. **`d22_wa10.jpg` — Vật thể tối màu trên `S5`:**
   - Ngoài thùng carton dễ thấy ở `S3` (`[149, 373, 399, 553]`), kiểm tra tăng sáng cho thấy còn một balo tối màu đặt trên `S5` (`item`, `seat=S5`, `[577, 380, 763, 525]`, `occluded=0`).
3. **`d22_wa08.jpg` — Gắn cờ `can_review` cho trẻ và phân biệt tay áo/tapi cửa trên Pose:**
   - Gán đầy đủ `child_seat` và `person` (`age=child`, `belt=not_fastened`, bật `can_review=true`) ở `S3` để tránh lỗi cảnh báo `R_CHILD_REVIEW_FLAG`; với người lớn ở `S5`, căn chỉnh lại khuỷu phải ảnh (`ID 8`, `(816, 418)`) vào đúng tay áo len đỏ thay vì nền tapi cửa màu cam, đồng thời đánh dấu 4 khớp ngoài khung dưới (`14–17`) là `outside=1`.

### Ghi nhận công cụ hỗ trợ (theo `RULES.md`)
- Sử dụng trợ lý AI và script Python cục bộ (`Pillow`/`NumPy`) để tăng sáng vùng tối, phủ lưới tọa độ và vẽ kiểm chứng trực quan box/skeleton trước khi nạp lên CVAT local; mọi tọa độ, thuộc tính `seat`/`age`/`belt`/`can_review` và trạng thái khớp `visible`/`occluded`/`outside` đều đã được kiểm đối chiếu trực tiếp trên ảnh gốc và trên giao diện CVAT.

### Kết quả kiểm chéo của Reviewer
- **wa08:** ảnh xác nhận trẻ S3 và `can_review=true`; checker báo `R_PENDING` dự kiến. Belt/harness của trẻ chưa đủ căn cứ để Reviewer chốt, cần người gán đối chiếu lại ảnh; mục đang open.
- **wa09:** ảnh xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible cùng mốc đầu ID 5, đạt IN_SCOPE. Nhận định này đã ghi confirmed trong review log.
- **wa10:** ảnh xác nhận balo S5 là item riêng ngoài thùng carton S3; hai box tách riêng phù hợp. Đã ghi confirmed trong review log.
- **wa13/wa20:** ảnh xác nhận trẻ sơ sinh ở S3 và trẻ ở S5; hai skeleton đạt IN_SCOPE. Handoff OMS Bùi hiện có person `age=child`, `can_review=true` cùng seat S3/S5; Mạnh cũng có person S3 ở wa13. Reviewer đã chấp nhận trạng thái occluded cho wa13 S3 ID12 và wa20 S5 ID13 theo handoff pose after Mạnh. Các nhãn cá nhân đã có; dòng review liên kết vẫn open đến khi ghép và kiểm XML nhóm.

### Phản hồi kiểm chéo QC và cập nhật bản sau review (09/12/2026)
- **Xác nhận bằng chứng `belt/harness` trên `d22_wa08.jpg`:**
  - **Trẻ em `S3` (`person`, `age=child`, `can_review=true`):** Đã kiểm tra ảnh gốc phóng to và đối chiếu chính mẫu ghế trẻ em họa tiết xanh kim cương khi **trống** trên `d22_d03.jpg` (`S3`) và `d22_wa16.jpg` (`S5`). Kết quả cho thấy mẫu ghế booster xanh này **không có dây đai harness 5 điểm tích hợp** (khác với mẫu ghế nỉ đỏ-đen có dây harness rủ xuống ở `d22_wa04.jpg` và `d22_wa06.jpg`). Với ghế booster không có harness, dây an toàn áp dụng là dây đỏ 3 điểm của xe; trên `d22_wa08.jpg`, dây đỏ ghế `S3` **rủ thẳng nguyên trạng phía sau ghế** (chốt cài nằm yên ở trụ ghế bên trái `x≈195, y≈315`) và toàn bộ vùng vai–ngực áo sọc dọc của trẻ quan sát rõ không có dây chéo vai–hông lẫn dây đai harness nào. Theo `docs/GUIDELINE.md`, Giang xác nhận giữ **`belt=not_fastened`** (trùng khớp với lượt độc lập của Mạnh `2A202603079`, bản gộp `exports/after/oms.xml`, và nhất quán với các ảnh trẻ ngồi cùng mẫu ghế booster xanh `wa15`/`wa17`/`wa20`).
  - **Người lớn `S5` (`person`, `age=adult`):** Toàn bộ vùng vai, ngực áo len đỏ và hông quần quan sát rõ, không có dây chéo vai–hông → giữ **`belt=not_fastened`**.
- **Áp dụng các quyết định adjudication của Reviewer và chuẩn hóa cờ `occluded` vào bản `after`:**
  - **OMS `d22_wa06.jpg`, `d22_wa07.jpg`, `d22_wa09.jpg` (`child_seat` trống `S3`):** Đổi `occluded=0` trong `exports/personal/2A202603073/after/oms.xml` và `exports/after/oms.xml` theo nguyên tắc Reviewer đã chốt (chỉ bị cắt bởi mép ảnh dưới `ybr=639`, không có trẻ hay vật thể khác che khuất; đồng nhất với tất cả ghế trẻ trống khác của nhóm ở `wa16`, `wa17` S5, `wa18` S5, `wa20` S3). Riêng `d22_wa08.jpg` `child_seat` `S3` giữ `occluded=1` vì có trẻ ngồi đè lên che phần lớn ghế.
  - **OMS `d22_wa08.jpg` adult `S5`:** Đổi `occluded=0` theo quyết định của Reviewer (bị cắt bởi mép khung không phải vật che), khớp với `exports/after/oms.xml`.
  - **Pose `d22_wa08.jpg` child `S3`:** Áp dụng `ID 7 = occluded (244, 350)` và giữ `ID 12 = visible (308, 422)` theo adjudication Reviewer; đồng thuận với lượt after của Mạnh đặt `ID 1 (mũi) = occluded (268, 324)` cùng `ID 2 (mắt phải ảnh) = occluded (281, 312)` do đầu cúi và tóc mái che mờ vùng mặt trên (còn 12 điểm `visible` + mốc đầu → vẫn đạt `IN_SCOPE`).
  - **Pose `d22_wa13.jpg` child `S3` (`ID 12`) và `d22_wa20.jpg` child `S5` (`ID 13`):** Áp dụng `occluded` tại `(281, 544)` và `(652, 430)` theo adjudication của Reviewer, khớp hoàn toàn với `exports/after/pose.xml`.
  - **Đối chiếu bản gộp nhóm (`exports/after/oms.xml`, `exports/after/pose.xml`):** Cả `wa13` (`S3`) và `wa20` (`S5`) đã có box `person` khớp `seat` với pose; kiểm tra cấu trúc bản after cá nhân và `validate_submission` của nhóm đều đạt **0 `ERROR`**. Trạng thái các dòng QC của `quangts2531` trong `qc/review_log.csv` vẫn giữ `open` để Reviewer duyệt và đóng.

## Bằng chứng

| Ảnh | `image_uid` | Phần gán | Mã annotation (normalize) / CVAT ID | Ghi chú kiểm tra |
|---|---|---|---|---|
| `d22_wa06.jpg` | `27536920911a2cff` | OMS (Job #38, frame 5) | `27536920911a2cff-b1` (`child_seat`, `S3`) | 0 ERROR, 0 REVIEW |
| `d22_wa07.jpg` | `22da5db6e05d25b9` | OMS (Job #38, frame 6) | `22da5db6e05d25b9-b1` (`child_seat`, `S3`) | 0 ERROR, 0 REVIEW |
| `d22_wa08.jpg` | `2e0451039b057f52` | OMS (Job #38, frame 7) & Pose (Job #42, frame 4) | OMS: `-b1` (`child_seat` S3), `-b2` (`person` child S3, `belt=not_fastened`, `can_review=true`), `-b3` (`person` adult S5, `occluded=0` ở bản after); Pose: `-p1` (S3, CVAT #19, after: 12 visible/5 occluded), `-p2` (S5, CVAT #1) | 0 ERROR; 1 REVIEW hợp lệ `R_PENDING` ở `-b2`; 2/2 pose `IN_SCOPE` |
| `d22_wa09.jpg` | `bfbfd55b1e3ce714` | OMS (Job #38, frame 8) & Pose (Job #42, frame 5) | OMS: `-b1` (`child_seat` S3), `-b2` (`person` adult S5); Pose: `-p1` (S5, CVAT #37) | 0 ERROR, 0 REVIEW; pose `IN_SCOPE` (6 visible, 1 occluded, 10 outside) |
| `d22_wa10.jpg` | `97140d707cb88cbb` | OMS (Job #38, frame 9) | `97140d707cb88cbb-b1` (`item` S3), `-b2` (`item` S5) | 0 ERROR, 0 REVIEW |
| `d22_wa13.jpg` | `a227a59d85cedf62` | Pose (Job #42, frame 6) | `a227a59d85cedf62-p1` (`person`, `seat=S3`, CVAT #55, after: ID12 occluded `(281,544)`) | 0 ERROR; `IN_SCOPE` (15 visible, 2 occluded); đã khớp box `person` S3 trong `exports/after/oms.xml` |
| `d22_wa20.jpg` | `693a2f20979fcd5f` | Pose (Job #42, frame 7) | `693a2f20979fcd5f-p1` (`person`, `seat=S5`, CVAT #73, after: ID13 occluded `(652,430)`) | 0 ERROR; `IN_SCOPE` (15 visible, 2 occluded); đã khớp box `person` S5 trong `exports/after/oms.xml` |

- **Task CVAT local:** `http://localhost:8080/tasks/39` (`class-a-T012-OMS`, Job #38: frames 5–9) và `http://localhost:8080/tasks/40` (`class-a-T012-Pose`, Job #42: frames 4–7).
- **Bản xuất bàn giao cá nhân (đã bỏ metadata CVAT):** bản ban đầu [oms.xml](../../exports/personal/2A202603073/oms.xml), [pose.xml](../../exports/personal/2A202603073/pose.xml); bản sau phản hồi QC [after/oms.xml](../../exports/personal/2A202603073/after/oms.xml), [after/pose.xml](../../exports/personal/2A202603073/after/pose.xml).
- **Bản gộp nhóm đã đối chiếu:** [exports/after/oms.xml](../../exports/after/oms.xml) và [exports/after/pose.xml](../../exports/after/pose.xml).
- **Nhật ký review / đối chiếu:** [qc/review_log.csv](../../qc/review_log.csv) (đã bổ sung bằng chứng `belt/harness` `d22_wa08.jpg`, đồng thuận `ID 1/2/7/12` `d22_wa08.jpg` và xác nhận ghép `d22_wa13.jpg`/`d22_wa20.jpg`).
- **Manifest gói đề đã xác thực SHA-256 (20/20 ảnh khớp):** [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl).
