# Kế hoạch chi tiết Reviewer và QC — Day 22 OMS

**Nhóm/ca:** T012, L2A ca sáng, gói class-a
**Phạm vi ảnh:** d22_wa01.jpg–d22_wa20.jpg; pose trên 8 ảnh được chỉ định
**Reviewer theo README:** quangts2531
**Mục tiêu:** đối chiếu các lượt gán độc lập, chốt nhãn cuối, hoàn thiện bằng chứng QC và đưa ra đề xuất bàn giao có căn cứ.

> Tích vào ô chỉ khi có bằng chứng hoàn thành trong ảnh, CVAT, tệp đầu ra hoặc báo cáo. Các mục đã tích bên dưới đều ghi rõ phạm vi; mục chưa tích vẫn đang chờ xử lý.

## 1. Kết quả đọc repo và trạng thái hiện tại

- README giao Reviewer việc đối chiếu hai lượt gán, xử lý bất đồng, điền phiếu QC và review log, chạy checker, rồi đề xuất Release, Hold hoặc Rework.
- Seat map Zoe hàng sau chỉ có S3 (trái ảnh), S4 (giữa) và S5 (phải ảnh). S1 và S2 không nhìn thấy trên camera. Không suy seat chỉ từ tâm box nếu vùng đó nằm sát ranh seat.
- Bộ nộp cần hai XML trước review, hai XML sau review, manifest gói, phiếu QC đủ 8 câu, review log, báo cáo nhóm và một báo cáo cho mỗi MSSV. OMS có đủ 20 ảnh; pose có đúng 8 ảnh pose-required.
- **qc/pack_manifest.jsonl** đã có dữ liệu gói class-a. Giữ nguyên file này; không thay bằng manifest khác.
- **qc/review_log.csv** hiện có 45 dòng dữ liệu: 7 fixed, 36 confirmed và 2 ignored; không còn dòng open. Có 40 dòng Reviewer `quangts2531` và 5 handoff Giang. Bản after hiện tại: OMS 20 ảnh/41 box/0 ERROR/9 REVIEW; pose đủ 8 ảnh-required/9 skeleton/0 ERROR/1 REVIEW (`R_SCOPE` wa05). Compare OMS 39→41 box và pose 8→9 skeleton. `strip-metadata` xóa 0 file; `verify-submission` xác nhận format/schema nhưng yêu cầu review pose coverage/QC evidence/reports. Bảy ảnh belt wa11/13/15/17/18/19/20 đã được adjudicate; wa11 có hai person đều `not_fastened`.
- Commit `6037185` bổ sung **exports/before/oms.xml** và **exports/before/pose.xml**. OMS before có 20 ảnh/39 box/0 ERROR/8 REVIEW (`R_PENDING` wa04/08/12/13/15/17/18/20); pose before có 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Hai XML không có metadata CVAT ở root. OMS before khớp chính xác theo từng đối tượng với handoff Khôi wa01–05, Giang wa06–10 và Bùi wa11–20; pose before khớp với Khôi wa01–05 và Giang wa08/09/13/20. Tám skeleton đều có person OMS cùng ảnh+seat trong bản before. `can_review=false` ở wa11 và `can_review=true` ở wa12 giữ đúng quyết định trước đó.
- `exports/after/oms.xml` và `exports/after/pose.xml` hiện có. OMS after thêm child_seat và person child S3 wa05; pose after có skeleton S3 wa05. So với before, OMS tăng từ 39 lên 41 box, pose từ 8 lên 9 skeleton. Reviewer giữ skeleton wa05 dù checker báo `R_SCOPE`; chi tiết scope ghi trong báo cáo. Wa11 S3/S5 đều `belt=not_fastened`, `can_review=false`; wa12 giữ `can_review=true`.
- **qc/qc_form.csv** có đủ 8 câu, bằng chứng và Reviewer; hiện cả 8 câu là **yes** sau khi đồng bộ wa11 và adjudicate các belt còn lại. R_SCOPE wa05 được giữ có giải thích; đây chưa phải quyết định Release theo gold thresholds.
- **TEAM.md** hiện có 5 thành viên: Khôi, Giang, Mạnh, Bùi Thị Thường (`viewer1102`) và Nguyễn Việt Quang (`quangts2531`); báo cáo cá nhân của cả năm người có trong `report/team/`. Thông tin định danh đã được ghi cho cả nhóm.
- Đã cài pack class-a, kiểm tra checksum đủ 20 JPEG và xem ảnh wa01–wa20. `class-a-student.zip` có manifest, JPEG và noisy prelabel; noisy XML vẫn chỉ là prelabel. Handoff OMS Bùi có đủ wa11–wa20; handoff độc lập Mạnh có after OMS/pose và phản hồi QC. Reviewer recheck ảnh và chốt belt cả hai person S3/S5 wa11 là `not_fastened`, đồng bộ OMS after; `can_review=false` cả hai wa11 và `true` wa12 giữ nguyên.
- Checker riêng cho noisy prelabel wa11–wa20 báo 10 ảnh, 19 box, 3 ERROR, 1 REVIEW: wa11 `E_SEAT_LAYOUT`; wa12 và wa19 `E_SCHEMA` thiếu belt; wa14 `R_DUP_SEAT`. Không dùng các prelabel này làm bản nộp.
- Reviewer đã xem trực tiếp nhãn cá nhân, gồm handoff after Mạnh, Bùi wa11–wa20, cập nhật Giang và ảnh trong `class-a-student.zip`. Recheck wa11 chốt cả person S3 và S5 là `not_fastened`; wa08 và wa13/15/17/18/19/20 cũng `not_fastened`, tất cả đồng bộ OMS after. Các liên kết person/seat wa13/20, person wa17/18, duplicate wa14 và item wa19 cũng đã kiểm.

## 2. Ưu tiên xử lý theo mức độ

### P0 — Chốt dữ liệu có nguy cơ bỏ sót người

