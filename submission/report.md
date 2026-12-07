# Báo cáo Gán nhãn & Kiểm tra Chất lượng DMS — Nhóm `day21-g03`



## 1. Tổng quan dữ liệu và phân công

Em thực hiện bài lab trên gói g03 gồm 3 clip tổng hợp, mỗi clip 16 giây, CFR 30 fps và 480 frame; cùng 12 ảnh landmark, trong đó 3 ảnh thật LaPa dùng cho giảng dạy phi thương mại. Mã tài xế là `drv-g03`.

| Clip / Ảnh | Modality | Kịch bản | Người gán chính |
|---|---|---|---|
| `g03-c1` + 4 ảnh (`3` tổng hợp + `g03-c1r_lapa_8604096936_0.jpg`) | `synthetic_rgb` / `rgb` | `fatigue` / `real;lapa;pose;expression` | Nguyễn Gia Huy |
| `g03-c1-r2` + 3 ảnh tổng hợp (`c1`) | `synthetic_rgb` | `fatigue` (độc lập overlap) | Mai Quang Khải |
| `g03-c2` + 4 ảnh (`3` tổng hợp + `g03-c2r_lapa_11895262983_1.jpg`) | `simulated_gray` / `rgb` | `distraction` / `real;lapa;occlusion` | Đoàn Quang Minh |
| `g03-c3` + 4 ảnh (`3` tổng hợp + `g03-c3r_lapa_6590115311_3.jpg`) | `synthetic_rgb` / `rgb` | `occlusion` / `real;lapa;expression` | Nguyễn Quốc Khánh |

---

## 2. Các ca khó và cách xử lý theo guideline `dms-lab-v1.1`

Nhãn và cách xử lý ca khó tuân theo `dms-lab-v1.1`; trái/phải tính theo ảnh.

### 2.1 Clip `g03-c1` (`fatigue`) và ảnh thật `g03-c1r` (quay nghiêng / biểu cảm)

* Nhắm mắt 18–33 đủ 16 frame: event true từ 18, false tại 34. Đoạn 71–85 chỉ 15 frame và ngáp 126–154 chỉ 29 frame đều chưa đủ ngưỡng event.
* Đoạn 466–479 có 14 frame và chạm cuối clip: giữ `eyes_closed_event=true`, `review_reason=partial_event`, `can_review=true`; event là pending, không tính positive.
* C1r quay nghiêng: giữ trạng thái điểm đã gán, bổ sung lý do `pose` cho các cụm bị khuất. Các bất đồng state được phân xử ở mục 4.

### 2.2 Clip `g03-c2` (`distraction`, `simulated_gray`) và ảnh thật `g03-c2r` (che khuất)

* C2 là ảnh xám mô phỏng, không gọi là NIR. Sự kiện nhìn điện thoại 99–128 đủ 30 frame, kết thúc bằng false tại 129. Cúi đầu nhưng không rõ nhìn điện thoại được gán `gaze=other`.
* Ảnh thật c2 có kính râm che kín mắt/lông mày. Sau review, 26 điểm thuộc bốn cụm được chuyển sang `outside`, giữ đủ ID và `visibility_reason=sunglasses`; hết bốn flag VISIBILITY_MIN.

### 2.3 Clip `g03-c3` (`occlusion`) và ảnh thật `g03-c3r` (biểu cảm mạnh)

* Mắt/miệng bị che được gán occluded hoặc unknown theo bằng chứng, có lý do và cờ review. Không nối event qua đoạn thiếu bằng chứng.
* Ngáp 55–84 đủ 30 frame; nhắm mắt 125–139 chỉ 15 frame nên event=false. Nhắm mắt 472–479 chạm cuối clip, giữ pending.
* Bổ sung lý do `hand` cho moingoai ở frame 178, `sunglasses` cho songmui ở 233 và `mask` cho songmui ở 319. Cả box và bảy cụm cùng group. Vị trí lông mày c3r được Nguyễn Gia Huy rà soát và đồng thuận theo xác nhận của người phụ trách.

---

## 3. Kết quả kiểm tra chất lượng theo tầng (Trước / Sau)

Mẫu số được giữ riêng: 1.440 frame state, 600 điểm trên 12 mặt và 5 event đã review. Ba event đủ ngưỡng; hai event pending không được tính positive trong compare. Số lỗi dưới đây dựa trên các đơn vị đã được reviewer chốt và sửa, không lấy số flag làm accuracy.

