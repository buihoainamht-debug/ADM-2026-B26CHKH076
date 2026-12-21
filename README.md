# ADM-2026-B26CHKH076 — Khai phá dữ liệu nâng cao (INT4332)

- **Học viên:** Bùi Hoài Nam — Mã học viên: `B26CHKH076` — Lớp: `M26CQKH03-B` (Thạc sĩ KHMT 2026, PTIT)
- **Dự án xuyên suốt:** Hệ thống thu thập, lưu trữ, tiền xử lý và dự báo nhu cầu thuê xe đạp theo giờ bằng Apache Spark (Local, không dùng Cloud).

## 1. Phiên bản môi trường (Lab 1)
- OS: Linux x86_64 (Debian 12, 2 vCPU, 7.8 GiB RAM) / tương thích Windows 11 + WSL2
- Python: `3.11.2` | Java: `OpenJDK 17.0.21.1` | PySpark: `3.5.10`

## 2. Lệnh cài đặt & thực thi Lab 1
```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/lab1_smoke.py
.venv/bin/python scripts/lab1_explore.py
.venv/bin/python scripts/lab1_ext_e1.py
.venv/bin/python scripts/lab1_ext_e2.py
```

## 3. Nguồn dữ liệu & giấy phép
- Sử dụng nhất quán **Phương án A (Synthetic)** tại `data/raw/hour.csv` (17.544 dòng × 17 cột, `seed=2026`). Chi tiết xem tại `data/PROVENANCE.md`.

## 4. Tóm tắt kết quả Lab 1
- `lab1_smoke.py`: `master=local[2]`, `rows=10000`, `partitions=2`, 5 nhóm × 2.000 bản ghi; kiểm thử đổi 10 nhóm × 1.000 bản ghi đạt 100% và đã khôi phục mặc định.
- `lab1_explore.py`: Xác nhận 17.544 dòng × 17 cột, `cnt` trung bình `143.09` (min `1`, max `388`, std `77.16`).
- Mở rộng **E1**: Median `local[1]` = `0.4058s` vs `local[2]` = `0.3411s` (speedup `1.19x`, hiệu suất song song `59.5%`).
- Mở rộng **E2**: Cao điểm ngày làm việc rơi vào `18h` (`258.98`), `17h` (`258.39`), `7h` (`257.91`), `8h` (`256.83`); kiểm chứng độc lập bằng Python thuần khớp `100%` (`abs_diff = 0.0`).

## 5. Phân tách mã nguồn & khai báo AI
- **Mã có sẵn từ Starter:** `scripts/common.py`, `scripts/lab1_smoke.py`, `scripts/generate_data.py`, `requirements.txt`, `.gitignore`.
- **Mã tự viết / mở rộng:** `scripts/lab1_explore.py` (theo khung hướng dẫn Lab 1), `scripts/lab1_ext_e1.py`, `scripts/lab1_ext_e2.py`, cập nhật `data/PROVENANCE.md` và `README.md`.
- **AI hỗ trợ:** Gemini hỗ trợ kiểm tra cú pháp PySpark, thiết kế biểu đồ Matplotlib và biên tập định dạng báo cáo PDF từ kết quả thực thi thực tế.
"# ADM-2026-B26CHKH076" 