- [x] **wa13:** đã xem ảnh gốc; xác nhận trẻ sơ sinh trong child_seat S3 và skeleton đủ scope. Handoff Bùi và lượt độc lập Mạnh đều có person S3 (`age=child`, `can_review=true`); box người có IoU 0.988 và thuộc tính trùng. OMS after nhóm có person S3 và pose cùng ảnh/seat.
- [x] **wa20:** đã xem ảnh gốc; xác nhận trẻ trong child_seat S5, ghế S3 trống và skeleton S5 đủ scope. OMS after nhóm có person S5 (`age=child`, `can_review=true`) cùng child_seat S5 và pose cùng ảnh/seat.
- [x] Đã kiểm OMS/pose after nhóm: đủ person cùng seat cho wa13/20; cả 9 skeleton đều có đúng một person OMS cùng ảnh+seat.
- [x] Đã kiểm bản after hiện tại: trẻ wa13 S3 và wa20 S5 đều có person cùng seat với pose; chưa thấy trường hợp thiếu/gán nhầm trong hai ảnh này. Điều kiện Rework nếu gold phát hiện bỏ sót hoặc gán sai trẻ vẫn chờ kết quả gold của Coach.
- [x] Đã nhận bộ OMS/pose nhóm lượt đầu trong commit `6037185`, kiểm tra đủ 20 ảnh OMS và 8 ảnh pose, rồi đối chiếu wa11/13/15/17 với lượt Mạnh. OMS before đúng bằng các handoff Khôi/Giang/Bùi theo phạm vi; pose before đúng bằng nguồn Khôi/Giang. Chưa sửa XML nguồn.

### P1 — Giải quyết các dòng review đang mở và bất đồng

- [x] **wa08 — review hai lượt OMS:** đã đối chiếu Giang/Mạnh, ảnh và XML after nhóm. Person child S3, adult S5 và seat đúng; box người gần trùng. Reviewer xác nhận adult S5 `occluded=0` của Mạnh và belt child S3 `not_fastened` phù hợp bằng chứng ảnh/GUIDELINE.
- [x] Phần XML cá nhân Giang ở wa08 có person child S3 với `can_review=true`; checker báo `R_PENDING` dự kiến, 0 ERROR. Đã xác nhận booster xanh không có harness tích hợp, dây xe rủ phía sau và vùng vai-ngực trẻ không có dây chéo; belt `not_fastened` được confirmed, cờ review giữ nguyên.
- [x] **wa09:** ảnh gốc đã được xem, xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible và ID 5 visible. Log ghi confirmed cho nhận định này.
- [x] Phần pose Giang ở wa09 đạt IN_SCOPE theo checker: 6 điểm visible và ID 5 là điểm đầu visible; vị trí các điểm và vùng tối đã được kiểm bằng ảnh.
- [x] **wa10:** ảnh gốc đã được xem; xác nhận thùng carton S3 và balo tối S5 là hai item riêng, mỗi vật có box riêng. Log ghi confirmed.
- [x] XML cá nhân Giang có hai box item riêng cho wa10 (S3 và S5), checker không báo lỗi cấu trúc; ảnh đã xác nhận balo S5 riêng với carton S3 và nhận định đã confirmed.
- [x] **wa05:** ban đầu Reviewer xác nhận biên child_seat S3 `(0,365)-(384,639)`. Trong cập nhật mới, Khôi bổ sung person child S3 và skeleton cùng seat; Reviewer kiểm lại ảnh/box, quyết định giữ skeleton dù có 4 điểm visible. OMS after có person, checker báo `R_PENDING` cho `can_review=true`; pose checker báo `R_SCOPE` do dưới 6 điểm visible. Lý do giữ skeleton đã ghi trong báo cáo.
- [x] Sau PR #8 của Khôi, Reviewer đã kiểm lại wa01–wa04: pose wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 phù hợp ảnh; OMS wa02 xbr=960 và occluded wa03 S3/S5=0 phù hợp. Các mục này đã chuyển fixed; wa05 cũng đã confirmed theo xác nhận của Khôi.
- [x] Đã review XML after độc lập Mạnh (commit `201a370`), handoff Bùi và cập nhật Giang. Handoff ban đầu khác nhau ở belt S5 wa11 (`unknown` ở Mạnh, `not_fastened` ở Bùi); Reviewer recheck ảnh và chốt cả S3/S5 wa11 `not_fastened`. Belt child S3 wa08 cũng `not_fastened`; các thuộc tính khác ở wa13/15/17 trùng giữa handoff. Pose wa08 child S3 IDs1/2 `occluded`, IDs7 `occluded`, 12 `visible` đã kiểm crop và cập nhật trong XML nhóm after; các pose adult wa08 và hông wa13/20 cũng đã đối chiếu.
- [x] Đã xem toàn bộ 20 ảnh gốc và các nhãn hiện có: wa01–wa10 cá nhân, noisy prelabel wa11–wa20, OMS cá nhân Bùi wa11–wa20 và lượt độc lập Mạnh. Đã kiểm XML after; bảy belt wa11/13/15/17/18/19/20 đã adjudicate và đồng bộ theo ảnh/GUIDELINE.

## 3. Chuẩn bị đầu vào và bảo toàn bản gốc

- [x] Xác nhận gói class-a và tiền tố ảnh d22_wa. Manifest có 20 ảnh split=work cùng 10 ảnh demo/calibration; phần Khôi đang review gồm wa01–wa05.
- [x] Cài JPEG gốc từ pack class-a; installer xác nhận đủ 20 ảnh theo manifest/checksum. Đã xem trực tiếp ảnh wa01–wa20, gồm vùng tối sau khi tăng sáng tạm để xem; ảnh tăng sáng chỉ dùng kiểm tra, không thay ảnh gốc.
- [x] Các frame trong mọi XML cá nhân và noisy prelabel đã normalize đều có kích thước 960×640 khớp manifest; đã kiểm tra lại CVAT: server đang trả trang ứng dụng, nhưng chưa đọc được dữ liệu task khi API yêu cầu đăng nhập.
- [ ] Xác nhận trực tiếp trong task CVAT rằng mọi ảnh dùng đúng JPEG gốc của gói lớp. `/tasks/39` và `/tasks/40` trả HTTP 200, nhưng `/api/tasks/39` và `/api/tasks/40` trả HTTP 401 vì phiên command line chưa có thông tin đăng nhập; do đó chưa xác minh được ảnh nguồn trong task.
- [ ] Trước thao tác CVAT tiếp theo, xác nhận quyền xem/sửa task cho người gán và Reviewer. API task trả HTTP 401 trong phiên command line; chưa xem được màn hình task/thành viên hoặc quyền của họ.
- [x] Đã nhận `exports/before/oms.xml` (20 ảnh, 39 box) và `exports/before/pose.xml` (8 ảnh, 8 skeleton); normalize/check thành công theo manifest. Cả hai là CVAT for images 1.1, đúng tên/kích thước frame và không có metadata root.
- [x] Đã nhận và lưu nguyên trạng các XML OMS độc lập wa08/11/13/15/17 và pose wa08/13/20 của Mạnh, kèm report/QC evidence; nguồn origin/main được giữ nguyên. Đã chạy checker và so ảnh; đối chiếu đủ hai lượt OMS vẫn thiếu ở bốn ảnh ngoài wa08.
- [x] Các XML cá nhân Khôi/Giang, độc lập Mạnh và OMS handoff của Bùi lưu riêng trong `exports/personal/`; prelabel gốc giữ ở `data/prelabels/`. Lượt review không ghi đè XML nguồn.
- [x] Đã có bản nhóm đầu tiên tại **exports/before/oms.xml** và **exports/before/pose.xml** trong commit `6037185`. So chữ ký đối tượng cho thấy nội dung trùng chính xác các nguồn cá nhân dùng để ghép; checker không báo ERROR. Không ghi đè các XML này.
- [x] Đã rà danh sách stage và working tree: không có JPEG, zip, prelabel hoặc thông tin đăng nhập. Giữ dữ liệu lớp ngoài các tệp được theo dõi.