### Tổng hợp lượt `before` (gộp đủ 6 ZIP của 3 clip & 12 ảnh)

* Checker: **0 blocker, 0 error, 6 review** gồm hai ca biên clip và bốn cụm sau kính râm.
* State: 38 frame cần điều chỉnh theo phân xử và review, gồm 33 frame c1 và 5 frame c2; **38/1.440 = 2,64%**.
* Landmark: 26 điểm thiếu căn cứ ước lượng và 7 điểm occluded thiếu lý do; **33/600 = 5,5%**. Không xác nhận lỗi ở 5 event đã kiểm tra.
* Quyết định trước sửa: **Rework (partial)** vì tầng landmark vượt 5% và không vượt 10%.

### Quá trình review, sửa vòng `after` và quyết định QC

* Đã điền sáu dòng review có quyết định và bằng chứng; bốn flag VISIBILITY_MIN được sửa, hai ca biên được giữ pending. Minh đã review chéo c1.
* Các nhãn c1 và lý do che khuất c1/c3 được sửa trên CVAT, xuất lại và làm sạch metadata. Lượt bổ sung lý do giữ nguyên tọa độ và trạng thái điểm. ZIP before và bản overlap độc lập được giữ nguyên.
* Bản after đủ 6 ZIP, 1.440 frame và 600 điểm. Kiểm tra lại có **0 blocker, 0 error, 2 review** hợp lệ ở cuối c1/c3; không còn điểm occluded/outside thiếu lý do.
* Phiếu QC hoàn tất **54/54 mục**. Trong mẫu đã kiểm tra, không còn lỗi đã xác nhận sau sửa ở ba tầng. `qc/qc_summary.json` kết luận **Release** theo ngưỡng từng tầng ≤5%, đủ quyền và hoàn tất review. README ghi mẫu số, số lỗi và lệnh tái lập quyết định QC; các tệp đầu vào tạm được sinh trong thư mục làm việc.

---

## 4. Đo đồng thuận độc lập (`g03-c1` vs `g03-c1-r2`) và phân xử

`qc/agreement.json` đo đồng thuận giữa hai người gán, không phải accuracy so gold:

* **Events:** TP=1, FP=0, FN=0, F1=1, tIoU=1, không lệch biên vượt ngưỡng; một pending mỗi bên được loại khỏi mẫu số positive.
* **Landmark:** NME≈0,0075; 145/150 điểm trong dung sai ±5 px, không thiếu điểm hay sai visibility. Năm chênh lệch tọa độ nằm ở ảnh frame 28, 81 và 191.
* **State:** before khác 81/480 frame (16,875%); after **`frame_error_rate=0.1` — `48/480` frame (10%)**, còn khác biệt gaze khi nhắm mắt.

**Ba điểm bất đồng chính trên `g03-c1` và hướng phân xử:**
1. Mouth 285–311: chốt `talk` vì miệng mở hẹp/rộng lặp theo nhịp; giữ yawn_event=false.
2. Gaze khi hai mắt đóng: giữ `unknown` vì không xác định được mục tiêu nhìn; không suy road từ hướng đầu.
3. Eyes_closed_event 188–193: chốt `unknown` do mắt tổng hợp unknown, lý do asymmetric và can_review=true.

Em đã áp dụng các kết luận vào bản c1, xuất lại và kiểm tra. Các kết luận trên do Nguyễn Gia Huy kiểm tra và đồng thuận; bản r2 không bị sửa để làm tăng đồng thuận.

---

## 5. Phân tích hạn chế

1. Clip tổng hợp và LaPa ngoài cabin chưa đại diện đầy đủ nhiễu, ánh sáng hay phản xạ NIR thực tế; LaPa không có gold visibility từng điểm.
2. Checker chỉ kiểm cấu trúc và nhất quán nội tại (`accuracy: not_evaluated`). Agreement và kết quả QC không thay thế chấm vị trí trên gold; Release chỉ áp dụng cho mẫu đã kiểm tra.
3. Clip dài 16 giây không đủ cửa sổ 60 giây để kết luận PERCLOS thực tế; schema v1.1 là schema của bài lab.
4. Các máy CVAT có task/job khác nhau. Khi review cần mở đúng clip/frame hoặc tên ảnh; ZIP dùng cho bài đã làm sạch owner/assignee. Ảnh, video và credentials không đưa vào bài nộp.
