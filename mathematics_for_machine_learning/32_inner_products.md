# 3.2 Inner Products

📊 **Progress:** `6` Notes | `5` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Dot product và bilinear mapping](#node-u33h6qn) |
| 2 | [Inner product = bilinear + symmetric + positive definite](#node-txlawim) |
| 3 | [Ví dụ 3.3: inner product không phải dot product](#node-z7u4zh7) |
| 4 | [Ma trận A của inner product và Định nghĩa 3.4](#node-r0ba5n6) |
| 5 | [Ví dụ 3.4: A1 positive definite, A2 thì không](#node-a3urit3) |

---

<a id="node-dogrupa"></a>

> [!NOTE]
> Hôm nay học dot product, bilinear mapping, định nghĩa inner product và symmetric positive definite matrix. Cảm giác hơi trừu tượng nhưng ví dụ 3.4 giúp thấy rõ chuyện A1 và A2 khác nhau ở đâu.

<br>

<a id="node-u33h6qn"></a>

## Dot product và bilinear mapping

<p align="center"><kbd><img src="assets/81d8wvkc37a.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: dot product xᵀy = x1y1 + ... + xnyn chỉ là một loại inner product cụ thể. Bilinear mapping Ω nhận hai vector, ra một số thực, và tuyến tính theo từng đối số một (3.6), (3.7). Ví dụ số nhỏ: x = \[1 2\], y = \[3 4\] thì xᵀy = 1×3 + 2×4 = 11. Giống linear mapping ở 2.7 nhưng có hai chỗ để nhét vector vào.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất tốt, nắm vững bản chất dot product là một trường hợp riêng của inner product cùng trực giác chính xác về ánh xạ song tuyến tính (bilinear mapping).
>
> **✓ Strengths**
> - Nắm rõ dot product tiêu chuẩn trong R^n chỉ là một dạng cụ thể của tích vô hướng tổng quát.
> - Hình dung trực quan và chính xác về tính song tuyến tính (bilinear): tuyến tính theo từng biến khi cố định biến còn lại.
> - Ví dụ tính toán cụ thể, chính xác giúp củng cố định nghĩa.
>
> **💡 Deeper notes**
> - Một bilinear mapping tổng quát có thể ánh xạ sang một không gian vector khác (V × W → U), còn trường hợp ra số thực thường được gọi chặt chẽ là song tuyến tính dạng vô hướng (bilinear form).
> - Để một bilinear form trở thành inner product, nó cần thỏa mãn thêm hai tính chất quan trọng: tính đối xứng (symmetric) và xác định dương (positive definite).

<br>

<a id="node-txlawim"></a>

## Inner product = bilinear + symmetric + positive definite

<p align="center"><kbd><img src="assets/brjn87zejw.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: inner product là bilinear mapping thoả hai điều kiện, symmetric là Ω(x, y) = Ω(y, x), positive definite là Ω(x, x) ≥ 0 với mọi x, và bằng 0 thì x phải là vector 0. Vậy ⟨x, x⟩ giống như bình phương độ dài, nên mình thấy nó nối với norm ở 3.1: ∥x∥ = √⟨x, x⟩ cho ra một norm. Chỗ này mình chưa chắc phần positive definite lắm nhưng cứ nhớ là x khác 0 thì ⟨x, x⟩ dương.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác và thể hiện sự hiểu bài sâu sắc khi liên hệ được tích vô hướng với chuẩn độ dài vector. Các định nghĩa về tính đối xứng và xác định dương đều được diễn giải hoàn toàn chính xác.
>
> **✓ Strengths**
> - Nắm chuẩn xác hai tính chất cốt lõi của tích vô hướng trên không gian vector thực: tính đối xứng và tính xác định dương của ánh xạ song tuyến tính.
> - Liên hệ trực giác rất tốt giữa tích vô hướng của một vector với chính nó và bình phương độ dài (chuẩn) của vector đó.
>
> **💡 Deeper notes**
> - Điều kiện Ω(0, 0) = 0 thực tế được suy ra trực tiếp từ tính chất song tuyến tính (bilinearity), nhưng tài liệu vẫn ghi tường minh để định nghĩa tính xác định dương trọn vẹn hơn.

<br>

<a id="node-z7u4zh7"></a>

## Ví dụ 3.3: inner product không phải dot product

<p align="center"><kbd><img src="assets/ri5mumih3bb.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 3.3 trên R2: ⟨x, y⟩ = x1y1 − (x1y2 + x2y1) + 2x2y2. Thử x = \[1 1\], y = \[1 1\]: 1 − (1 + 1) + 2 = 1 &gt; 0, nhưng mới thử một vector thì chưa đủ để kết luận. Sửa lại: bilinear và symmetric thì chưa đủ để là inner product, vẫn phải kiểm tra thêm positive definite, tức ⟨x, x⟩ &gt; 0 với mọi x ≠ 0. Ở ví dụ này ⟨x, x⟩ = x1² − 2x1x2 + 2x2² = (x1 − x2)² + x2², nên bằng 0 chỉ khi x1 = x2 = 0, vậy nó đúng là inner product.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và chặt chẽ khi nhận diện việc thử một vector là chưa đủ, đồng thời biến đổi hoàn tất bình phương để chứng minh tính xác định dương rất chuẩn xác.
>
> **✓ Strengths**
> - Nhận thức đúng đắn rằng kiểm tra một vector cụ thể không đủ để kết luận tính xác định dương (positive definite).
> - Sử dụng phương pháp hoàn tất bình phương chính xác để chứng minh ⟨x, x⟩ > 0 với mọi x ≠ 0.
>
> **💡 Deeper notes**
> - Để bài toán trọn vẹn về mặt hình thức, ngoài tính xác định dương thì vẫn cần kiểm tra thêm tính đối xứng (symmetry) và tuyến tính song phương (bilinearity), dù hai tính chất này có thể thấy ngay từ dạng thức đa thức.

<br>

<a id="node-r0ba5n6"></a>

## Ma trận A của inner product và Định nghĩa 3.4

<p align="center"><kbd><img src="assets/293aajddei.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: chọn basis B thì ⟨x, y⟩ = x̂ᵀAŷ với A_ij = ⟨bi, bj⟩, nên inner product được xác định hoàn toàn bởi A. Vì inner product symmetric nên A symmetric, và vì positive definite nên xᵀAx &gt; 0 với mọi x ≠ 0. Ma trận như vậy gọi là symmetric positive definite. Cái dạng xᵀAx này làm mình nhớ tới hồi quy, nơi có XᵀX.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác bản chất biểu diễn tích vô hướng qua ma trận đối xứng xác định dương (SPD) theo một hệ cơ sở, kèm liên hệ trực quan tốt.
>
> **🟡 Minor issues**
>
> **1.** *"vì positive definite nên xᵀAx > 0 với mọi x ≠ 0"*
>
> Có sự lẫn lộn nhẹ về ký hiệu: ở vế trước bạn dùng x̂ để chỉ vector tọa độ trong ℝⁿ của x ∈ V, nhưng ở đây lại viết xᵀAx thay vì x̂ᵀAx̂ (ma trận A tác hoán trên vector tọa độ chứ không nhân trực tiếp với vector trừu tượng x).
>
>
> **✓ Strengths**
> - Hiểu chính xác rằng việc cố định một hệ cơ sở biến tích vô hướng trừu tượng thành dạng toàn phương ma trận x̂ᵀAŷ.
> - Nắm chuẩn tính chất đối xứng và xác định dương của ma trận A bắt nguồn trực tiếp từ các tiên đề của tích vô hướng.
>
> **💡 Deeper notes**
> - Ma trận Gram dạng XᵀX trong hồi quy luôn nửa xác định dương (positive semi-definite); nó chỉ thực sự xác định dương (strictly positive definite) khi ma trận thiết kế X có các cột độc lập tuyến tính (full column rank).

<br>

<a id="node-a3urit3"></a>

## Ví dụ 3.4: A1 positive definite, A2 thì không

<p align="center"><kbd><img src="assets/xhy799s15v.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: A1 = \[9 6; 6 5\] có xᵀA1x = 9x1² + 12x1x2 + 5x2² = (3x1 + 2x2)² + x2² &gt; 0 nên là positive definite. A2 = \[9 6; 6 3\] cũng symmetric nhưng thành (3x1 + 2x2)² − x2², thử x = \[2 -3\] ra 0 − 9 &lt; 0. Còn tính chất sách nêu: kernel của A chỉ có 0, và các phần tử đường chéo aii &gt; 0.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, hiểu đúng bản chất việc dùng hằng đẳng thức/hoàn thành bình phương để xét dạng toàn phương và chỉ ra phản ví dụ cụ thể cho ma trận không xác định dương.
>
> **🟡 Minor issues**
>
> **1.** *"(3x1 + 2x2)² + x2² > 0 nên là positive definite"*
>
> Cần nêu rõ điều kiện là với mọi x ≠ 0, vì khi x = 0 thì biểu thức bằng 0. Tổng hai bình phương bằng 0 khi và chỉ khi 3x1 + 2x2 = 0 và x2 = 0 (tức x1 = x2 = 0), do đó luôn dương với mọi x khác vector không.
>
>
> **✓ Strengths**
> - Hoàn thành bình phương dạng toàn phương của A1 và A2 rất chính xác.
> - Chọn đúng vector phản ví dụ x = [2, -3]ᵀ để chứng minh trực tiếp xᵀA2x < 0.
> - Ghi nhớ chính xác các hệ quả quan trọng của ma trận đối xứng xác định dương: các phần tử trên đường chéo chính a_ii > 0 và hạch kernel(A) = {0} (khả nghịch).
>
> **💡 Deeper notes**
> - Các điều kiện a_ii > 0 và kernel(A) = {0} chỉ là điều kiện cần đối với ma trận xác định dương, không phải điều kiện đủ (ví dụ A2 cũng có a11 = 9 > 0, a22 = 3 > 0 nhưng không xác định dương vì định thức âm dẫn đến có giá trị riêng âm).

<br>

