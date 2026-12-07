# Phân công nhóm — Day 21 · DMS (`day21-g03`)

* **Repo fork:** `K5-L2-Track2-DAY21-MaiQuangKhai-DMS`
* **Gói dữ liệu:** `day21-g03-package.zip` (`driver_id = drv-g03`, `face_uid = <clip_id>-drv`)
* **Quy mô:** 4 thành viên · Thời lượng mục tiêu: ~2,5–3 giờ (gán nhãn song song ~1 giờ)

---

## 1. Bảng phân công thành viên

| Thành viên | Vai chính (Gán nhãn CVAT — làm song song) | Lệnh tạo task CVAT (chạy dry-run trước, rồi `--apply`) | Vai phụ (QC, Review, Report & Nộp bài) |
|---|---|---|---|
| **Mai Quang Khải** *(Nhóm trưởng)* | **Gán độc lập `g03-c1` (`-r2`)**: video `g03-c1` (`fatigue`, `synthetic_rgb`) + **3 ảnh landmark tổng hợp** *(không có ảnh thật LaPa, chỉ gán 1 lượt duy nhất, không cần sửa vòng 2)*. **Không xem bài của Nguyễn Gia Huy** trước khi xuất `overlap`. | `python -m dms_lab create-tasks --clips c1 --replica 2 --apply` | **Data Engineer & Nộp bài:** Gom 6 ZIP `before`, 6 ZIP `after`, 2 ZIP `overlap`; làm sạch `<owner>`/`<assignee>` trong XML; chạy lệnh CLI `normalize`, `check`, `compare --intersect`, `qc` trên máy đã cài sẵn; đóng gói `submission/`, commit, push và gắn tag `day21-submission`. |
| **Nguyễn Gia Huy** | Clip **`g03-c1`** (`fatigue`, `synthetic_rgb`) + 4 ảnh landmark (`3` tổng hợp + ảnh thật `g03-c1r_lapa_8604096936_0.jpg`, tâm mặt `(740, 800)`, rộng ~460 px). | `python -m dms_lab create-tasks --clips c1 --apply` | **Reviewer / Adjudicator chính:** Mở `reports/before/report.html`, kiểm chứng flag của `c2` & `c3`, lập và điền `qc/review_log.csv` (≥ 3 flag khác nhau, đủ `status`, `decision`, `evidence_ref`), điều phối sửa lỗi vòng 2 và chủ trì phân xử bất đồng `c1` với Mai Quang Khải. |
| **Đoàn Quang Minh** | Clip **`g03-c2`** (`distraction`, `simulated_gray`) + 4 ảnh landmark (`3` tổng hợp + ảnh thật `g03-c2r_lapa_11895262983_1.jpg`, tâm mặt `(370, 442)`, rộng ~286 px). | `python -m dms_lab create-tasks --clips c2 --apply` | **Cross-Reviewer & Phiếu QC:** Review chéo các flag của clip `c1` (để Nguyễn Gia Huy không tự duyệt mình), bổ sung dòng review vào `qc/review_log.csv`, và điền chi tiết phiếu `qc/qc_form.csv` (mục A1–A8, B1–B7 cho từng clip). |
| **Nguyễn Quốc Khánh** | Clip **`g03-c3`** (`occlusion`, `synthetic_rgb`) + 4 ảnh landmark (`3` tổng hợp + ảnh thật `g03-c3r_lapa_6590115311_3.jpg`, tâm mặt `(296, 393)`, rộng ~247 px). | `python -m dms_lab create-tasks --clips c3 --apply` | **Report & Tài liệu nộp:** Viết `submission/report.md` (1–2 trang: ca khó, số liệu trước/sau theo tầng, cách phân xử, phân tích hạn chế), viết `submission/README.md` (lệnh tái lập, phiên bản CVAT/`dms_lab`/guideline, bảng đóng góp 4 thành viên), và kiểm chéo thư mục `submission/` trước khi gắn tag. |

---

## 2. Quy trình & Mốc phối hợp (3 giờ)

