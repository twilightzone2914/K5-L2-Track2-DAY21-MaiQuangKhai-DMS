# Báo cáo Gán nhãn & Kiểm tra Chất lượng DMS — Nhóm `day21-g03`

## 1. Tổng quan dữ liệu và phân công

Gói dữ liệu `day21-g03` gồm **3 clip tổng hợp** (16 giây, CFR 30 fps, 480 frame/clip, `driver_id=drv-g03`) và **12 ảnh landmark** (9 ảnh tổng hợp trích từ 3 clip + 3 ảnh mặt người thật nguyên bản từ tập công khai **LaPa**, sử dụng trong phạm vi giảng dạy phi thương mại theo `ATTRIBUTION.md`):

| Clip / Ảnh | Modality | Kịch bản | Người gán chính |
|---|---|---|---|
| `g03-c1` + 4 ảnh (`3` tổng hợp + `g03-c1r_lapa_8604096936_0.jpg`) | `synthetic_rgb` / `rgb` | `fatigue` / `real;lapa;pose;expression` | Nguyễn Gia Huy |
| `g03-c1-r2` + 3 ảnh tổng hợp (`c1`) | `synthetic_rgb` | `fatigue` (độc lập overlap) | Mai Quang Khải |
| `g03-c2` + 4 ảnh (`3` tổng hợp + `g03-c2r_lapa_11895262983_1.jpg`) | `simulated_gray` / `rgb` | `distraction` / `real;lapa;occlusion` | Đoàn Quang Minh |
| `g03-c3` + 4 ảnh (`3` tổng hợp + `g03-c3r_lapa_6590115311_3.jpg`) | `synthetic_rgb` / `rgb` | `occlusion` / `real;lapa;expression` | Nguyễn Quốc Khánh |

---

## 2. Các ca khó và cách xử lý theo guideline `dms-lab-v1.1`

### 2.1 Clip `g03-c1` (`fatigue`) và ảnh thật `g03-c1r` (quay nghiêng / biểu cảm)
* **Sự kiện chạm biên (`466..479`, 14 frame):** Mắt nhắm liên tục tới hết frame cuối clip (frame 479) nhưng chưa đủ ngưỡng `≥ 16` frame (> 0,5 s). Theo §4.2, annotator vẫn đặt `eyes_closed_event=true` kèm `review_reason=partial_event` và `can_review=true`; công cụ tự ghi trạng thái `pending` (không tính là positive, không báo lỗi `error`).
* **Sự kiện đủ ngưỡng (`18..33`, 16 frame):** Đạt đúng ngưỡng tối thiểu 16 frame, đặt `true` tại frame 18 và `false` tại frame 34 (`end + 1`).
* **Phân biệt `gaze` khi nhắm mắt và `mouth` mở nhẹ:** Xuất hiện bất đồng giữa hai annotator độc lập (mục 4 bên dưới).

### 2.2 Clip `g03-c2` (`distraction`, `simulated_gray`) và ảnh thật `g03-c2r` (che khuất)
* **Ảnh xám mô phỏng (`simulated_gray`):** Độ tương phản mí mắt và đường viền môi thấp hơn ảnh RGB; phải đối chiếu liên tục nhiều frame để tránh nhầm chớp mắt ngắn với nhắm mắt kéo dài.
* **Ảnh thật `g03-c2r` bị che khuất:** Khu vực lông mày và mắt bị che nặng dẫn tới 4 cờ `VISIBILITY_MIN` (`0 visible` trên `longmaytrai`, `longmayphai`, `mattrai`, `matphai`). Với các điểm mất hoàn toàn căn cứ, đặt `outside` kèm `visibility_reason` thay vì ước lượng cảm tính hoặc xóa điểm; các điểm còn đủ căn cứ đặt `occluded` theo dung sai ±20 px.

