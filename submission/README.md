# Day 21 DMS · Nhóm g01

Đã có 6 ZIP `before` và 6 ZIP `after`. QC hiện là **Hold** vì nhóm còn thiếu lượt gán độc lập của c1. Lê Việt Long đã tự gán lại để kiểm tra độ nhất quán. Kết quả lượt tự gán và các mục cần xác nhận được ghi trong [báo cáo](report.md) và [phiếu QC](qc/qc_form.csv).

## Phiên bản

CVAT máy c1 2.74.1, dms_lab 1.1.0, guideline dms-lab-v1.1. ZIP video dùng **CVAT for video 1.1**, ZIP landmark dùng **CVAT for images 1.1**. Bản ZIP chuẩn bị nộp giữ tên task, số frame và nhãn, đồng thời loại thông tin tài khoản và mã task/job cục bộ khỏi metadata.

## Chạy lại kết quả

Trong Git Bash, chạy từ gốc repo với môi trường `.venv` đã kích hoạt.

```bash
export PYTHONUTF8=1
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/before --out work/reproduce-before
python -m dms_lab check --input work/reproduce-before --out reports/reproduce-before
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/after --out work/reproduce-after
python -m dms_lab check --input work/reproduce-after --out reports/reproduce-after
python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out qc/reproduce-summary.json
```

Sau khi nhận bản gán độc lập gồm video và ba ảnh tổng hợp của c1, đặt hai ZIP đã làm sạch vào `submission/exports/overlap/`. Hai lệnh sau tạo `submission/qc/agreement.json`.

```bash
python -m dms_lab normalize --manifest submission/manifest --input submission/exports/overlap --out work/reproduce-overlap
python -m dms_lab compare --ref work/reproduce-after --pred work/reproduce-overlap --intersect --out submission/qc/agreement.json
```

## Đóng góp

| Thành viên | Mã học viên | Đóng góp |
|---|---|---|
| Lê Việt Long | 2A202603043 | Phụ trách c1, dùng Codex hỗ trợ gán nhãn lượt đầu, tự thực hiện lượt gán lại c1 và gom ZIP của nhóm. |
| Phạm Tiến Phát | 2A202603063 | Phụ trách c2. Gán state và landmark, gửi ZIP `before` và `after`. |
| Nguyễn Văn Quang | 2A202603200 | Phụ trách c3. Gán state và landmark, gửi ZIP `before` và `after`. |
