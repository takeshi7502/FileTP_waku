# FileTP_waku

Bộ dữ liệu tọa độ dịch chuyển (Teleport JSON) cho **Genshin Impact**, đồng bộ 1-1 giữa hai ngôn ngữ **Tiếng Việt (`TiengViet`)** và **English (`English`)**, sắp xếp theo thứ tự phiên bản quốc gia từ `1.0` đến `7.0`.

- **Tổng số tệp:** 873 tệp `.json` / ngôn ngữ
- **Tổng số điểm:** 45.032 điểm tọa độ / ngôn ngữ
- **Thư mục:** 52 thư mục / ngôn ngữ (đánh số thống nhất)

## Cấu trúc thư mục / Folder Structure

| Mã | Tiếng Việt (`TiengViet/`) | English (`English/`) | Phiên bản | Tệp | Điểm |
| :-: | :--- | :--- | :---: | --: | --: |
| `00` | `00 - Điểm Dịch Chuyển` | `00 - Teleports` | Chung | 10 | 563 |
| `01` | `01 - Mondstadt` | `01 - Mondstadt` | `1.0 - 1.2` | 20 | 1.344 |
| `02` | `02 - Liyue` | `02 - Liyue` | `1.0 - 4.4` | 34 | 2.125 |
| `03` | `03 - Inazuma` | `03 - Inazuma` | `2.0 - 2.4` | 76 | 1.836 |
| `04` | `04 - Sumeru` | `04 - Sumeru` | `3.0 - 3.6` | 61 | 3.039 |
| `05` | `05 - Fontaine` | `05 - Fontaine` | `4.0 - 4.6` | 45 | 1.697 |
| `06` | `06 - Natlan` | `06 - Natlan` | `5.0 - 5.8` | 68 | 1.461 |
| `07` | `07 - Nod-Krai` | `07 - Nod-Krai` | `6.0 - 6.7` | 117 | 1.852 |
| `08` | `08 - Snezhnaya` | `08 - Snezhnaya` | `7.0` | 53 | 930 |
| `09` | `09 - Quái Vật` | `09 - Monsters` | Chung | 133 | 10.193 |
| `10` | `10 - Nguyên Liệu` | `10 - Resources` | Chung | 214 | 14.963 |
| `11` | `11 - Động Vật` | `11 - Wildlife` | Chung | 42 | 5.029 |

### Chi tiết các khu vực con
- **01 - Mondstadt:** `01 - Mondstadt (1.0)`, `02 - Long Tích Tuyết Sơn / Dragonspine (1.2)`
- **02 - Liyue:** `01 - Liyue (1.0)`, `02 - Vực Đá Sâu - Bề Mặt / The Chasm - Surface (2.6)`, `03 - Vực Đá Sâu - Khu Mỏ Ngầm / The Chasm - Underground Mines (2.6)`, `04 - Trầm Ngọc Cốc / Chenyu Vale (4.4)`
- **03 - Inazuma:** `01` → `06` (6 đảo), `07 - Tổng Hợp / All In One`, `08 - Enkanomiya (2.4)`
- **04 - Sumeru:** `01 - Rừng Mưa / Rainforest (3.0)`, `02 - Sa Mạc / Desert (3.1 - 3.4)`, `03 - Sumeru (3.6)`
- **05 - Fontaine:** `01` → `04` (`4.0`, `4.1`, `4.2`, `4.6`), `05 - Biển Kỷ Nguyên Cũ / Sea of Bygone Eras (4.6)`
- **06 - Natlan:** `01` → `04` (`5.0`, `5.2`, `5.5`, `5.8`)
- **07 - Nod-Krai:** `01 - Nod-Krai (6.0)`, `02 - Nod-Krai (6.3)`, `03 - Thánh Địa Tinh Tú / Astral Sanctuary (6.5)`, `04 - Nod-Krai (6.7)`, `05 - Sương Nguyệt / Frostmoon (6.7)`
- **08 - Snezhnaya:** `01 - Snezhnaya (7.0)`
- **10 - Nguyên Liệu / Resources:** `01 - Thực Vật / Plants` (110 tệp), `02 - Quặng / Ores` (29 tệp), `03 - Gỗ Cây / Woods` (20 tệp), `04 - Câu Cá / Fishing` (52 tệp), `05 - Điểm Kiểm Tra TDV / Artifact Routes` (3 tệp)

## Định dạng JSON / JSON Format

Mỗi tệp là một mảng các điểm tọa độ có cấu trúc thống nhất:

```json
[
  {
    "name": "TP Teyvat 1",
    "x": 1993.03,
    "y": 212.17,
    "z": -874.92,
    "delay_ms": 0
  }
]
```

## Lưu ý sử dụng
- Toàn bộ tên tệp `.json` và trường `name` dùng ký tự ASCII không dấu để tương thích tốt với các công cụ đọc tệp TP.
- Với các bản đồ tách biệt (*Khu Mỏ Ngầm*, *Enkanomiya*, *Biển Kỷ Nguyên Cũ*, *Thánh Địa Tinh Tú*, *Sương Nguyệt*), cần dịch chuyển vào đúng bản đồ đó trước khi chạy tệp tọa độ.
