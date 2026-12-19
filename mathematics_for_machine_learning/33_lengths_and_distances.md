# 3.3 Lengths and Distances

📊 **Progress:** `4` Notes | `4` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Inner product sinh ra norm: ∥x∥ = √⟨x, x⟩](#node-3s2t1d2) |
| 2 | [Ví dụ 3.5: cùng vector x = 1 1, hai inner product, hai độ dài](#node-e76cpiu) |
| 3 | [Distance d(x, y) và hình tam giác x, y, x − y](#node-ckjfsqz) |

---

<a id="node-6aockrw"></a>

> [!NOTE]
> Hôm nay học inner product sinh ra norm, bất đẳng thức Cauchy-Schwarz, rồi định nghĩa distance. Cảm giác là phần nối trực tiếp với 3.1 và 3.2 nên khá dễ theo.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> Ghi chú tóm tắt đúng mạch logic cốt lõi của hình học giải tích: tích vô hướng cảm sinh chuẩn (thông qua bất đẳng thức Cauchy-Schwarz) và chuẩn cảm sinh khoảng cách.
>
> **✓ Strengths**
> - Nắm bắt chính xác chuỗi cấu trúc toán học từ tích vô hướng sinh ra chuẩn rồi đến khoảng cách cùng vai trò của bất đẳng thức Cauchy-Schwarz.
>
> **💡 Deeper notes**
> - Cần lưu ý thêm rằng chiều ngược lại không luôn đúng: một chuẩn chỉ sinh ra từ tích vô hướng nếu thỏa mãn đẳng thức hình bình hành (parallelogram law), và không phải metric nào cũng sinh ra từ chuẩn (cần tính bất biến tịnh tiến và thuần nhất tuyệt đối).

<br>

<a id="node-3s2t1d2"></a>

## Inner product sinh ra norm: ∥x∥ = √⟨x, x⟩

<p align="center"><kbd><img src="assets/ojxxcdxuq1r.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: có inner product thì tự có norm bằng ∥x∥ = √⟨x, x⟩, và đó là cách tính độ dài. Dùng dot product thì ra norm Euclid quen thuộc. Nhưng chiều ngược lại thì không đúng: không phải norm nào cũng đến từ một inner product. Ví dụ Manhattan norm (L1) không có inner product tương ứng, vì nó không thỏa đẳng thức hình bình hành. Sửa lại: chỉ những norm thỏa đẳng thức hình bình hành mới là norm sinh ra từ inner product.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và đầy đủ, không chỉ nắm đúng khái niệm chuẩn cảm sinh mà còn hiểu sâu sắc điều kiện tương đương qua đẳng thức hình bình hành.
>
> **✓ Strengths**
> - Nắm vững công thức và ý nghĩa của chuẩn cảm sinh từ tích vô hướng cùng ví dụ chuẩn Euclid.
> - Hiểu chính xác rằng chiều ngược lại không luôn đúng và giải thích đúng nguyên nhân thông qua đẳng thức hình bình hành (định lý Jordan–von Neumann).
>
> **💡 Deeper notes**
> - Trong trường hợp chuẩn thỏa mãn đẳng thức hình bình hành, tích vô hướng tương ứng có thể được xác định lại thông qua công thức phân cực (polarization identity).

<br>

<a id="node-e76cpiu"></a>

## Ví dụ 3.5: cùng vector x = [1 1], hai inner product, hai độ dài

<p align="center"><kbd><img src="assets/7qltzx628s9.png" width="80%"></kbd></p>

> [!NOTE]
> Với dot product: ∥x∥ = √(1 + 1) = √2. Với inner product có ma trận \[1 -1/2; -1/2 1\]: ⟨x, x⟩ = x1² − x1x2 + x2² = 1 − 1 + 1 = 1 nên ∥x∥ = 1. Chỗ này mình chưa chắc: cùng một vector mà độ dài đổi theo inner product, vì x1x2 &gt; 0 nên số hạng giữa trừ bớt đi. Nhớ lại ma trận A của inner product thì ⟨x, x⟩ = xᵀAx, cũng giống ví dụ A1 ở 3.2.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài sâu sắc khi nhận ra rằng độ dài (chuẩn) của vector phụ thuộc trực tiếp vào tích vô hướng (inner product) được định nghĩa trên không gian đó.
>
> **✓ Strengths**
> - Tính toán chuẩn xác độ dài vector trong cả hai trường hợp tích vô hướng tiêu chuẩn (dot product) và tích vô hướng tổng quát qua ma trận.
> - Hình thành được trực giác hình học quan trọng: độ dài của một vector không phải là thuộc tính bất biến mà phụ thuộc vào việc lựa chọn metric/inner product cụ thể.
>
> **💡 Deeper notes**
> - Ghi chú chưa khai báo tường minh vector đang xét là x = [1, 1]ᵀ, dù các phép tính bên dưới đều ngầm hiểu chính xác vector này.
> - Ma trận A ở đây là ma trận đối xứng xác định dương (positive definite), điều kiện tiên quyết để hàm xᵀAx xác định một tích vô hướng hợp lệ và sinh ra chuẩn ∥x∥ = √(xᵀAx).

<br>

<a id="node-ckjfsqz"></a>

## Distance d(x, y) và hình tam giác x, y, x − y

<p align="center"><kbd><img src="assets/3gugxnkjhf.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/rmq5ezqailc.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: d(x, y) = ∥x − y∥ = √⟨x − x, y − y⟩... à, đúng ra là √⟨x − y, x − y⟩. Dùng dot product thì gọi là Euclidean distance. Ví dụ số: x = \[1 1\], y = \[4 5\] thì x − y = \[-3 -4\], d = √(9 + 16) = 5. Hình: x và y là hai mũi tên từ gốc, đoạn nối hai đầu mút chính là x − y, độ dài của nó là distance. Có Cauchy-Schwarz |⟨x, y⟩| ≤ ∥x∥∥y∥ thì d cũng giữ được triangle inequality như norm ở 3.1.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu đúng định nghĩa khoảng cách suy ra từ tích vô hướng, tự đính chính chuẩn xác, kèm ví dụ số học và trực giác hình học trực quan.
>
> **✓ Strengths**
> - Nắm vững định nghĩa khoảng cách và Euclidean distance khi dùng tích vô hướng thông thường (dot product).
> - Ví dụ tính toán số học cụ thể và hoàn toàn chính xác.
> - Hình dung hình học và liên hệ tốt tính chất bất đẳng thức tam giác thông qua bất đẳng thức Cauchy-Schwarz.
>
> **💡 Deeper notes**
> - Vector nối hai đầu mút có chiều từ y đến x là x - y (hoặc ngược lại là y - x), cả hai đều có độ dài bằng nhau do tính chất đối xứng của chuẩn/khoảng cách.

<br>