## 4. Review OMS cho 20 ảnh

### 4.1 Kiểm đủ đối tượng và box

- [x] Đã duyệt trực tiếp 20 ảnh gốc và crop wa08, wa11, wa13/15/17/18/19/20. Recheck xác nhận cả hai person wa11 (S3, S5), child S3 wa08 và wa13/15/17/18/19/20 là `not_fastened`; các giá trị khớp OMS after. `can_review=false` cả hai person wa11 và `true` wa12 giữ nguyên; liên kết wa13/wa20 đã xác nhận.
- [x] Đã kiểm độ đầy đủ person trên OMS after nhóm: person S5 wa11, S3 wa13/wa17/wa18 và S5 wa20 có mặt; các liên kết person/pose wa13/20 khớp. Noisy prelabel vẫn được giữ riêng làm prelabel, không phải đầu ra.
- [x] Đã kiểm child_seat kể cả ghế trống; box child_seat S3 wa05 trong OMS after nhóm là (0,365)-(384,639). Khôi xác nhận biên, Reviewer chấp nhận và đóng review log; không sửa XML.
- [x] Đã rà item hiện có trên ảnh: wa10 có carton S3 và balo S5 tách riêng; wa19 túi S3 được handoff viewer1102 đổi thành item và Reviewer xác nhận. OMS after nhóm có item wa19; belt person S5 wa19 đã confirmed `not_fastened` theo ảnh. Checker không báo `R_SMALL_ITEM`.
- [x] Đã kiểm box wa02 `xbr=960`, occluded wa03 S3/S5=0, adult wa08 S5 và box/person wa05. OMS after không có ERROR. Belt wa11 S3/S5 đã đồng bộ `not_fastened`; các belt khác đã confirmed.
- [x] Đã chạy checker trên bốn XML nhóm: 0 ERROR. Noisy prelabel báo wa11 `E_SEAT_LAYOUT`, wa12/wa19 thiếu belt (`E_SCHEMA`), wa14 `R_DUP_SEAT`. OMS after có 9 `R_PENDING` (wa04/05/08/12/13/15/17/18/20); pose after có `R_SCOPE` wa05. Reviewer đã kiểm và giải thích hai loại REVIEW.
- [x] Phần Khôi wa01–wa05: checker OMS after cá nhân có 7 box/5 ảnh, 0 ERROR và 1 REVIEW. Reviewer xác nhận các cập nhật; wa05 đã confirmed theo Khôi và khớp box trong OMS after nhóm.
- [x] Phần Giang trong XML cá nhân: checker đã xác nhận 9 box trên 7 ảnh không có ERROR cấu trúc/tọa độ; ảnh đã được xem trực tiếp và các mục còn nghi vấn ghi trong log.
- [x] Đã đối chiếu trực quan nhãn OMS cá nhân wa01–wa10 và OMS after nhóm với ảnh gốc; các mục còn cần xử lý được ghi trong review log.
- [x] Đã xem wa11–wa20, noisy prelabel, Mạnh, handoff Bùi và OMS after. Checker OMS after báo 0 ERROR/9 REVIEW; Reviewer recheck chốt belt `not_fastened` cho cả hai person S3/S5 wa11, giữ `can_review=false` cả hai; wa12 giữ `can_review=true`. Sáu belt wa13/15/17/18/19/20 cũng đã xác nhận và đồng bộ.

### 4.2 Kiểm thuộc tính OMS

- [x] Đã rà seat của nhãn OMS after theo seat map S3/S4/S5; noisy prelabel wa11 gán S1 không hợp lệ (`E_SEAT_LAYOUT`), còn OMS after đặt person ở S3/S5 phù hợp ảnh. OMS after không còn lỗi seat-layout.
- [x] Đã rà trường hợp nhiều person cùng seat ở wa14: ảnh có một adult S3 nhưng noisy prelabel vẽ hai box gần trùng. Handoff Bùi giữ một box; OMS after nhóm đã deduplicate còn một box và Reviewer xác nhận.
- [x] Đã đối chiếu age/can_review: wa04/wa08 và child ở wa13/15/17/18/20 có cờ review. Bùi và Mạnh cùng ghi wa15 là child/can_review=true; handoff Bùi wa12 là adult S3 với `can_review=true`, đã chốt theo quyết định ngày 09/12/2026.
- [x] Đã rà belt từ ảnh class-a-student.zip: recheck wa11 xác nhận vùng thân quan sát được của cả S3/S5 không có belt/harness băng qua người; dây xe nằm cạnh ghế. Wa13/15/17/18/20 child và wa19 adult S5 cũng không có dây xe/harness băng qua vùng thân nhìn thấy; dây xe nằm cạnh ghế; quai xanh wa19 là yếm. Theo GUIDELINE, cả bảy ca wa11/13/15/17/18/19/20 và wa08 child S3 là `not_fastened`. Tất cả đã đồng bộ OMS after. Không suy belt từ cờ occluded.
- [x] Đã áp dụng quy tắc không dùng `occluded` làm bằng chứng belt đã thắt; review log lưu căn cứ từng ảnh. Wa08, hai person wa11 và wa13/15/17/18/19/20 là `not_fastened`. OMS after đã khớp, không còn mục belt mở.
- [x] Đã xác nhận từ tài liệu repo rằng belt chưa có gold adjudicate đủ để báo accuracy; không chạy metrics hoặc tự đưa số.
- [x] Đã kiểm thuộc tính/schema trên XML Khôi/Giang, noisy prelabel, Mạnh, Bùi và OMS after nhóm; lỗi prelabel gồm seat wa11 và thiếu belt wa12/wa19. `can_review=false` cả hai person wa11, `true` wa12 giữ nguyên; belt wa08, wa11 S3/S5 và wa13/15/17/18/19/20 là `not_fastened`, tất cả đã khớp OMS after. Age/can_review và liên kết pose-person cũng đã kiểm.
- [x] Phần Giang trong XML cá nhân: các thuộc tính OMS có mặt và qua kiểm tra schema/seat; bằng chứng ảnh/crop bổ sung xác nhận child S3 wa08 không thắt belt, đã confirmed trong review log.
- [x] Đã kiểm bằng mắt thuộc tính OMS cá nhân và after nhóm; box/occluded wa02/wa03/wa08 cùng item wa19 đã đối chiếu. Belt wa08, cả hai person wa11 và wa13/wa15/wa17/wa18/wa19/wa20 confirmed `not_fastened` và đã đồng bộ after.

