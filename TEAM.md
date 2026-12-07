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

> **Vì sao phần việc của Mai Quang Khải nhẹ và nhanh nhất:**
> 1. Bản `-r2` chỉ gồm **3 ảnh landmark tổng hợp** (không phải gán ảnh người thật LaPa vốn khó và tốn thời gian nhất) và **chỉ gán 1 lượt duy nhất** (không phải mở CVAT sửa vòng 2 `after`).
> 2. Môi trường `.venv`, gói `g03` và `dms_lab` đã được cài sẵn trên máy của Mai Quang Khải, nên phần Data Engineer & đóng gói chỉ tốn ~15–20 phút chạy lệnh CLI tự động.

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