| Mốc | Việc cần làm | Ai làm | Sản phẩm đầu ra |
|---|---|---|---|
| **0:00 – 0:15** | Clone repo, giải nén `day21-g03-package.zip`, chạy `prepare`, `preflight --cvat on` (`0 FAIL`, `[PASS] CVAT auth`) và tự thử nhanh E1–E4 (`STUDENT_LAB.md` §5.1). | Cả 4 người *(Khải đã xong bước cài đặt)* | Task CVAT tạo xong cho từng người |
| **0:15 – 1:15** | Gán nhãn song song trên CVAT cục bộ. Dùng chung `driver_id=drv-g03`, `face_uid=<clip_id>-drv`. Ảnh LaPa gán đúng mặt theo tọa độ tâm ở bảng trên. | Huy (`c1`), Minh (`c2`), Khánh (`c3`), Khải (`c1-r2` độc lập) | Nhãn đã Save trên CVAT |
| **1:15 – 1:35** | Huy, Minh, Khánh chạy `export --out exports/before` + gửi 2 ZIP cho Khải. Khải chạy `export --replica 2 --out exports/overlap`. Khải gom đủ 6 ZIP `before`, xóa PII trong XML, chạy `normalize` + `check` và gửi `reports/before/` cho cả nhóm. | Cả 4 người (Khải gom & chạy CLI) | `exports/before/` (6 ZIP), `exports/overlap/` (2 ZIP), `reports/before/` |
| **1:35 – 2:15** | Huy review `c2`, `c3`; Minh review `c1` → điền `qc/review_log.csv` (đủ `status`, `decision`, `evidence_ref`). Huy, Minh, Khánh sửa lỗi `confirmed` trên CVAT → Save → `export --out exports/after` → gửi lại Khải. Khải chạy lại `normalize` + `check` vào `work/after` & `reports/after`. | Huy, Minh (review); Huy, Minh, Khánh (sửa); Khải (chạy CLI) | `qc/review_log.csv`, `exports/after/` (6 ZIP), `work/after/`, `reports/after/` |
| **2:15 – 2:35** | Khải chạy `normalize` cho `overlap` và `compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json`. Huy, Khải, Minh phân xử bất đồng `c1`. Khải chạy `dms_lab qc` tạo `qc_summary.json` & khung `qc_form.csv`; Minh điền xong `qc/qc_form.csv`. | Khải (CLI), Huy + Khải + Minh (phân xử), Minh (phiếu QC) | `qc/agreement.json`, `qc/qc_summary.json`, `qc/qc_form.csv` |
| **2:35 – 3:00** | Khánh hoàn thiện `submission/report.md` và `submission/README.md`. Khải gom toàn bộ file vào `submission/` (số ít, theo `SUBMISSION.md`), Khánh kiểm chéo không có ảnh/video/`.env`/PII. Khải commit, push, gắn tag `day21-submission` và nộp link trên LMS trước 23:59. | Khánh (viết & QA), Khải (đóng gói & nộp) | `submission/` đầy đủ, tag `day21-submission` trên GitHub |

---

## 3. Quy tắc bắt buộc để không mất điểm

1. **Độc lập overlap:** Mai Quang Khải không xem nhãn/clip của Nguyễn Gia Huy trước khi xuất xong `exports/overlap/`.
2. **Làm sạch PII trong ZIP trước khi `normalize`:** Xóa tên thật/email trong `<owner>` hoặc `<assignee>` của `annotations.xml` bên trong các file ZIP trước khi chạy `normalize`, `check`, `compare`.
3. **Thư mục nộp là `submission/` (số ít):** Không commit `data/`, `.env`, ảnh/video, `day21-g03-package.zip`, hay `day21-demo-show-deck.html`.
4. **Mẫu bảng đóng góp cho `submission/README.md`** (copy sang `submission/README.md` khi nộp):

