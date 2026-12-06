<h1 align="center">Avitech LED</h1>

<p align="center">
  Thanh LED chiếu sáng / báo hiệu nhỏ gọn dùng 2 LED SMD 2835 — thiết kế bằng <b>KiCad</b>, thư viện đóng gói sẵn trong dự án.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white" alt="KiCad 10">
  <img src="https://img.shields.io/badge/PCB-2%20l%E1%BB%9Bp%20%C2%B7%201.6%20mm-2E7D32" alt="2 layers, 1.6 mm">
  <img src="https://img.shields.io/badge/K%C3%ADch%20th%C6%B0%E1%BB%9Bc-50%20%C3%97%207.6%20mm-555555" alt="50 x 7.6 mm">
  <img src="https://img.shields.io/badge/DRC-0%20l%E1%BB%97i-brightgreen" alt="DRC passed">
  <img src="https://img.shields.io/badge/Revision-V2.0-orange" alt="V2.0">
</p>

<p align="center">
  <img src="docs/pcb-3d.png" width="95%" alt="Avitech LED – 3D render">
</p>

---

## Mục lục

- [Tổng quan](#tổng-quan)
- [Thông số kỹ thuật](#thông-số-kỹ-thuật)
- [Sơ đồ nguyên lý](#sơ-đồ-nguyên-lý)
- [Layout PCB](#layout-pcb)
- [Danh sách linh kiện (BOM)](#danh-sách-linh-kiện-bom)
- [Đấu nối & cấp nguồn](#đấu-nối--cấp-nguồn)
- [Mở dự án](#mở-dự-án)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)

## Tổng quan

**Avitech LED V2.0** là một thanh PCB dạng dải hẹp gồm 2 LED SMD 2835 đặt ở hai đầu, mỗi LED có điện trở hạn dòng riêng. Nguồn cấp qua hai pad hàn **+ / −** ở giữa mạch, hai lỗ **M3** để bắt vít cố định.

Dự án được đóng gói **self-contained**: toàn bộ symbol, footprint và model 3D nằm trong thư mục `libs/` và được tham chiếu qua `${KIPRJMOD}`, nên clone về là mở được ngay, không bị thiếu thư viện.

## Thông số kỹ thuật

| Thông số | Giá trị |
|---|---|
| Kích thước PCB | 50.05 × 7.55 mm |
| Số lớp / độ dày | 2 lớp, 1.6 mm |
| LED | 2 × SMD 2835 (PLCC-2) |
| Điện trở hạn dòng | 2 × 100 Ω, 0805 |
| Đầu vào nguồn | 2 pad hàn 2.0 × 2.0 mm (TP1 `+`, TP2 `−`) |
| Lắp đặt | 2 lỗ M3 (Ø 3.2 mm) |
| Đổ đồng | GND trên lớp Top |
| Độ rộng track | 0.2 mm |
| Kiểm tra thiết kế | DRC: 0 lỗi, 0 net chưa nối |

## Sơ đồ nguyên lý

Hai nhánh **điện trở + LED** mắc song song giữa `+` và `GND`, mỗi LED có điện trở riêng nên dòng qua hai LED đều nhau.

<p align="center">
  <img src="docs/schematic.svg" width="520" alt="Schematic">
</p>

```
TP1 (+) ──┬── R1 100Ω ──▶|── D1 ──┐
          │                       │
          └── R2 100Ω ──▶|── D2 ──┴── GND ── TP2 (−)
```

## Layout PCB

| Mặt trên |
|:---:|
| <img src="docs/pcb-top.png" width="90%" alt="PCB top"> |
| **Mặt dưới** |
| <img src="docs/pcb-bottom.png" width="90%" alt="PCB bottom"> |

## Danh sách linh kiện (BOM)

| Ký hiệu | SL | Giá trị | Footprint | Ghi chú |
|---|:---:|---|---|---|
| D1, D2 | 2 | LED 2835 | `LED_PLCC_2835` | Chọn màu theo nhu cầu |
| R1, R2 | 2 | 100 Ω | `R_0805_2012Metric` | ≥ 1/8 W |
| TP1, TP2 | 2 | Pad hàn | `TestPoint_Pad_2.0x2.0mm` | Đầu vào `+` / `−` |
| — | 2 | Lỗ M3 | `MountingHole_3.2mm_M3` | Không cần linh kiện |

## Đấu nối & cấp nguồn

Hàn dây nguồn vào pad **`+`** (TP1) và **`−`** (TP2).

Dòng qua mỗi LED: **I = (V<sub>in</sub> − V<sub>f</sub>) / 100 Ω**

Ví dụ với LED trắng (V<sub>f</sub> ≈ 3.0 V):

| Nguồn | Dòng mỗi LED | Công suất trên điện trở | Ghi chú |
|:---:|:---:|:---:|---|
| 3.3 V | ≈ 3 mA | ≈ 1 mW | Sáng nhẹ, dùng làm đèn báo |
| **5 V** | **≈ 20 mA** | **≈ 40 mW** | **Khuyến nghị** |
| 12 V | ≈ 90 mA | ≈ 0.8 W | ❌ Quá dòng — cần tăng điện trở (≈ 470 Ω) |

> [!NOTE]
> V<sub>f</sub> thay đổi theo màu LED (đỏ ≈ 2.0 V, trắng/xanh ≈ 3.0 V). Tính lại dòng theo datasheet của LED bạn dùng.

## Mở dự án

Yêu cầu **KiCad 10** trở lên (file đã lưu ở định dạng KiCad 10, các bản cũ hơn không mở được).

```bash
git clone https://github.com/Shuzukochan/Avitech-Led.git
```

Mở `Avitech-Led.kicad_pro` bằng **File → Open Project…** — symbol, footprint và model 3D tự load từ `libs/`, không cần cấu hình đường dẫn.

**Xuất file sản xuất (Gerber + drill)** bằng dòng lệnh:

```bash
kicad-cli pcb export gerbers -o gerber/ Avitech-Led.kicad_pcb
kicad-cli pcb export drill   -o gerber/ Avitech-Led.kicad_pcb
```

## Cấu trúc thư mục

```text
Avitech-Led/
├── Avitech-Led.kicad_pro       # Project KiCad
├── Avitech-Led.kicad_sch       # Sơ đồ nguyên lý
├── Avitech-Led.kicad_pcb       # Layout PCB
├── sym-lib-table               # Bảng thư viện symbol (cục bộ)
├── fp-lib-table                # Bảng thư viện footprint (cục bộ)
├── docs/                       # Ảnh render 3D, sơ đồ nguyên lý
└── libs/
    ├── Avitech-Led.kicad_sym   # Symbol
    ├── Avitech-Led.pretty/     # Footprint: LED 2835, R 0805, test pad, lỗ M3
    └── 3dmodels/               # Model 3D (.step / .stp)
```