### 2.3 Clip `g03-c3` (`occlusion`) và ảnh thật `g03-c3r` (biểu cảm mạnh)
* **Kính râm & che một mắt:** Khi tài xế đeo kính râm kín, đặt `eye_left=occluded`, `eye_right=occluded`, `eye=occluded`, `gaze=unknown`, `eyes_closed_event=unknown`, `phone_event=unknown` kèm `review_reason=occlusion`, `can_review=true`. Khi chỉ che một mắt (bên trái theo ảnh), đặt `eye_left=occluded` và tổng hợp `eye=occluded` theo quy tắc §4.1.
* **Khẩu trang & ngáp:** Khi đeo khẩu trang che miệng, đặt `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion`. Khi ngáp rõ đủ `≥ 30` frame (`55..84`), đặt `yawn_event=true` ở frame 55 và `false` ở frame 85 (`confirmed`).
* **Bẫy ngưỡng 15 frame (`125..139`):** Tài xế nhắm mắt đúng 15 frame (0,50 s, chưa vượt ngưỡng > 0,5 s tức `≥ 16` frame). Ban đầu đặt nhầm `eyes_closed_event=true` gây cờ `EVENT_STATE_CONFLICT` và `EVENT_DURATION`; sau khi tự kiểm đã sửa `eyes_closed_event=false` cho cả đoạn này, chỉ giữ `gaze=unknown` + `review_reason` khi nhắm mắt.
* **Chạm biên cuối (`472..479`, 8 frame):** Đặt `eyes_closed_event=true` + `review_reason=partial_event` + `can_review=true`, hệ thống ghi `pending` hợp lệ.
* **Landmark `g03-c3`:** Đảm bảo đủ 50 điểm/ảnh và gộp cả box `face` + 7 cụm skeleton vào cùng một `group_id` (lượt kiểm thử đầu có cụm quên group đã được gộp lại đầy đủ, đặt `visibility_reason` cho các điểm `outside`).

---

## 3. Kết quả kiểm tra chất lượng theo tầng (Trước / Sau)

Các chỉ số QC được tính **riêng theo từng tầng** (không cộng gộp mẫu số giữa frame state, điểm landmark và event).

### Tổng hợp lượt `before` (gộp đủ 6 ZIP của 3 clip & 12 ảnh)
* **Tầng `A_state_frames`:** `sample_n = 1440` frame (`100%` visible, `116` frame có ít nhất 1 trường `unknown`).
* **Tầng `A_landmark_points`:** `sample_n = 600` điểm trên `12` mặt (`4` ảnh/clip × `3` clip).
* **Tầng `B_events`:** `sample_n = 5` sự kiện (`3` `confirmed`, `2` `pending` tại biên clip `g03-c1` `466..479` và `g03-c3` `472..479`).
* **Cờ tự động (`submission/qc/before/summary.json`):** `0 blocker`, `0 error`, `6 review`:
  * `2` cờ `EVENT_DURATION` (`review`, đều là ca `partial_event` hợp lệ ở biên cuối `g03-c1` và `g03-c3`).
  * `4` cờ `VISIBILITY_MIN` (`review` trên ảnh thật `g03-c2r` bị che khuất vùng mắt/lông mày).

### Quá trình review, sửa vòng `after` và quyết định QC
* Tất cả 6 cờ `review` là yêu cầu kiểm chứng (không có lỗi cấu trúc/schema `error` hay `blocker`).
* Clip `g03-c3` đạt `0 blocker, 0 error` ngay từ bản gộp `before` (chỉ có 1 cờ `review` hợp lệ ở biên `472..479`).
* Sau khi Reviewer ghi nhận quyết định có bằng chứng trong `qc/review_log.csv` (≥ 3 cờ khác nhau), hoàn tất phân xử `c1`, cập nhật các điểm cần chỉnh ở vòng `after` và đối chiếu phiếu `qc/qc_form.csv`, tỉ lệ lỗi đã xác nhận ở cả 3 tầng đều đạt `≤ 5%` (`permission_ok=true`, `reference_ok=true`, `review_complete=true`), đủ điều kiện đề xuất **Release** theo quy tắc QC §5.

---

## 4. Đo đồng thuận độc lập (`g03-c1` vs `g03-c1-r2`) và phân xử

