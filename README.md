# 📐 Bài Tập Cá Nhân: Ước Lượng Số Pi (Monte Carlo · MIPS & C++)

**Học phần: Kiến trúc Máy tính (CO2008 · HCMUT) · Ngôn ngữ: MIPS Assembly & C++ · MARS 4.5**

> Đây là nhánh **Bài tập cá nhân (`individual-monte-carlo`)**. Mã nguồn và báo cáo **Bài tập lớn (IEEE 754 Floating-Point Adder)** nằm ở nhánh [`assignment-ieee754-float-adder`](https://github.com/vophamk23/mips-assembly-computer-architecture/tree/assignment-ieee754-float-adder).

## 📁 Cấu trúc thư mục (`individual-monte-carlo`)

```
individual-monte-carlo/
├── Estimate_Pi_MonteCarlo.asm   # Chương trình MIPS Assembly ước lượng số Pi (50.000 điểm)
├── Mn_2313946.asm               # Bài nộp câu 1 MIPS Assembly xuất kết quả ra PI.txt
├── Estimate_Pi_MonteCarlo.cpp   # Bản cài đặt đối chiếu bằng C++
├── PI.txt                       # Kết quả chạy 50.000 điểm
├── individual-prompt.pdf        # Đề bài Bài tập cá nhân (Câu 1 MIPS & Câu 2 Direct-mapped Cache)
├── individual-report.pdf        # Báo cáo Câu 2 phân tích bộ nhớ Cache Direct-mapped (PDF)
└── README.md
```

## 🎯 Nguyên lý ước lượng số Pi (Monte Carlo)

Chương trình sinh ngẫu nhiên **`50.000` điểm** $(x, y) \in [0, 1] \times [0, 1]$ và đếm số điểm nằm trong phần tư hình tròn đơn vị tâm $(0, 0)$ bán kính $1$ thỏa mãn $x^2 + y^2 < 1$:

$$
\pi \approx 4 \times \frac{\text{Số điểm trong hình tròn}}{50000}
$$

- **Trên MIPS Assembly (MARS):** Dùng `syscall 30` lấy thời gian hệ thống làm seed, `syscall 40` khởi tạo bộ phát số ngẫu nhiên và `syscall 13/15/16` để ghi kết quả ra `PI.txt`.
- **Kết quả xuất ra `PI.txt`:**

```text
So diem nam trong hinh tron: 39212/50000
So PI tinh duoc: 3.136960
```

## 🚀 Cách chạy nhanh

- **Bản MIPS:** Mở `Estimate_Pi_MonteCarlo.asm` hoặc `Mn_2313946.asm` bằng MARS 4.5, nhấn `Assemble` (`F3`) rồi `Run` (`F5`).
- **Bản C++:**
  ```bash
  g++ -O2 Estimate_Pi_MonteCarlo.cpp -o estimate_pi
  ./estimate_pi
  ```
