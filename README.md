# H(s) Studio — Đồ thị 3D Hàm truyền |H(s)| & Đáp ứng Tần số |H(jω)|

Ứng dụng web tương tác (single-file HTML + [Plotly.js](https://plotly.com/javascript/)) trực quan hóa bề mặt 3D của độ lớn hàm truyền $|H(s)|$ trên mặt phẳng phức $s = \sigma + j\omega$, nổi bật mặt phẳng cắt đỏ tại trục ảo $\sigma = 0$ để quan sát trực tiếp đường cong đáp ứng tần số $|H(j\omega)|$, đồng bộ thời gian thực với đồ thị Bode 2D và giản đồ Cực – Không (Pole–Zero Map).

## Tính năng chính

### 1. Hỗ trợ cả Mạch bậc 2 chuẩn & Dạng chuẩn Bode phân tích cực – không
- **Mạch bậc 2 chuẩn (`LPF`, `BPF`, `HPF`)**:
  - Thanh trượt và ô nhập trực tiếp hệ số tắt dần $\zeta$, tần số riêng $\omega_n$, và độ lợi DC $K$ (hỗ trợ giá trị lớn và hiển thị kèm $20\log_{10}|K|$ theo dB).
  - Chế độ **Quét $\zeta$** tự động và bộ preset kinh điển (Cộng hưởng mạnh, Butterworth $\zeta = 1/\sqrt{2}$, Tới hạn, Quá tắt dần).
- **Tab `Bode (ωp,ωz)` — Dạng chuẩn phân tích cực – không**:
  $$H(s) = K \cdot \frac{\prod \left(1 + \frac{s}{\omega_{z_i}}\right)}{\prod \left(1 + \frac{s}{\omega_{p_j}}\right)}$$
  - Mặc định khởi tạo 1 cực thực duy nhất $H(s) = K \cdot \frac{1}{1 + s/\omega_p}$.
  - Nhập tự do tần số góc lớn và ký hiệu khoa học (`60000`, `1e5`, `1e6`, `-1e7`), thêm/xóa động số lượng cực và điểm không.
  - Tính trực tiếp $|H(s)|$ theo tổng log của các nhân tử (không khai triển đa thức bậc cao), tránh tràn số khi $\omega_p, \omega_z$ lớn.
  - Sẵn các mạch mẫu: RC 1 cực, Op-Amp 2 cực, Bù Miller (có RHP Zero), Lead-Lag.

### 2. Bề mặt 3D $|H(\sigma + j\omega)|$ trực quan và chính xác
- **Mặt phẳng cắt đỏ tại $\sigma = 0$**: Tách thành 2 lớp không chồng lấn (tránh WebGL z-fighting), nổi bật đường cong đỏ $|H(j\omega)|$ và điểm đỉnh cộng hưởng.
- **Tự động co giãn trục $\sigma$ (Auto-scale) + Thang `Symlog`**: Tự tính dải trục thực theo cực xa nhất ($[-1.5\max|\sigma_{\text{pole}}|,\, +0.3\max|\sigma_{\text{pole}}|]$), bật `Symlog` để xem đồng thời các cực cách nhau nhiều thập phân.
- **Lưới lấy mẫu thích nghi (Adaptive Mesh)**: Chèn dày các vòng điểm quanh tọa độ cực theo bán kính đỉnh $r_{\text{cap}}$ giúp cột đỉnh cực sắc nét, chạm đúng ngưỡng $z_{\max}$.
- **Hiển thị rõ cực thực ở chế độ Bode Log**: Khi trục $\omega$ ở thang Log (không chứa $\omega = 0$), cực thực ($\omega_p = 0$) được dựng cột trụ áp sát mép $\omega_{\min}$ kèm trục đứng nét đứt nối từ dấu `×` ở đáy lên đỉnh cực.
- **Tùy chỉnh đơn vị đầy đủ cho cả 3D và 2D**:
  - Trục $\sigma$: Tuyến tính / Symlog.
  - Trục $\omega$: Tuyến tính ($\pm\omega$ hoặc $\omega \ge 0$) / Log.
  - Trục $|H(s)|$: Tuyến tính / Log / dB.
  - Chuyển nhanh `Bode 3D`, nút `Đồng bộ 2D`, các nút góc nhìn (`Góc 3D`, `Mặt cắt σ = 0`, `Mặt phẳng s`) và thu phóng dải tần `+ / − / ↺`.

### 3. Đồ thị 2D đồng bộ, Trợ năng & Xuất dữ liệu
- **Đáp ứng tần số 2D $|H(j\omega)|$**: Hỗ trợ zoom bằng lăn chuột hoặc kéo khung, tự động lấy mẫu lại 420 điểm theo khung nhìn hiện tại, đánh dấu các tần số góc $\omega_n, \omega_p, \omega_z$ và đỉnh cộng hưởng.
- **Giản đồ Cực – Không 2D**: Tự động co giãn theo toàn bộ cực và điểm không, làm nổi bật miền ổn định $\sigma < 0$ và trục ảo $\sigma = 0$.
- **UI/UX Pro Max & WCAG 2.2 AA**:
  - Bố cục App Shell + dải KPI thời gian thực, giao diện Sáng / Tối độ tương phản cao, kiểu chữ `Fira Sans` + `Fira Code` (`tabular-nums`).
  - Hỗ trợ điều hướng bàn phím (`:focus-visible`, skip link), `aria-pressed`, `aria-live`, báo lỗi nhập liệu inline, tôn trọng `prefers-reduced-motion`.
  - **Bảng giá trị đặc trưng** ngay dưới đồ thị 2D và nút **Xuất CSV** (`omega_rad_s,mag_linear,mag_db`).

## Cách sử dụng

Ứng dụng là một tệp HTML độc lập, không cần bước build hay cài đặt phụ thuộc:

1. Tải kho mã nguồn hoặc mở trực tiếp tệp `index.html` bằng trình duyệt hiện đại (Chrome, Edge, Firefox, Safari).
2. Cần kết nối Internet lần đầu để tải thư viện Plotly.js (`plotly-2.35.2.min.js`) từ CDN (có sẵn fallback sang jsDelivr) và phông chữ Google Fonts.

```bash
git clone https://github.com/Yum256/transfer-function-3d.git
cd transfer-function-3d
# Mở index.html trực tiếp trên trình duyệt
```

## Cấu trúc dự án

```text
transfer-function-3d/
├── index.html   # Toàn bộ giao diện, mô phỏng toán học & đồ thị 3D/2D Plotly.js
├── README.md    # Tài liệu giới thiệu & hướng dẫn sử dụng
└── .gitignore
```
