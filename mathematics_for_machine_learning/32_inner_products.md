# 3.2 Inner Products

📊 **Progress:** `5` Notes | `5` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Dot product và bilinear mapping](#node-3ch7ebr) |
| 2 | [Inner product = bilinear + symmetric + positive definite](#node-m4ty62s) |
| 3 | [Definition 3.2 Inner Products and Bilinear Mappings](#node-uzpt76x) |
| 4 | [Definition 3.2 Bilinear Mappings](#node-1rkpbp2) |
| 5 | [Ví dụ 3.4: A1 positive definite, A2 thì không](#node-7q22qta) |

---

<a id="node-f5rffmv"></a>

> [!NOTE]
> Hôm nay học dot product, bilinear mapping, định nghĩa inner product và symmetric positive definite matrix. Cảm giác hơi trừu tượng nhưng ví dụ 3.4 giúp thấy rõ chuyện A1 và A2 khác nhau ở đâu.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú mang tính nhật ký học tập tổng kết các chủ đề đã tiếp cận, không có sai sót về mặt kiến thức.
>
> **✓ Strengths**
> - Nhận diện chính xác các khái niệm trọng tâm cần kết nối (ánh xạ song tuyến tính, tích trong và ma trận đối xứng xác định dương).
>
> **💡 Deeper notes**
> - Để nhớ lâu hơn, bạn có thể bổ sung chi tiết tóm tắt vì sao A1 và A2 khác nhau (chẳng hạn kiểm tra điều kiện xác định dương x^T A x > 0 hoặc tính đối xứng).

<br>

<a id="node-3ch7ebr"></a>

## Dot product và bilinear mapping

<p align="center"><kbd><img src="assets/yvry893j7hr.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: dot product xᵀy = x1y1 + ... + xnyn chỉ là một loại inner product cụ thể. Bilinear mapping Ω nhận hai vector, ra một số thực, và tuyến tính theo từng đối số một (3.6), (3.7). Ví dụ số nhỏ: x = \[1 2\], y = \[3 4\] thì xᵀy = 1×3 + 2×4 = 11. Giống linear mapping ở 2.7 nhưng có hai chỗ để nhét vector vào.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài rõ ràng về mối quan hệ giữa dot product và inner product tổng quát, kèm ví dụ số chính xác và trực giác đúng về ánh xạ song tuyến tính.
>
> **✓ Strengths**
> - Hiểu chính xác dot product/scalar product trong R^n chỉ là một trường hợp riêng của tích vô hướng tổng quát (inner product).
> - Trực giác trực quan và chính xác khi so sánh bilinear mapping với linear mapping (tuyến tính theo từng vị trí đối số).
> - Minh họa bằng ví dụ số cụ thể và tính toán chính xác.
>
> **💡 Deeper notes**
> - Một bilinear mapping muốn trở thành một inner product hợp lệ thì ngoài tính song tuyến tính (bilinearity) còn cần thỏa mãn thêm hai tính chất: tính đối xứng (symmetry) và tính xác định dương (positive definiteness).

<br>

<a id="node-m4ty62s"></a>

## Inner product = bilinear + symmetric + positive definite

<p align="center"><kbd><img src="assets/k8h3jt42m1s.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: inner product là bilinear mapping thoả hai điều kiện, symmetric là Ω(x, y) = Ω(y, x), positive definite là Ω(x, x) ≥ 0 với mọi x, và bằng 0 thì x phải là vector 0. Vậy ⟨x, x⟩ giống như bình phương độ dài, nên mình thấy nó nối với norm ở 3.1: ∥x∥ = √⟨x, x⟩ cho ra một norm. Chỗ này mình chưa chắc phần positive definite lắm nhưng cứ nhớ là x khác 0 thì ⟨x, x⟩ dương.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chính xác, hiểu đúng bản chất của tích vô hướng trên không gian vector thực và liên hệ tốt với khái niệm chuẩn.
>
> **✓ Strengths**
> - Hiểu đúng định nghĩa tích vô hướng gồm ánh xạ song tuyến tính kết hợp hai tính chất đối xứng và xác định dương.
> - Nhận diện chính xác mối liên hệ giữa tích vô hướng và chuẩn qua công thức độ dài ∥x∥ = √⟨x, x⟩.
>
> **💡 Deeper notes**
> - Định nghĩa này áp dụng cho không gian vector thực; trên không gian phức, tính đối xứng được thay bằng tính đối xứng liên hợp (conjugate symmetry).

<br>

<a id="node-uzpt76x"></a>

## Definition 3.2 Inner Products and Bilinear Mappings

<p align="center"><kbd><img src="assets/ilxsnrs8kp.png" width="80%"></kbd></p>

<br>

<a id="node-1rkpbp2"></a>

## Definition 3.2 Bilinear Mappings

<p align="center"><kbd><img src="assets/cffluqipnb4.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: chọn basis B thì ⟨x, y⟩ = x̂ᵀAŷ với A_ij = ⟨bi, bj⟩, nên inner product được xác định hoàn toàn bởi A. Vì inner product symmetric nên A symmetric, và vì positive definite nên xᵀAx &gt; 0 với mọi x ≠ 0. Ma trận như vậy gọi là symmetric positive definite. Cái dạng xᵀAx này làm mình nhớ tới hồi quy, nơi có XᵀX.

<br>

<a id="node-7q22qta"></a>

## Ví dụ 3.4: A1 positive definite, A2 thì không

<p align="center"><kbd><img src="assets/jdij7quxinh.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: A1 = \[9 6; 6 5\] có xᵀA1x = 9x1² + 12x1x2 + 5x2² = (3x1 + 2x2)² + x2² &gt; 0 nên là positive definite. A2 = \[9 6; 6 3\] cũng symmetric nhưng thành (3x1 + 2x2)² − x2², thử x = \[2 -3\] ra 0 − 9 &lt; 0. Còn tính chất sách nêu: kernel của A chỉ có 0, và các phần tử đường chéo aii &gt; 0.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc cách kiểm tra ma trận đối xứng xác định dương thông qua dạng toàn phương và biến đổi bình phương hoàn chỉnh. Cần lưu ý bổ sung điều kiện véc-tơ khác không khi khẳng định biểu thức lớn hơn 0.
>
> **🟡 Minor issues**
>
> **1.** *"(3x1 + 2x2)² + x2² > 0"*
>
> Bất đẳng thức ngặt > 0 chỉ đúng với mọi véc-tơ x ≠ 0; khi x = 0 thì giá trị của dạng toàn phương bằng 0. Cần ghi rõ điều kiện x ≠ 0 (hoặc x ∈ V \ {0}).
>
>
> **✓ Strengths**
> - Hiểu đúng và tính toán chính xác việc phân tích đa thức bậc hai thành tổng/hiệu bình phương để kiểm tra tính xác định dương.
> - Thử lại phản ví dụ x = [2, -3]ᵀ cho A2 một cách chính xác, ra kết quả -9 < 0.
> - Liên hệ tốt với các tính chất cần thiết của ma trận xác định dương như ker(A) = {0} (khả nghịch) và các phần tử đường chéo a_ii > 0.
>
> **💡 Deeper notes**
> - Để chứng minh chặt chẽ (3x1 + 2x2)² + x2² > 0 với mọi x ≠ 0, cần chỉ ra rằng tổng hai số chính phương bằng 0 khi và chỉ khi cả hai số hạng đồng thời bằng 0 (tức x2 = 0 và 3x1 + 2x2 = 0 ⟹ x1 = x2 = 0).
> - Điều kiện các phần tử đường chéo a_ii > 0 là điều kiện cần nhưng không đủ để ma trận xác định dương (ví dụ như ở A2, các phần tử đường chéo 9 và 3 đều > 0 nhưng A2 không xác định dương).

<br>