| Thành viên | Đóng góp |
|---|---|
| Mai Quang Khải | Gán độc lập overlap `g03-c1-r2`, gom ZIP & làm sạch PII, chạy pipeline `normalize`/`check`/`compare`/`qc`, đóng gói `submission/` và gắn tag nộp bài. |
| Nguyễn Gia Huy | Gán `g03-c1` (video + 4 ảnh landmark gồm LaPa `g03-c1r`), review chính `c2`/`c3`, lập `qc/review_log.csv`, sửa lỗi vòng 2 và phân xử bất đồng `c1`. |
| Đoàn Quang Minh | Gán `g03-c2` (video + 4 ảnh landmark gồm LaPa `g03-c2r`), review chéo `c1`, sửa lỗi vòng 2 và hoàn thiện phiếu `qc/qc_form.csv`. |
| Nguyễn Quốc Khánh | Gán `g03-c3` (video + 4 ảnh landmark gồm LaPa `g03-c3r`), sửa lỗi vòng 2, viết `submission/report.md`, `submission/README.md` và kiểm chéo gói nộp. |

---

## 4. Trạng thái hiện tại & Việc còn lại của 3 thành viên

**Đã hoàn thành & đẩy lên `submission/`:**
* Bản overlap `g03-c1-r2` của Mai Quang Khải (`submission/exports/overlap/`).
* Toàn bộ 6 ZIP vòng `before` (`submission/exports/before/`), `normalize` (`1440` state frames, `5` events, `600` landmarks, `12` faces, `0` issues) và báo cáo `submission/qc/before/` (`0` blocker, `0` error, `6` review).
* Khung `submission/qc/review_log.csv`, `submission/qc/qc_form.csv` và số liệu đồng thuận `submission/qc/agreement.json` (`events F1=1.0`, `landmarks NME=0.0075`, `states frame_error_rate=0.16875`).

**Việc cần làm ngay (pull `main` về để xem `submission/qc/` rồi gửi lại cho Mai Quang Khải):**

1. **Nguyễn Gia Huy (`g03-c1` & Review chính):**
   * Mở `submission/qc/before/report.html` để xem các flag `review` của `c2` (`4` flag `VISIBILITY_MIN` trên `g03-c2r`) và `c3` (`EVENT_DURATION` `472..479` `pending`).
   * Điền `submission/qc/review_log.csv` (cột `status`, `decision`, `evidence_ref` cho ≥ 3 flag khác nhau).
   * Cùng Khải & Minh phân xử 3 điểm lệch `c1` trong `agreement.json`: `mouth` (`285..311`: `other_open` vs `talk`), `gaze` khi nhắm mắt (`unknown` vs `road`), `eyes_closed_event` (`188..193`: `false` vs `unknown`).
   * Sửa nhãn đã chốt trên CVAT (nếu có), Save và gửi **2 ZIP `c1` vòng `after`** + **`review_log.csv`** cho Khải.
2. **Đoàn Quang Minh (`g03-c2` & Phiếu QC):**
   * Kiểm tra 4 flag `VISIBILITY_MIN` trên ảnh thật `g03-c2r` (nếu mất căn cứ thì chuyển điểm sang `outside + visibility_reason`, hoặc nếu đủ căn cứ ước lượng thì giữ `occluded` và ghi `false_positive` trong `review_log.csv`), Save và gửi **2 ZIP `c2` vòng `after`** cho Khải.
   * Điền đầy đủ `submission/qc/qc_form.csv` (mục `A1–A8`, `B1–B7` cho 6 clip, ghi rõ `result`, `issue_id`, `evidence`, `reviewer`, `reviewed_at`).
3. **Nguyễn Quốc Khánh (`g03-c3` & Báo cáo nộp):**
   * `g03-c3` chỉ có 1 flag `review` hợp lệ (`EVENT_DURATION` `472..479` `pending` ở biên clip), không có lỗi — xuất lại **2 ZIP `c3` vòng `after`** (hoặc xác nhận giữ nguyên bản `before`).
   * Viết **`submission/report.md`** (1–2 trang: ca khó, số liệu `before`/`after` theo 3 tầng, cách phân xử `c1`, quyết định QC `Release`/`Hold`/`Rework`, hạn chế).
   * Viết **`submission/README.md`** (lệnh `python -m dms_lab` chạy lại, phiên bản `CVAT 2.81.1, dms_lab 1.1.0, guideline dms-lab-v1.1`, và bảng đóng góp 4 thành viên ở mục 3).