### 4.3 Xử lý cờ checker

- [x] Đã rà cảnh báo trẻ: checker Bùi báo `R_PENDING` ở wa12/13/15/17/18/20. Wa13/15/17/18/20 là child với `can_review=true`; wa12 là adult S3 với cờ true đã được chốt; `R_PENDING` vẫn là cảnh báo checker. Không có `R_CHILD_REVIEW_FLAG` trong checker hiện có.
- [x] Đã rà `R_PENDING` trên các XML cá nhân và XML nhóm after: các cảnh báo child có `can_review=true` được giữ như REVIEW dự kiến; wa12 là adult S3 nhưng `can_review=true` đã chốt. Không tính REVIEW là ERROR.
- [x] Đã xem `R_DUP_SEAT` wa14: hai box gần trùng cùng một adult, không phải người lớn bế trẻ. Handoff Bùi đã deduplicate còn một box; Reviewer xác nhận trên ảnh, XML nhóm after chưa có để kiểm sau ghép.
- [x] Các checker hiện có không báo `R_CHILD_DRIVER`; seat S1 không quan sát được và lỗi S1 wa11 đã được ghi riêng là `E_SEAT_LAYOUT`.
- [x] Các checker hiện có không báo `R_SMALL_ITEM`; wa10 item boxes đủ rõ, còn wa19 là lỗi class, không phải quyết định bỏ item nhỏ.

## 5. Review Pose 17

Danh sách pose-required của class-a là wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.

- [x] Đã kiểm phạm vi các tệp pose cá nhân: Khôi có 4 ảnh wa01/03/04/05, Giang có 4 ảnh wa08/09/13/20, đúng 8 tên pose-required khi ghép. OMS nguồn hiện có Khôi wa01–05, Giang wa06–10, Bùi wa11–20 và lượt độc lập Mạnh; XML nhóm before đã có riêng, còn handoff cá nhân không phải XML after.
- [x] Đã ghép pose và OMS theo ảnh+seat: khớp ở wa01, wa03 S5, wa04, wa08, wa09, wa13 S3 và wa20 S5; wa03 S3 không đủ scope. Handoff Bùi cung cấp person wa13/20 cùng seat với pose; OMS/pose after nhóm đã xác nhận hai liên kết.
- [x] Checker cấu trúc xác nhận mỗi skeleton hiện có đúng 17 ID duy nhất; các checker pose cá nhân không báo `E_POSE_IDS`.
- [x] Đã kiểm bằng mắt tọa độ visible trên các skeleton Khôi trước và sau cập nhật. Các sửa ID tai wa01/wa04 và mắt/tai wa03 S5 được kiểm overlay, đánh dấu fixed; skeleton S3 wa03 đã gỡ vì OUT_OF_SCOPE.
- [x] Đã kiểm trạng thái outside/occluded trên các skeleton Khôi. Bản after hiện đặt tai wa01/wa04 là `occluded`, mắt wa03 S5 `visible`, tai wa03 S5 `occluded`; Reviewer kiểm overlay và đánh dấu các sửa này fixed. Các ID ngoài khung khác được giữ outside.
- [x] Đã áp dụng quy tắc scope: trước cập nhật, skeleton S3 wa03 có ID 1–5 outside nên OUT_OF_SCOPE dù có 6 visible; Khôi đã gỡ skeleton này khỏi after, giữ box OMS.
- [x] Đã kiểm ca không đủ scope wa03 S3: head bị cắt và ID 1–5 outside. Bản after đã gỡ skeleton S3, giữ box OMS; Reviewer xác nhận phù hợp và đánh dấu fixed.
- [x] Đã rà các ca pose trong log bằng overlay có đánh số ID: wa01, wa03 S3/S5, wa04, wa08, wa09, wa13 và wa20. Cập nhật wa08 IDs1/2/7/12 và liên kết OMS/pose sau ghép đã kiểm; các bất đồng còn lại ghi trong log.
- [x] Đã kiểm bằng mắt các pose cá nhân hiện có và overlay các sửa mới của Khôi. Checker chỉ kiểm cấu trúc ID, trạng thái, tọa độ cơ bản và cảnh báo scope; repo không có pose gold cho toàn bộ 17 điểm để Reviewer tuyên bố PCK đầy đủ.
- [x] Đã kiểm 8 skeleton trong `exports/before/pose.xml` và 9 skeleton trong `exports/after/pose.xml`: mỗi skeleton có đúng một person OMS cùng ảnh và seat tương ứng trong file OMS cùng bộ.
- [x] Phần Khôi: checker bản after xác nhận 3 skeleton trên 4 ảnh, không có ERROR/REVIEW; checker không xác nhận độ chính xác vị trí keypoint.
- [x] Phần Giang: checker xác nhận 5 skeleton có ID/trạng thái/tọa độ hợp lệ; 5/5 IN_SCOPE. Reviewer đã kiểm vị trí bằng ảnh/crop; liên kết OMS wa13/wa20 đã kiểm trong XML nhóm after. Wa08 IDs1/2/7/12 được adjudicate và XML after tích hợp.
- [x] Ghép pose wa13/wa20 với OMS nhóm after: Bùi và pose Giang cùng ghi seat S3 ở wa13, S5 ở wa20; hai liên kết được giữ trong XML nhóm và kiểm lại sau khi ghép.
- [x] Phần Khôi wa03, skeleton S3: đã gỡ skeleton khỏi bản after vì ID 1–5 outside và đầu bị cắt; Reviewer đã xác nhận bằng ảnh, giữ box OMS và đánh dấu fixed.
- [x] Đã xem trực tiếp pose Khôi sau PR #8: wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 được kiểm overlay và đánh dấu fixed; pose wa01–wa05 cũng có trong XML nhóm after và qua checker.

## 6. Hoàn tất phiếu QC 4