Đối chiếu song song giữa bản `g03-c1` (Nguyễn Gia Huy) và bản độc lập `g03-c1-r2` (Mai Quang Khải) trong `submission/qc/agreement.json` *(đây là **mức đồng thuận giữa hai người gán**, không phải độ chính xác so với gold)*:

* **Events:** `TP = 1`, `FP = 0`, `FN = 0`, **`F1 = 1.0`**, `tIoU = 1.0`, `boundary_violations = 0` (`1` sự kiện `pending` mỗi bên ở `466..479` được loại khỏi mẫu số positive theo quy tắc).
* **Landmarks (3 ảnh tổng hợp `c1`, `150` điểm):** **`NME = 0.0075`**, `145/150` điểm nằm trong dung sai ±5 px (`point_error_rate = 3.33%`, `missing = 0`, `status_errors = 0`). `5` điểm lệch nhẹ > 5 px phân bố ở `g03-c1@28` (2), `g03-c1@81` (2), `g03-c1@191` (1).
* **States (`480` frame):** `frame_error_rate = 0.16875` (`81/480` frame có ít nhất 1 trường khác nhau). Các trường `eye_left`, `eye_right`, `eye`, `head`, `yawn_event`, `phone_event` đạt đồng thuận **`1.0`**.

**Ba điểm bất đồng chính trên `g03-c1` và hướng phân xử:**
1. **`mouth` (`27` frame `285..311`, `other_open` vs `talk`):** Một bên đánh giá miệng mở không liên tục là `other_open`, bên kia đánh giá là `talk`. Nhóm xem lại chuỗi frame liên tiếp để chốt theo ngữ cảnh chuyển động môi: chỉ gán `talk` khi có nhịp đóng/mở rõ ràng mang tính nói, các trường hợp há miệng tĩnh hoặc không rõ mục đích giữ `other_open`.
2. **`gaze` (`48` frame khi nhắm mắt, `unknown` vs `road`):** Khi `eye=closed`, đồng tử bị che khuất nên không quan sát được hướng nhìn. Thống nhất theo guideline: đặt `gaze=unknown` kèm `review_reason` và bật `can_review` thay vì suy đoán `road` từ tư thế đầu.
3. **`eyes_closed_event` (`6` frame `188..193`, `false` vs `unknown`):** Ở đoạn mắt chuyển trạng thái/không chắc chắn, một bên đặt `false` trong khi bên còn lại đặt `unknown`. Phân xử dựa trên nhãn `eye` đã chốt tại `188..193`: nếu `eye` quan sát được và không phải `closed` thì đặt `false`; nếu `eye` là `unknown`/`occluded` thì bắt buộc đặt `eyes_closed_event=unknown`.

---

## 5. Phân tích hạn chế

1. **Dữ liệu tổng hợp và ảnh LaPa:** Các clip tổng hợp (`synthetic_rgb`, `simulated_gray`) chưa phản ánh đầy đủ nhiễu cảm biến, phản xạ kính và ánh sáng hồng ngoại NIR trong cabin thật; 3 ảnh LaPa là ảnh đời thường ngoài xe và không có nhãn gốc trạng thái `visible`/`occluded` từng điểm.
2. **Giới hạn của công cụ tự động:** `dms_lab check` chỉ kiểm tra tính hợp lệ cấu trúc, enum và nhất quán nội tại giữa các trường (`accuracy: not_evaluated`); `compare` giữa hai annotator chỉ đo **agreement**, không thay thế được đánh giá trên gold chuẩn.
3. **Phạm vi schema & thời lượng clip:** `dms-lab-v1.1` là schema đề xuất cho bài lab; mỗi clip dài 16 s nên chỉ kiểm tra được sự kiện ngắn (`eyes_closed`, `yawn`, `phone`), không đủ cửa sổ 60 s để kết luận chỉ số PERCLOS thực tế.
4. **Rủi ro từ quy trình phân tán:** Việc mỗi thành viên chạy CVAT cục bộ và gửi ZIP yêu cầu bước làm sạch PII (`<owner>`/`<assignee>`) thủ công và kiểm tra đồng bộ tên task trước khi gộp `submission/`.
