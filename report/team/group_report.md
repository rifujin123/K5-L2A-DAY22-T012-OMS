# Báo cáo cuối cùng của Reviewer — Day 22 OMS (Hold)

> Báo cáo chốt trạng thái Reviewer; chưa xác nhận gói sẵn sàng Release. Bốn XML đã được checker/compare. Belt wa11 S3/S5 và wa13/15/17/18/19/20 đã adjudicate thành `not_fastened` và khớp after. Đề xuất **Hold** để Coach chấm gold class-a và hoàn tất xác minh CVAT; giữ lại cảnh báo R_SCOPE wa05 cùng lời giải thích.

## Phạm vi và dữ liệu

Nhóm T012 làm gói `class-a`, L2A ca sáng, gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`. Pose-required gồm wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20. `work/images.jsonl` có 20 ảnh split=work cùng 10 ảnh demo/calibration. Seat map hàng sau có S3 bên trái, S4 ở giữa, S5 bên phải; S1/S2 không nằm trong vùng quan sát.

JPEG gốc được cài từ pack lớp và khớp manifest/checksum đủ 20 ảnh. Ảnh, zip và prelabel được giữ ngoài các tệp Git được theo dõi. `data/prelabels/work_noisy.xml` là prelabel wa11–wa20, không phải bản nộp.

## Bản nhóm before và after

Commit `6037185` bổ sung `exports/before/oms.xml` (20 ảnh/39 box) và `exports/before/pose.xml` (8 ảnh/8 skeleton). Commit `3a5c5b5` bổ sung `exports/after/oms.xml` và `exports/after/pose.xml`. Toàn bộ bốn XML đúng phạm vi và không có ERROR từ checker.

| Bộ kiểm tra | Before | After |
|---|---:|---:|
| OMS | 20 ảnh, 39 box, 0 ERROR, 8 REVIEW | 20 ảnh, 41 box, 0 ERROR, 9 REVIEW |
| Pose | 8 ảnh, 8 skeleton, 0 ERROR, 0 REVIEW | 8 ảnh, 9 skeleton, 0 ERROR, 1 REVIEW |

OMS after thêm child_seat và person child S3 ở wa05; pose after thêm skeleton cho người này. Các thay đổi khác so với before: person wa02 mở box đến `xbr=960`; person wa03 S3/S5 và adult S5 wa08 chuyển `occluded=0`. Commit `4a6bd3e` của Giang đổi child S3 wa08 ID1 thành `(268,324) occluded`; các ID1/2/7/12 trong pose nhóm hiện theo kết quả review.

Tám skeleton before đã được Reviewer đối chiếu với box cùng ảnh/seat. After có thêm skeleton wa05 cùng seat S3 với person box; Quang đã kiểm và quyết định giữ skeleton. Cả 9 skeleton after đều có person cùng ảnh/seat. `verify-submission` kiểm tra cấu trúc/schema và liên kết pose-person, không thay cho kiểm tra bằng mắt.

## Các kiểm tra và quyết định theo ảnh

- **wa05:** Reviewer đã chấp nhận biên box child_seat S3 `(0,365)-(384,639)` theo xác nhận của Khôi. Sau đó Khôi bổ sung person child S3 và skeleton; skeleton có 4 điểm visible và mốc đầu occluded (`UNCERTAIN_SCOPE`). Quang đã kiểm và quyết định giữ skeleton; checker vẫn báo R_SCOPE.
- **wa08 child S3 belt:** Giang đối chiếu ghế booster xanh trống ở d22_d03/d22_wa16: mẫu ghế không có harness tích hợp. Trên wa08, dây 3 điểm rủ sau ghế và vùng vai-ngực của trẻ nhìn rõ nhưng không có dây chéo. Reviewer kiểm ảnh/crop theo GUIDELINE và confirmed `belt=not_fastened`, khớp OMS after; `can_review=true` giữ nguyên.
- **wa08 child S3 pose:** crop xác nhận đầu cúi và tóc che vùng mắt; Giang và Mạnh đồng thuận IDs1/2 là `occluded`. Reviewer confirmed ID1 `(268,324)`, ID2 `(281,312)`, cùng ID7 `occluded` và ID12 `visible`; after pose đã tích hợp. Skeleton vẫn IN_SCOPE.
- **Handoff after của Giang:** OMS checker 5 ảnh/9 box/0 ERROR/1 REVIEW (`R_PENDING` wa08); pose checker 4 ảnh/5 skeleton/0 ERROR/0 REVIEW, 5/5 IN_SCOPE.
- **wa02/wa03/wa08 adult:** các cập nhật box/occluded được kiểm bằng ảnh; OMS after giữ các giá trị đã xác nhận.
- **wa12:** OMS after có adult S3 (`can_review=true`, `belt=unknown`) và item S5. Quyết định `can_review=true` được giữ; `R_PENDING` là REVIEW dự kiến.
- **wa13/wa15/wa17/wa18/wa19/wa20 — belt/harness:** Reviewer mở ảnh gốc từ `class-a-student.zip` và crop vùng thân. Ở từng ảnh, vùng thân quan sát được không có dây xe/harness băng qua người; dây xe nằm cạnh ghế. Ở wa19, dây xanh là quai yếm gắn vào quần, còn dây đỏ xe ở cạnh ghế. Theo quy tắc trong `docs/GUIDELINE.md` (“không thấy dây ở vùng quan sát được” → `not_fastened`), Reviewer confirmed `not_fastened` cho cả sáu ảnh. Các giá trị đã có trong OMS after nhóm; không cần sửa XML. Đây là adjudication bằng ảnh, không phải so sánh với gold.
- **wa13/wa20:** person child S3/S5 và skeleton cùng ảnh/seat đều có trong after. Person/seat và các keypoint pose đã review; wa13 ID12 và wa20 ID13 được chấp nhận là `occluded` theo overlay.
- **wa14/wa19:** noisy prelabel có person trùng ở wa14 và phân loại sai túi S3 ở wa19. OMS after đã giữ một person wa14 và item wa19; Reviewer xác nhận qua handoff/ảnh. Belt person S5 wa19 cũng đã được xác nhận `not_fastened` theo vùng thân nhìn thấy và dây xe nằm bên ghế.
- **wa11:** Handoff Mạnh ghi S5 `unknown`, Bùi ghi `not_fastened`. Reviewer recheck ảnh theo cập nhật mới: dây an toàn đỏ nằm cạnh ghế, không băng qua vùng thân quan sát được của cả person S3 và S5. Chốt cả hai `belt=not_fastened`; `can_review=false` giữ nguyên cho cả hai. OMS after nhóm đã đồng bộ; before và handoff cá nhân giữ nguyên.
- **Kết quả belt/harness wa13/wa15/wa17/wa18/wa19/wa20:** cả sáu đã được Reviewer xác nhận `not_fastened` theo vùng thân nhìn thấy và quy tắc GUIDELINE; nhãn khớp OMS after. Cả bảy mục belt đã đóng trong review log.

Checker noisy prelabel wa11–wa20 báo 10 ảnh/19 box, 3 ERROR và 1 REVIEW: wa11 `E_SEAT_LAYOUT`, wa12/wa19 thiếu belt (`E_SCHEMA`), wa14 `R_DUP_SEAT`. Đây là lỗi prelabel, không phải lỗi của OMS after.

## Phiếu QC và review log

`qc/review_log.csv` có 45 dòng dữ liệu: 7 fixed, 36 confirmed, 2 ignored và không còn mục open. Có 40 dòng Reviewer `quangts2531` và 5 ghi nhận handoff Giang. Wa11 S3/S5 đã chốt `not_fastened` và đồng bộ; sáu ca wa13/wa15/wa17/wa18/wa19/wa20 cũng đã confirmed theo ảnh.

`qc/qc_form.csv` có đủ 8 câu trả lời `yes`, bằng chứng và Reviewer. Mục 5 đã được cập nhật sau khi đồng bộ wa11 và adjudicate sáu ca belt còn lại. Cảnh báo R_SCOPE wa05 vẫn được nêu và giải thích trong báo cáo.

## Kết luận và đầu vào còn thiếu

Đề xuất **Hold**. Để đóng review cần:

1. Coach cần cung cấp gold labels/kết quả chấm nếu cần tính `n_bad`, `n`, tỷ lệ lỗi hoặc accuracy theo ngưỡng. `class-a-student.zip` có manifest, 20 JPEG và noisy prelabel, không có gold annotation; không tự đưa số gold.
2. CVAT server hiện hoạt động: `/tasks/39` và `/tasks/40` trả HTTP 200. Tuy nhiên API `/api/tasks/39` và `/api/tasks/40` trả HTTP 401 trong phiên command line chưa đăng nhập; chưa xác minh được ảnh nguồn hoặc quyền thành viên.
3. Checker báo `R_SCOPE` ở wa05 vì skeleton có 4 điểm visible, dưới ngưỡng 6. Reviewer kiểm ảnh, person box và seat S3 rồi quyết định giữ skeleton; warning được giải thích, không bị xem là ERROR.

## Thành viên và kết quả kiểm tra

`TEAM.md` ghi Khôi, Giang, Mạnh (2A202603079), Bùi Thị Thường (2A202603136, GitHub `viewer1102`) và Nguyễn Việt Quang (2A202603056, GitHub `quangts2531`). Báo cáo cá nhân của cả năm thành viên có trong `report/team/`.

`verify-submission` trả về: “Submission format and final annotation schema OK. Pose coverage, QC evidence and reports need review.” Đã kiểm thủ công đủ 8 ảnh pose-required và 9/9 liên kết pose-person cùng ảnh/seat; thông báo validator không thay cho việc review này và không xác nhận Release. Không chạy metrics khi chưa có gold.

Sau các cập nhật của Giang, Khôi và wa11, checker hiện báo OMS after 20 ảnh/41 box/0 ERROR/9 REVIEW, pose after đủ 8 ảnh pose-required với 9 skeleton/0 ERROR/1 REVIEW (`R_SCOPE` wa05). Compare OMS là 39→41 box và pose là 8→9 skeleton. `strip-metadata` xóa 0 XML; `verify-submission` xác nhận format/schema nhưng vẫn ghi cần review pose coverage, QC evidence và reports. Cả 9 skeleton đã được đối chiếu với person cùng ảnh/seat; R_SCOPE wa05 được giải thích ở trên.

Các lệnh đã dùng từ thư mục gốc repo:

```bash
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
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Reviewer: `quangts2531`.