- [x] Tạo **qc/qc_form.csv** theo mẫu; giữ đúng thứ tự cột item,question,answer,evidence,reviewer.
- [x] Điền đủ 8 dòng một lần mỗi mục; câu trả lời chỉ dùng yes/no/N/A, mỗi dòng có bằng chứng và Reviewer.
- [x] **Mục 1 — Person:** trả lời yes; đã kiểm độ đầy đủ person trên OMS after nhóm, gồm các person được bổ sung so với noisy prelabel wa11/13/17/18/20.
- [x] **Mục 2 — Child seat:** trả lời yes; box child_seat S3 wa05 ở (0,365)-(384,639) được Khôi xác nhận, Reviewer chấp nhận và thấy trong OMS after nhóm.
- [x] **Mục 3 — Seat:** trả lời yes; OMS after qua checker không ERROR, seat S1 sai của noisy wa11 không còn trong after và các seat S3/S5 được kiểm theo ảnh.
- [x] **Mục 4 — Age/can_review:** trả lời yes; hai person wa11 giữ `can_review=false`, adult wa12 giữ `true`, cùng các cờ child đã kiểm trong OMS after; `R_PENDING` là REVIEW dự kiến.
- [x] **Mục 5 — Belt:** trả lời yes; wa08, cả hai person S3/S5 wa11 và wa13/wa15/wa17/wa18/wa19/wa20 đều là `not_fastened`. Các quyết định đều có bằng chứng ảnh/GUIDELINE và đã khớp OMS after.
- [x] **Mục 6 — Item:** trả lời yes; carton/balo wa10 và túi S3 wa19 là item riêng, được xác nhận trong ảnh và OMS after nhóm.
- [x] **Mục 7 — Box/occluded:** trả lời yes; các sửa wa02/wa03/wa08 được kiểm; box wa05 đã được Khôi xác nhận và Reviewer đóng; OMS after không ERROR.
- [x] **Mục 8 — Export:** trả lời yes; đủ bốn XML, OMS after 20 ảnh/41 box, pose after đủ 8 ảnh pose-required/9 skeleton, 0 ERROR; có 9 `R_PENDING` OMS và `R_SCOPE` pose wa05 được giải thích. Compare, strip-metadata và verify-submission đã chạy lại.
- [x] QC form ghi đủ 8 câu yes sau khi đồng bộ wa11; đề xuất bàn giao vẫn Hold để chờ gold/results từ Coach và xác minh CVAT.
- [x] Đã gọi validator của repo cho `qc/qc_form.csv` và `qc/review_log.csv`; đủ 8 câu, cột, trạng thái, tên ảnh manifest và reviewer.

## 7. Hoàn tất review log và chốt sửa

- [x] Dùng đúng tiêu đề/cột image,issue,status,reason,reviewer; lưu UTF-8 CSV, phân tách bằng dấu phẩy hoặc chấm phẩy. Đã đọc lại CSV sau chỉnh sửa, không có dòng sai số cột.
- [x] Với lỗi checker hiện có, đã lấy `file_name` chính xác từ `issues.csv` của các lượt check cá nhân/noisy: wa11, wa12, wa14, wa19 và wa04/wa08; tên ảnh trong log khớp manifest.
- [x] Rà log 45 dòng dữ liệu. Đã cập nhật handoff Khôi/Mạnh/Bùi/Giang và kiểm after: 7 fixed, 36 confirmed, 2 ignored, không còn open. Wa11 sau khi đồng bộ chuyển fixed; wa05 R_SCOPE được confirmed và giải thích.
- [x] Trạng thái hiện tại: 2 ignored, 36 confirmed, 7 fixed, 0 open. XML nhóm after đã có và được kiểm.
- [x] wa13/wa20: person child và pose tương ứng hiện cùng ảnh/seat trong OMS/pose after nhóm; pose ID12 wa13 và ID13 wa20 được review theo đề xuất occluded của Mạnh.
- [x] 39 dòng của Reviewer ghi `quangts2531`; 5 dòng còn lại ghi nhận handoff Giang. Cấu trúc CSV đã được đọc lại sau khi cập nhật.
- [x] Đã ghi REVIEW `R_PENDING` wa04/05/08/12/13/15/17/18/20, `R_SCOPE` wa05, `R_DUP_SEAT` wa14 và bất đồng independent pose/OMS vào log. Wa11 S3/S5 `not_fastened`/`can_review=false` và wa12 `can_review=true` đã khớp after; sáu belt wa13/15/17/18/19/20 confirmed `not_fastened`.
- [x] Phần Khôi: sau PR #8, wa01–wa04 fixed theo ảnh và wa05 được Khôi xác nhận, Reviewer confirmed. OMS/pose after nhóm đã được kiểm riêng.
- [x] Phần Giang: cập nhật các dòng wa08–wa10, wa13 và wa20 bằng kết quả cấu trúc và ảnh; wa08 belt và pose đã adjudicate/confirmed, wa13/20 liên kết đã kiểm trong after.
- [x] Không còn dòng open trong review log; wa05 R_SCOPE được giữ confirmed với lý do. Đề xuất Hold đến khi có gold/results và xác minh CVAT.

## 8. Chạy checker, so sánh và lưu kết quả

Các lệnh đã chạy cho cả bộ before và after, từ thư mục gốc repo:

    python -m oms_lab normalize --input exports/before/oms.xml --manifest work/images.jsonl --out work/group-before-oms
    python -m oms_lab check --input work/group-before-oms --out reports/group-before-oms --config config/lab.yaml
    python -m oms_lab normalize --input exports/before/pose.xml --manifest work/images.jsonl --out work/group-before-pose
    python -m oms_lab check --input work/group-before-pose --out reports/group-before-pose --config config/lab.yaml
    python -m oms_lab normalize --input exports/after/oms.xml --manifest work/images.jsonl --out work/group-after-oms
    python -m oms_lab check --input work/group-after-oms --out reports/group-after-oms --config config/lab.yaml
    python -m oms_lab normalize --input exports/after/pose.xml --manifest work/images.jsonl --out work/group-after-pose
    python -m oms_lab check --input work/group-after-pose --out reports/group-after-pose --config config/lab.yaml
    python -m oms_lab compare --before reports/group-before-oms --after reports/group-after-oms --out reports/group-compare-oms
    python -m oms_lab compare --before reports/group-before-pose --after reports/group-after-pose --out reports/group-compare-pose

