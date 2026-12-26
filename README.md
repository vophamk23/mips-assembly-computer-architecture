# 📘 MIPS Assembly: IEEE 754 Floating-Point Adder

**Học phần: Kiến trúc Máy tính (HCMUT) · Ngôn ngữ: MIPS Assembly · Trình mô phỏng: MARS 4.5**

Kho lưu trữ được tổ chức thành **2 nhánh độc lập**:
- **Nhánh [`assignment-ieee754-float-adder`](https://github.com/vophamk23/mips-assembly-computer-architecture/tree/assignment-ieee754-float-adder):** **Bài tập lớn (Assignment)** cộng hai số thực chuẩn IEEE 754 độ chính xác đơn (`32-bit`) bằng thao tác bit trên thanh ghi nguyên MIPS.
- **Nhánh [`individual-monte-carlo`](https://github.com/vophamk23/mips-assembly-computer-architecture/tree/individual-monte-carlo):** **Bài tập cá nhân (BTCN)** ước lượng số $\pi$ bằng phương pháp Monte Carlo (`50.000` điểm, MIPS Assembly & C++) kèm báo cáo PDF.

## 📁 Cấu trúc thư mục (`assignment-ieee754-float-adder`)

```
mips-assembly-computer-architecture/
├── ieee754-float-adder.asm        # Chương trình chính cộng 2 số thực IEEE 754
├── generate-float-input.asm       # Mã ASM tạo file nhị phân đầu vào FLOAT25.BIN
├── Mars45.jar                     # Trình mô phỏng MARS 4.5
├── test-inputs/                   # Bộ testcase nhị phân FLOAT2*.BIN
├── images/                        # Ảnh kết quả chạy 25 testcase & Instruction Counter
├── alternative-version/           # Phiên bản thử nghiệm & script Python sinh/kiểm tra BIN
│   ├── ieee754-float-adder-v2.asm
│   ├── test-inputs/
│   └── input-tools/
│       ├── generate-input.asm
│       ├── generate-float2-bin.py
│       └── ieee754-float-inspector.py
├── report-latex/                  # Mã nguồn LaTeX báo cáo kỹ thuật BTL
├── assignment-prompt.pdf          # Đề bài Bài tập lớn (PDF)
├── technical-report.pdf           # Báo cáo hoàn chỉnh (PDF)
└── README.md
```

## 🧠 Mô tả kỹ thuật

Chương trình thực hiện phép cộng 2 số thực định dạng **IEEE 754 single precision (`32-bit`)** mà **không sử dụng lệnh số thực FPU của MIPS** (`add.s`, `mul.s`, `cvt.s.w`...). Toàn bộ tính toán thực hiện bằng thao tác bit trên thanh ghi nguyên:

1. **Đọc file nhị phân** (`8 byte` chứa 2 số `float` `32-bit`) bằng `syscall` `13` (open), `14` (read), `16` (close).
2. **Tách trường bit IEEE 754** (`1` bit dấu `S`, `8` bit số mũ `E` bias `127`, `23` bit phần trị `M` kèm bit ẩn `1`).
3. **Căn chỉnh số mũ** để đưa hai toán hạng về cùng bậc.
4. **Cộng/trừ phần trị (`mantissa`)** theo dấu của từng số hạng.
5. **Chuẩn hóa kết quả**, cập nhật số mũ và ghép lại thành từ `32-bit` hoàn chỉnh.

$$
\text{Giá trị} = (-1)^S \times 1.M \times 2^{(E - 127)}
$$

## 🚀 Cách chạy trên MARS 4.5

1. Mở `Mars45.jar` từ thư mục gốc.
2. Mở tệp `ieee754-float-adder.asm`, biên dịch (`Assemble` / `F3`) và chạy (`Run` / `F5`) (đặt file `.BIN` trong cùng thư mục chạy, mặc định chương trình đọc `FLOAT25.BIN`).
3. Để tạo hoặc kiểm tra file `FLOAT2.BIN`:
   - Chạy `alternative-version/input-tools/ieee754-float-inspector.py` hoặc `generate-float2-bin.py`, hoặc
   - Chạy `generate-float-input.asm` trực tiếp trong MARS.

## 🔍 Tạo và kiểm tra file `FLOAT2.BIN` bằng Python

```python
import struct

a = float(input("Nhap so thuc thu 1: "))
b = float(input("Nhap so thuc thu 2: "))

with open("FLOAT2.BIN", "wb") as f:
    f.write(struct.pack("ff", a, b))

with open("FLOAT2.BIN", "rb") as f:
    x, y = struct.unpack("ff", f.read(8))
print("A =", x, "B =", y, "Tong =", x + y)
```
