# Day 21 · DMS Annotation & Quality Lab — Nhóm `day21-g03`

## Phiên bản công cụ & guideline

* **CVAT Community:** `2.81.1` (máy nhóm trưởng & gộp bài; máy gán `c3` chạy `2.81.0`)
* **Toolkit:** `dms_lab 1.1.0`
* **Guideline:** `dms-lab-v1.1` (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`)
* **Gói dữ liệu:** `day21-g03-package.zip` (`driver_id=drv-g03`)

---

## Bảng đóng góp thành viên

| Thành viên | Đóng góp |
|---|---|
| Mai Quang Khải | Gán độc lập overlap `g03-c1-r2`, gom ZIP & làm sạch PII, chạy pipeline `normalize`/`check`/`compare`/`qc`, đóng gói `submission/` và gắn tag nộp bài. |
| Nguyễn Gia Huy | Gán `g03-c1` (video + 4 ảnh landmark gồm LaPa `g03-c1r`), review chính `c2`/`c3`, lập `qc/review_log.csv`, sửa lỗi vòng 2 và phân xử bất đồng `c1`. |
| Đoàn Quang Minh | Gán `g03-c2` (video + 4 ảnh landmark gồm LaPa `g03-c2r`), review chéo `c1`, sửa lỗi vòng 2 và hoàn thiện phiếu `qc/qc_form.csv`. |
| Nguyễn Quốc Khánh | Gán `g03-c3` (video + 4 ảnh landmark gồm LaPa `g03-c3r`), sửa lỗi vòng 2, viết `submission/report.md`, `submission/README.md` và kiểm chéo gói nộp. |

---

## Lệnh tái lập kết quả (`python -m dms_lab`)

Chạy từ gốc repo (sau khi giải nén gói đề `day21-g03-package.zip` vào `data/` và cấu hình `.env`):

```bash
# 1. Chuẩn bị & kiểm tra môi trường trước khi tạo task
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Tạo task trên CVAT cục bộ của từng thành viên (dry-run trước, rồi --apply)
python -m dms_lab create-tasks --clips c1 --apply              # Nguyễn Gia Huy
python -m dms_lab create-tasks --clips c2 --apply              # Đoàn Quang Minh
python -m dms_lab create-tasks --clips c3 --apply              # Nguyễn Quốc Khánh
python -m dms_lab create-tasks --clips c1 --replica 2 --apply  # Mai Quang Khải (độc lập)

# 3. Export annotations-only lượt before (và overlap cho -r2)
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap

# 4. Gom 6 ZIP before (đã xóa PII trong <owner>/<assignee>), chuẩn hóa & kiểm tra QC
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 5. Export, chuẩn hóa & kiểm tra QC lượt after
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 6. Đo đồng thuận độc lập trên phần giao c1 & sinh quyết định / phiếu QC
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

---

## Cấu trúc thư mục `submission/`

* `manifest/`: `clips.csv`, `frame_map.csv` từ gói `day21-g03`.
* `exports/before/`, `exports/after/`, `exports/overlap/`: các tệp ZIP annotations-only (không chứa ảnh/video, đã xóa thông tin cá nhân trong `<owner>`/`<assignee>`).
* `normalized/`: đầu ra chuẩn hóa (`states.csv`, `landmarks.csv`, `faces.csv`, `events.csv`, `unknown.csv`, `normalization_report.json`).
* `qc/before/`, `qc/after/`: `issues.csv`, `summary.json`, `report.html`.
* `qc/review_log.csv`, `qc/agreement.json`, `qc/qc_form.csv`, `qc/qc_summary.json`: nhật ký review, kết quả đồng thuận, phiếu QC và quyết định QC theo tầng.
* `report.md`: báo cáo tổng hợp ca khó, số liệu trước/sau, phân xử bất đồng và hạn chế.