- [x] Đã mở summary/issues của các lượt cá nhân/noisy (Khôi before/after, Giang, Mạnh, Bùi) và kiểm checker findings trên ảnh. Kết quả nhóm lần chạy cuối: before OMS 20 ảnh/39 box/0 ERROR/8 REVIEW; before pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW; after OMS 20 ảnh/41 box/0 ERROR/9 REVIEW; after pose 8 ảnh/9 skeleton/0 ERROR/1 REVIEW (`R_SCOPE` wa05). Reports before/after lưu dưới `reports/` (ignored).
- [x] Khôi OMS: before 5 ảnh/6 box; after 5 ảnh/7 box; cả hai 0 ERROR, before không có REVIEW và after có 1 REVIEW (`R_PENDING` wa04). Khôi pose: before 4 frame/3 skeleton, after 4 frame/3 skeleton, cả hai 0 ERROR/0 REVIEW.
- [x] Đã so before/after riêng Khôi: OMS after mở rộng wa02 tới xbr=960, bỏ occluded hai person wa03 và thêm child_seat wa05. Pose after gỡ skeleton S3 wa03, sửa keypoint wa01/wa03 S5/wa04; Reviewer xác nhận các sửa wa01–wa04 và wa05 theo Khôi. Đây không phải compare nhóm.
- [x] Giang after QC: OMS 5 ảnh/9 box/0 ERROR/1 REVIEW (`R_PENDING` wa08); pose 4 ảnh/5 skeleton/0 ERROR/0 REVIEW. Cả 5 skeleton IN_SCOPE; wa08 belt và pose đã review bằng ảnh/crop, wa13/20 liên kết đã kiểm trong XML nhóm after.
- [x] Noisy prelabel wa11–wa20: đã normalize/check riêng; kết quả 10 ảnh, 19 box, 0 pose, 3 ERROR và 1 REVIEW. ERROR: wa11 `E_SEAT_LAYOUT`, wa12 `E_SCHEMA` thiếu belt, wa19 `E_SCHEMA` thiếu belt; REVIEW: wa14 `R_DUP_SEAT`. Đây là kiểm tra prelabel để tìm điểm cần sửa, không phải kết quả bản cuối.
- [x] Đã mở `summary.json`/`issues.csv` của các lượt Khôi, Giang, noisy, Mạnh, Bùi và nhóm before/after; review checker findings bằng ảnh. OMS Mạnh ban đầu và after: 5 ảnh/14 box/0 ERROR/4 REVIEW; pose: 3 ảnh/4 skeleton/0 ERROR/0 REVIEW. Nhóm after đã chạy checker riêng.
- [x] Đã chạy checker riêng cho handoff Bùi: 10 ảnh, 24 box, 0 ERROR, 6 REVIEW (`R_PENDING` wa12/13/15/17/18/20). Checker OMS after cá nhân Khôi: 5 ảnh/7 box/0 ERROR/1 REVIEW (`R_PENDING` wa04); pose after: 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Box wa05 đã được Khôi xác nhận và Reviewer accepted.
- [x] Checker before/after không phát hiện ERROR về schema, tọa độ box, seat layout hoặc ID pose; các kết luận belt đã được adjudicate từ ảnh và ghi trong review log.
- [x] Đã phân loại REVIEW trên OMS after nhóm: 9 `R_PENDING` (wa04/05/08/12/13/15/17/18/20), cảnh báo dự kiến do `can_review=true`; pose after còn `R_SCOPE` wa05 vì 4 điểm visible, dưới ngưỡng 6. Reviewer giữ skeleton theo bằng chứng trẻ hiện diện trong person box cùng seat và ghi rõ lý do. Không có ERROR.
- [x] Đã dùng compare cho Khôi và compare nhóm before/after. Nhóm OMS: 39→41 box; nhóm pose: 8→9 skeleton; cả hai before/after đều 0 ERROR.
- [x] Không chạy metrics: class-a-student.zip do Coach cung cấp chỉ có ảnh/manifest/noisy prelabel, không có gold riêng; không tự bịa `n_bad`, `n` hoặc độ chính xác.
- [x] Đã ghi lệnh và kết quả checker vào báo cáo nhóm; ảnh lớp/zip/prelabel không nằm trong danh sách stage.

## 9. Chốt XML nhóm và kiểm bài nộp

