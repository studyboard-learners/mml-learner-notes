# 3.2 Inner Products

📊 **Progress:** `6` Notes | `5` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Dot product và bilinear mapping](#node-xi1bfks) |
| 2 | [Inner product = bilinear + symmetric + positive definite](#node-uyb3dmq) |
| 3 | [Ví dụ 3.3: inner product không phải dot product](#node-6ugtvyp) |
| 4 | [Ma trận A của inner product và Định nghĩa 3.4](#node-j3d3fmr) |
| 5 | [Ví dụ 3.4: A1 positive definite, A2 thì không](#node-5kybyk7) |

---

<a id="node-y0f7zxt"></a>

> [!NOTE]
> Hôm nay học dot product, bilinear mapping, định nghĩa inner product và symmetric positive definite matrix. Cảm giác hơi trừu tượng nhưng ví dụ 3.4 giúp thấy rõ chuyện A1 và A2 khác nhau ở đâu.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **80/100** · ✓ Move on
>
> Ghi chú mang tính chất nhật ký học tập, tóm tắt đúng các chủ đề đã học và có liên hệ với ví dụ cụ thể, không chứa sai sót chuyên môn nào.
>
> **✓ Strengths**
> - Xác định đúng các khái niệm trọng tâm bao gồm dot product, ánh xạ song tuyến tính (bilinear mapping), tích vô hướng (inner product) và ma trận đối xứng xác định dương.
> - Biết liên hệ lý thuyết trừu tượng với ví dụ minh họa cụ thể để nhận biết sự khác biệt giữa các ma trận.
>
> **💡 Deeper notes**
> - Ở các ghi chú tiếp theo, nên ghi lại ngắn gọn điều kiện cụ thể khiến ma trận xác định tích vô hướng hợp lệ (tính đối xứng và xác định dương x^T A x > 0 với mọi x khác 0) để tiện ôn tập.

<br>

<a id="node-xi1bfks"></a>

## Dot product và bilinear mapping

<p align="center"><kbd><img src="assets/clqp8k34yhl.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: dot product xᵀy = x1y1 + ... + xnyn chỉ là một loại inner product cụ thể. Bilinear mapping Ω nhận hai vector, ra một số thực, và tuyến tính theo từng đối số một (3.6), (3.7). Ví dụ số nhỏ: x = \[1 2\], y = \[3 4\] thì xᵀy = 1×3 + 2×4 = 11. Giống linear mapping ở 2.7 nhưng có hai chỗ để nhét vector vào.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự hiểu bài rất tốt về bản chất của dot product và khái niệm ánh xạ song tuyến tính (bilinear mapping), kèm ví dụ tính toán chính xác và trực giác rõ ràng.
>
> **✓ Strengths**
> - Nắm đúng bản chất dot product (tích vô hướng chính tắc) chỉ là một trường hợp cụ thể của inner product.
> - Hiểu chính xác định nghĩa trực quan của bilinear mapping là tuyến tính theo từng biến riêng biệt.
> - Ví dụ tính toán cụ thể, chuẩn xác và liên hệ trực giác tốt với ánh xạ tuyến tính ở phần trước.
>
> **💡 Deeper notes**
> - Để một bilinear mapping trở thành inner product (trên không gian vector thực), nó còn cần thỏa mãn thêm hai điều kiện: tính đối xứng (symmetric) và tính xác định dương (positive definite).
> - Về mặt ký hiệu giải số chặt chẽ, x và y là các vector cột x = [1, 2]ᵀ để phép nhân xᵀy đúng quy tắc nhân ma trận (1×2 nhân 2×1 cho ra scalar 1×1).

<br>

<a id="node-uyb3dmq"></a>

## Inner product = bilinear + symmetric + positive definite

<p align="center"><kbd><img src="assets/q9t81km68yg.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: inner product là bilinear mapping thoả hai điều kiện, symmetric là Ω(x, y) = Ω(y, x), positive definite là Ω(x, x) ≥ 0 với mọi x, và bằng 0 thì x phải là vector 0. Vậy ⟨x, x⟩ giống như bình phương độ dài, nên mình thấy nó nối với norm ở 3.1: ∥x∥ = √⟨x, x⟩ cho ra một norm. Chỗ này mình chưa chắc phần positive definite lắm nhưng cứ nhớ là x khác 0 thì ⟨x, x⟩ dương.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chính xác và thể hiện sự hiểu bài sâu sắc khi kết nối đúng bản chất của tích vô hướng với khái niệm độ dài (chuẩn norm).
>
> **✓ Strengths**
> - Nắm chuẩn định nghĩa inner product là ánh xạ song tuyến tính (bilinear mapping) vừa đối xứng vừa xác định dương.
> - Hiểu đúng tính chất xác định dương theo dạng tương đương: ⟨x, x⟩ ≥ 0 với mọi x và ⟨x, x⟩ = 0 ⇔ x = 0 (tức x khác 0 thì ⟨x, x⟩ > 0).
> - Có trực giác toán học rất tốt khi liên hệ ⟨x, x⟩ với bình phương độ dài và định nghĩa chuẩn ∥x∥ = √⟨x, x⟩.
>
> **💡 Deeper notes**
> - Từ tiên đề song tuyến tính (bilinearity), tính chất Ω(0, 0) = 0 thực chất tự động được thỏa mãn do Ω(0·0, 0) = 0·Ω(0, 0) = 0; điều kiện cốt lõi của xác định dương (positive definite) nằm ở việc ⟨x, x⟩ > 0 với mọi x ≠ 0.

<br>

<a id="node-6ugtvyp"></a>

## Ví dụ 3.3: inner product không phải dot product

<p align="center"><kbd><img src="assets/oysoavnuraq.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 3.3 trên R2: ⟨x, y⟩ = x1y1 − (x1y2 + x2y1) + 2x2y2. Thử x = \[1 1\], y = \[1 1\] thì được 1 − (1 + 1) + 2 = 1 &gt; 0, nhưng đó mới chỉ là một vector, chưa đủ để kết luận. Sửa lại: bilinear và symmetric thì chưa chắc là inner product, vẫn phải kiểm tra positive definite, tức ⟨x, x⟩ &gt; 0 với mọi x ≠ 0. Ở đây ⟨x, x⟩ = x1² − 2x1x2 + 2x2² = (x1 − x2)² + x2², bằng 0 chỉ khi x1 = x2 = 0, nên công thức này đúng là inner product.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và chặt chẽ khi chỉ ra rằng kiểm tra một vector cụ thể là chưa đủ, đồng thời biến đổi đúng dạng bình phương để chứng minh tính xác định dương (positive definite).
>
> **✓ Strengths**
> - Nhận thức đúng việc kiểm tra trên một vector cụ thể không đủ để kết luận tính xác định dương.
> - Biến đổi hằng đẳng thức (x1 - x2)² + x2² chính xác để chứng minh ⟨x, x⟩ > 0 với mọi x ≠ 0.
>
> **💡 Deeper notes**
> - Dạng song tuyến tính đối xứng này có thể biểu diễn qua ma trận A = [[1, -1], [-1, 2]]; việc kiểm tra tính xác định dương cũng có thể thực hiện thông qua định thức các định tử con chính (tiêu chuẩn Sylvester) hoặc các giá trị riêng dương.

<br>

<a id="node-j3d3fmr"></a>

## Ma trận A của inner product và Định nghĩa 3.4

<p align="center"><kbd><img src="assets/zmki5d97pdn.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: chọn basis B thì ⟨x, y⟩ = x̂ᵀAŷ với A_ij = ⟨bi, bj⟩, nên inner product được xác định hoàn toàn bởi A. Vì inner product symmetric nên A symmetric, và vì positive definite nên xᵀAx &gt; 0 với mọi x ≠ 0. Ma trận như vậy gọi là symmetric positive definite. Cái dạng xᵀAx này làm mình nhớ tới hồi quy, nơi có XᵀX.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chính xác và thể hiện sự hiểu sâu sắc về biểu diễn ma trận của tích vô hướng cũng như ma trận đối xứng xác định dương. Liên hệ trực giác với ma trận Gram XᵀX trong hồi quy cũng rất chuẩn xác.
>
> **🟡 Minor issues**
>
> **1.** *"vì positive definite nên xᵀAx > 0 với mọi x ≠ 0"*
>
> Có sự lẫn lộn nhẹ về ký hiệu: ở vế trước bạn dùng x̂ để chỉ vector tọa độ của x đối với cơ sở B, nhưng ở đây lại viết xᵀAx thay vì x̂ᵀAx (với x̂ ≠ 0).
>
>
> **✓ Strengths**
> - Nắm vững cách biểu diễn tích vô hướng trong không gian hữu hạn chiều thông qua ma trận trọng số A.
> - Hiểu rõ mối liên hệ giữa tính chất đối xứng, xác định dương của tích vô hướng với tính chất của ma trận A.
> - Có liên hệ trực giác rất tốt với ma trận Gram XᵀX trong bài toán hồi quy.
>
> **💡 Deeper notes**
> - Biểu diễn tích vô hướng qua ma trận A chỉ áp dụng trực tiếp cho không gian vector hữu hạn chiều; với không gian vô hạn chiều (như không gian hàm), khái niệm tích vô hướng vẫn tồn tại nhưng không thể biểu diễn bằng ma trận hữu hạn.
> - Ma trận XᵀX trong hồi quy là nửa xác định dương (positive semi-definite) nói chung, và chỉ thực sự xác định dương (positive definite) khi ma trận thiết kế X có các cột độc lập tuyến tính (full column rank).

<br>

<a id="node-5kybyk7"></a>

## Ví dụ 3.4: A1 positive definite, A2 thì không

<p align="center"><kbd><img src="assets/q8fomescrp7.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: A1 = \[9 6; 6 5\] có xᵀA1x = 9x1² + 12x1x2 + 5x2² = (3x1 + 2x2)² + x2² &gt; 0 nên là positive definite. A2 = \[9 6; 6 3\] cũng symmetric nhưng thành (3x1 + 2x2)² − x2², thử x = \[2 -3\] ra 0 − 9 &lt; 0. Còn tính chất sách nêu: kernel của A chỉ có 0, và các phần tử đường chéo aii &gt; 0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác, nắm vững phương pháp biến đổi tổng bình phương và tìm đúng phản ví dụ vector x để chứng minh ma trận A2 không xác định dương.
>
> **🟡 Minor issues**
>
> **1.** *"(3x1 + 2x2)² + x2² > 0 nên là positive definite"*
>
> Cần lưu ý thêm điều kiện x ≠ 0 (vectơ khác không), vì nếu x = 0 thì biểu thức bằng 0; biểu thức chỉ luôn dương ngặt với mọi x ≠ 0.
>
>
> **✓ Strengths**
> - Biến đổi đúng dạng toàn phương bằng cách hoàn thành bình phương cho cả hai ma trận.
> - Chọn đúng vector kiểm tra x = [2, -3] để chỉ ra giá trị âm cho dạng toàn phương của A2.
> - Ghi nhớ chính xác các tính chất quan trọng của ma trận đối xứng xác định dương (hạt nhân tầm thường và các phần tử đường chéo dương).
>
> **💡 Deeper notes**
> - Các tính chất như kernel(A) = {0} (A khả nghịch) và a_ii > 0 chỉ là điều kiện cần đối với ma trận đối xứng xác định dương, không phải điều kiện đủ (ví dụ A2 vẫn có đường chéo 9 > 0 và 3 > 0 nhưng không xác định dương).

<br>