- [x] Đã nhận và kiểm **exports/after/oms.xml** với đủ 20 ảnh bài làm; XML không chứa skeleton.
- [x] Đã nhận và kiểm **exports/after/pose.xml** với đúng 8 ảnh pose-required; XML không chứa box OMS.
- [x] Đã kiểm **exports/before/oms.xml** và **exports/before/pose.xml**: đủ phạm vi 20/8 ảnh, normalize/check thành công; các đối tượng khớp nguồn cá nhân đã ghép.
- [x] Đã kiểm mỗi pose after có đúng một person box cùng ảnh và cùng seat trong OMS after; 9/9 skeleton khớp. `verify-submission` cũng kiểm tra schema và pose-person, còn yêu cầu review pose coverage/QC evidence/reports.
- [x] Đã chạy `python -m oms_lab strip-metadata`; kết quả báo 0 file XML cần sửa. Nếu XML được export/sửa lại, cần chạy lại.
- [x] Đã chạy **python -m oms_lab verify-submission**; kết quả: “Submission format and final annotation schema OK. Pose coverage, QC evidence and reports need review.” Đã kiểm thủ công coverage đủ 8 ảnh-required và 9/9 liên kết person cùng ảnh/seat; validator không xác nhận độ đúng của nhãn hay Release.
- [x] **TEAM.md** có 5 thành viên (Khôi, Giang, Mạnh, Bùi Thị Thường và Nguyễn Việt Quang); cả năm MSSV đều có báo cáo cá nhân tương ứng.
- [x] Đã thay mẫu **report/team/group_report.md** bằng báo cáo trạng thái Reviewer gồm seat map/dataset, kết quả before/after, QC, các vấn đề còn mở, phân công và lệnh checker đã chạy; ghi rõ Hold và đầu vào còn thiếu.
- [x] Đã cập nhật kết quả kiểm chéo và QC hiện tại vào báo cáo Reviewer và báo cáo nhóm; các kết luận gắn với review log. Wa11 S3/S5 đều `not_fastened`, đồng bộ OMS after.
- [x] Hoàn tất báo cáo cuối Reviewer ở trạng thái **Hold**, ghi rõ bảy ảnh belt đã adjudicate (wa11 có hai person), wa05 `R_SCOPE` được giải thích, cùng giới hạn CVAT/gold và đầu vào cần để đề xuất Release/Rework.
- [x] Bản Khôi mới nhất được merge ở commit `ac2d054` (PR #8). Checker outputs được tạo dưới `work/` và `reports/` đang ignore; không thêm ảnh lớp, zip hoặc prelabel vào Git. `plan.md` là tài liệu reviewer, không thuộc danh sách nộp theo SUBMISSION.md.
- [x] Đã rà bộ nộp cuối: hai XML before/after và roster có đủ; wa11 đã đồng bộ, review log không còn open, QC form đủ 8 câu yes. Giữ ảnh lớp, zip, prelabel và tệp calibration riêng ngoài fork. Chưa đề xuất Release vì thiếu gold/results từ Coach và CVAT API chưa xác thực; đang giữ Hold.

## 10. Quy tắc đề xuất Release / Hold / Rework

- [x] `class-a-student.zip` đã được kiểm kê: gói có manifest, 20 JPEG và noisy prelabel, không có gold annotation/kết quả chấm. Nếu cần n_bad, n, tỷ lệ lỗi box hoặc accuracy thuộc tính, vẫn cần Coach cung cấp gold/results; checker và adjudication trực quan không thay thế phép chấm gold.
- [ ] Đề xuất **Rework** nếu tỷ lệ lỗi box trên 10%, có ít nhất 3 đơn vị cùng kiểu lỗi, hoặc gold có trẻ bị bỏ sót/gán nhầm adult/lớp khác.
- [x] Đã đề xuất **Hold** theo điều kiện hiện có: QC 8 yes và log không còn open; zip không có gold/results để đánh giá ngưỡng lỗi box/accuracy, CVAT API chưa xác thực. R_SCOPE wa05 vẫn được giữ và giải thích; không suy ra tỷ lệ lỗi/gold từ checker.
- [ ] Chỉ đề xuất **Release** khi tỷ lệ lỗi box không quá 5%, mọi thuộc tính được chấm đạt ít nhất 98%, review log đã được xử lý và hồ sơ QC đủ bằng chứng.
- [x] Báo cáo ghi đây là đề xuất Reviewer `quangts2531`; Coach là người xác nhận gold/điểm và quyết định bàn giao cuối.
- [x] Báo cáo nhóm nêu giới hạn: ảnh render SVIRO, không có trẻ thật; belt chưa được gold adjudicate; pose gold không bao phủ đủ 17 điểm.
- [x] Đề xuất **Hold**: QC đủ 8 câu yes, review log không còn open; bốn XML đã checker/compare/verify, wa05 R_SCOPE được giải thích. Roster có 5 thành viên. Zip Coach cung cấp không có gold, nên chưa thể tính tỷ lệ lỗi hoặc chốt Rework/Release theo ngưỡng.

## Tình trạng handoff của bốn thành viên

Họ tên, MSSV, GitHub, vai trò và báo cáo cá nhân của bốn thành viên còn lại hiện đã có trong `TEAM.md`/`report/team/`. Bảng dưới ghi nhận handoff đã dùng để review; không gán `viewer1102` cho người khác ngoài Bùi Thị Thường. Không còn dữ liệu belt đang chờ từ bốn thành viên.

| Thành viên | Nguồn đã có | Kết quả review / phần còn cần |
|---|---|---|
| Lê Tuấn Khôi | OMS/pose cá nhân wa01–wa05, PR #8 đã sửa và được Reviewer kiểm; checker OMS 5 ảnh/7 box/0 ERROR/1 REVIEW, pose 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Khôi đã xác nhận box wa05 và Reviewer đóng mục. | Không còn thiếu xác nhận từ Khôi cho wa05. |
| Nguyễn Trường Giang | OMS/pose wa06–wa10, pose wa08/wa09/wa13/wa20; after cập nhật ở commit `4a6bd3e`; báo cáo | Đã cung cấp căn cứ cho belt child S3 wa08 (`not_fastened`) và cập nhật pose IDs1/2; Reviewer kiểm ảnh/crop, confirmed cả hai. Liên kết wa13/wa20 đã kiểm trong XML nhóm after. |
| Phạm Đức Mạnh | OMS/pose độc lập wa08/11/13/15/17, QC evidence, báo cáo; after mới ở commit `201a370` | Handoff ghi belt `unknown` cho S5 wa11; Reviewer recheck ảnh và chốt cả S3/S5 `not_fastened`. Pose wa08 child S3 IDs1/2 `occluded` và các pose adult S5 IDs6/7/12/13, wa13 ID12, wa20 ID13 đã review. |
| Bùi Thị Thường (`viewer1102`) | OMS wa11–wa20, báo cáo; checker 10 ảnh/24 box/0 ERROR/6 REVIEW | Handoff đã được đối chiếu; `can_review=false` ở cả hai person wa11 và `can_review=true` trên adult S3 wa12 được giữ. Reviewer chốt belt cả S3/S5 wa11 `not_fastened` và đồng bộ OMS after; person wa13 S3/wa20 S5 đã được ghép và kiểm. |

- [x] Đã nhận bản ghép lượt đầu tại `exports/before/oms.xml` và `exports/before/pose.xml`; đối chiếu theo từng đối tượng cho thấy nội dung ghép đúng bằng nguồn Khôi/Giang/Bùi theo phạm vi. Không dựng lại hoặc chỉnh bản before.
- [x] Người ghép đã xuất `exports/after/oms.xml` và `exports/after/pose.xml`; Reviewer kiểm ảnh, 9 liên kết person/seat, checker và compare. Sáu belt wa13/15/17/18/19/20 đã confirmed; wa11 S3/S5 đã chốt `not_fastened` và đồng bộ after.

## Tiêu chí hoàn tất checklist

- [x] Hai bản before và hai bản after đúng phạm vi; checker báo 0 ERROR cho cả bốn file. Còn các mục review semantic được ghi riêng.
- [x] Cả 8 câu QC có câu trả lời, Reviewer và bằng chứng; review log có 7 fixed, 36 confirmed, 2 ignored, 0 open.
- [x] Các cảnh wa08–wa20 đã được xem qua nguồn cá nhân/prelabel, ảnh gốc từ class-a-student.zip và XML after; belt wa08, cả hai person wa11 và wa13/wa15/wa17/wa18/wa19/wa20 đã confirmed `not_fastened`; pose wa08 child IDs1/2 đã confirmed `occluded`. `can_review` wa11/wa12 đã chốt. Wa05/wa09/wa10 đã xác nhận.
- [x] Báo cáo nhóm nêu Hold, phân biệt checker với gold và không đưa số điểm chưa được Coach cung cấp.
- [x] Đã chạy `verify-submission`; format/schema hợp lệ, validator yêu cầu review pose coverage/QC evidence/reports. Đã kiểm hiện diện các tệp nhóm yêu cầu trong SUBMISSION.md, đủ 8 ảnh pose-required và 9/9 liên kết pose-person. Bộ hồ sơ vẫn Hold do thiếu gold/results và CVAT API chưa xác thực.

## Trạng thái review phần Khôi

- [x] Đã đọc hai cặp XML cá nhân, báo cáo cá nhân, manifest, seat map và review log của nhánh remote **2A202603024/annotator-a**, cùng handoff độc lập Mạnh.
- [x] Đã chạy checker cho riêng phần cá nhân wa01–wa05 và ghi kết quả cấu trúc vào review log.
- [x] JPEG gốc wa01–wa05 đã cài và xem trực tiếp. Kết luận từng ảnh được ghi trong review log; Khôi xác nhận box child_seat S3 wa05 và Reviewer đã đóng mục.
- [x] Đã kiểm bản Khôi cập nhật trong PR #8 (`ac2d054`): các sửa wa01–wa04 đã xác nhận; box wa05 được Khôi xác nhận, Reviewer accepted. Checker OMS/pose after không có ERROR; XML nhóm after đã được kiểm riêng.
- [x] Đã xác nhận checkout hiện tại là **2A202603056**; cập nhật mới nhất của Khôi đã merge ở commit `ac2d054`. Các sửa đổi trước của Reviewer nằm trong commit hiện tại; phần rà soát bổ sung này còn ở working tree.
- [x] Đã xác nhận cập nhật review nằm trên working tree nhánh Reviewer `2A202603056`. Chưa chuyển sang nhánh remote **2A202603024/annotator-a** vì chưa có yêu cầu chuyển và đó là nhánh làm việc của thành viên khác; trạng thái này được giữ làm handoff, không xem là thiếu dữ liệu review.

## Trạng thái review phần Giang

- [x] Đã chạy checker trên XML Giang và Mạnh; ghi kết quả wa08–wa10/13/20 và đối chiếu độc lập pose wa08/13/20 vào review log.
- [x] JPEG gốc wa08–wa20 đã xem; wa09/10 xác nhận; OMS Bùi wa11–wa20, after OMS/pose Mạnh, cập nhật Giang và OMS/pose after nhóm đã được kiểm. Đã chốt can_review=false ở cả hai person wa11, true ở wa12; belt wa08, wa11 S3/S5 và wa13/15/17/18/19/20=`not_fastened`; pose wa08 IDs1/2=`occluded`.
- [x] OMS after nhóm xác nhận wa13 S3/wa20 S5 cùng seat với pose; không còn thiếu XML merge cho hai liên kết này.

## Đầu vào còn thiếu để bàn giao

Các kiểm tra có thể làm từ repo, handoff cá nhân, ảnh và XML nhóm after đã được làm, gồm Khôi after, Mạnh after, các liên kết person/seat, wa14 deduplicate, wa18 thiếu person, wa19 đổi sang item và các belt. Các dòng `Đã hoàn tất` là việc đã chốt; hiện chỉ còn xác thực CVAT và gold/results từ Coach để bàn giao cuối. Không dựng gold bằng cách chọn tùy ý từ XML cá nhân:

| Task / ảnh | Đã xác nhận | Còn thiếu để hoàn tất |
|---|---|---|
| OMS/pose nhóm before (20/8 ảnh) | Có tại `exports/before/`; checker OMS 20 ảnh/39 box/0 ERROR/8 REVIEW và pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Nội dung khớp chính xác các handoff cá nhân đã ghép; 8/8 skeleton có person OMS cùng ảnh+seat. | Không còn thiếu đầu vào before. Giữ nguyên hai file; nếu nhóm xác nhận nguồn/phiên bản khác thì cần ghi rõ, không sửa âm thầm. |
| OMS/pose nhóm after, compare và verify | Hai XML after có đủ phạm vi; checker OMS 20 ảnh/41 box/0 ERROR/9 REVIEW, pose 8 ảnh/9 skeleton/0 ERROR/1 REVIEW; 9/9 liên kết pose-person khớp; compare, strip-metadata và `verify-submission` đã chạy. | Đã hoàn tất. Validator yêu cầu review coverage/QC evidence/reports; kết quả kiểm thủ công được lưu trong báo cáo. |
| wa05 child_seat/person/pose S3 | Ban đầu chỉ có child_seat; Khôi sau đó bổ sung person child và skeleton S3. Reviewer kiểm ảnh và person box, giữ skeleton có 4 điểm visible; checker báo `R_SCOPE` vì dưới ngưỡng 6. | Đã hoàn tất với cảnh báo được giải thích trong báo cáo; không còn đầu vào từ Khôi cần chờ. |
| wa08 OMS child S3 belt/harness | Giang đối chiếu mẫu booster xanh trong d22_d03/d22_wa16; ghế không có harness, dây 3 điểm rủ sau ghế và vùng vai-ngực không có dây chéo. Reviewer xem lại wa08, confirmed `not_fastened`; OMS after đã khớp. | Đã hoàn tất, không còn thiếu đầu vào wa08 belt. |
| wa08 pose child S3 IDs 1/2 | Giang/Mạnh đồng thuận IDs1/2 `occluded`; crop xác nhận tóc che vùng mắt và đầu cúi; after pose ghi ID1=(268,324), ID2=(281,312), cùng ID7/12 đã review. | Đã hoàn tất, không còn thiếu căn cứ cho IDs1/2. |
| wa11 belt S3/S5 | Reviewer kiểm lại ảnh và chốt cả hai person `not_fastened`: vùng thân quan sát được không có dây xe/harness băng qua người; dây xe nằm cạnh ghế. `can_review=false` giữ nguyên cho cả hai; OMS after đã đồng bộ. | Đã hoàn tất; review log ghi fixed. XML before và handoff cá nhân giữ nguyên. |
| wa12 OMS | `can_review=true` và `belt=unknown` theo handoff Bùi; OMS after nhóm giữ adult S3 cùng item S5 và đúng thuộc tính. | Không còn thiếu đầu vào wa12; `R_PENDING` được giữ là cảnh báo checker dự kiến. |
| wa13/15/17/18/20 belt/harness | Ảnh trong class-a-student.zip cho thấy phần thân quan sát được không có dây xe/harness băng qua người; handoff ghi `not_fastened`. | Reviewer confirmed `not_fastened` theo GUIDELINE; các giá trị khớp OMS after, không cần sửa XML. |
| wa19 S5 belt | Ảnh trong class-a-student.zip cho thấy quai xanh gắn vào quần là yếm; vùng ngực không có dây xe chéo và dây đỏ nằm bên ghế. | Reviewer confirmed `not_fastened` theo GUIDELINE; khớp OMS after. Túi S3 đã được xác nhận là item riêng. |
| CVAT task source/access | Server `localhost:8080` hoạt động; trang `/tasks/39` và `/tasks/40` trả HTTP 200. | API `/api/tasks/39` và `/api/tasks/40` trả HTTP 401 trong phiên command line chưa đăng nhập. Cần phiên CVAT đã xác thực để kiểm tra nguồn JPEG và quyền thành viên; hiện chưa thể kết luận hai mục này. |
| Gold/Rework/Release | `class-a-student.zip` từ Coach có manifest, 20 JPEG và noisy prelabel, nhưng không có gold annotation/kết quả chấm. | Nếu cần quyết định theo ngưỡng, Coach cần cung cấp gold/results (`n_bad`, `n` và thuộc tính được chấm); không suy số từ ảnh hoặc prelabel. |
