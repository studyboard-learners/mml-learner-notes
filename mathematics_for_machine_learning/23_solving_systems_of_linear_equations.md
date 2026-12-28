# 2.3 Solving Systems of Linear Equations

📊 **Progress:** `4` Notes | `3` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Minus-1 trick và ý tưởng tìm nghịch đảo](#node-eay8wa7) |
| 2 | [Ví dụ 2.9: nghịch đảo ma trận 4×4 bằng Gauss](#node-2f63gpu) |
| 3 | [2.3.4 Giải hệ bằng nghịch đảo hay A⊤A](#node-9vo41hf) |

---

<a id="node-rd4g6bf"></a>

> [!NOTE]
> Hôm nay mình đọc nửa sau của mục 2.3: mẹo minus-1 để đọc nghiệm của hệ thuần nhất, cách tìm nghịch đảo bằng Gaussian elimination và các cách giải 𝐀𝐱 = 𝐛. Phần hệ số, pivot thì còn rối, nhưng ví dụ nghịch đảo thì dễ theo.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chép tóm tắt tốt nội dung đã đọc và nhận biết rõ phần kiến thức bản thân còn vướng mắc.
>
> **✓ Strengths**
> - Tóm lược chính xác các chủ đề trọng tâm của nửa sau mục 2.3 và tự nhận diện được phần pivot/hệ số cần luyện tập thêm.
>
> **💡 Deeper notes**
> - Đối với mẹo trừ 1 ('minus-1 trick' hay minus-I trick) khi tìm cơ sở cho nullspace, lưu ý cần đưa ma trận về dạng bậc thang rút gọn (RREF) và chú ý thứ tự các biến pivot cùng biến tự do.

<br>

<a id="node-eay8wa7"></a>

## Minus-1 trick và ý tưởng tìm nghịch đảo

<p align="center"><kbd><img src="assets/qz9iq0w7fde.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: minus-1 trick là mẹo đọc nghiệm của 𝐀𝐱 = 0 khi 𝐀 đã ở reduced row-echelon form.
>
> \- Chỗ nào thiếu pivot trên đường chéo thì mình chèn thêm một hàng có số -1 đúng vị trí đó, để ma trận thành 5 × 5 (ma trận gốc là 3 × 5 nên thêm 2 hàng).
>
> \- Sau đó các cột có -1 trên đường chéo chính là nghiệm của 𝐀𝐱 = 0. Trong ví dụ 2.8 đó là \[3 -1 0 0 0\] và \[3 0 9 -4 -1\], nhân với λ1 và λ2, giống kết quả 'nhìn ra bằng mắt' ở (2.50).
>
> \- Vì sao chạy được: mỗi cột có -1 là cách viết một cột không pivot bằng tổ hợp các cột pivot bên trái, rồi trừ đi chính nó nên ra 0. Sách nói các cột đó là basis của kernel (null space), phần này mình chưa học tới nên tạm nhớ vậy.
>
> \- Phần cuối: để tính 𝐀⁻¹ thì giải 𝐀𝐗 = 𝐈, viết \[A | I\] rồi biến đổi thành \[I | A ¹\]. Ví dụ mình tự nghĩ: A = \[2 0; 0 4\] thì bên phải ra \[1/2 0; 0 1/4\].
>
> \- Mình còn chưa chắc vì sao các hàng -1 thêm vào lại không làm đổi tập nghiệm của hệ.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện trực giác chính xác về bản chất của mẹo minus-1 trick và phương pháp tìm ma trận nghịch đảo qua biến đổi sơ cấp.
>
> **🟡 Minor issues**
>
> **1.** *"[3 -1 0 0 0] và [3 0 9 -4 -1]"*
>
> Các nghiệm là các vector cột trong R^5, khi viết dưới dạng hàng nên có ký hiệu chuyển vị (chẳng hạn [3, -1, 0, 0, 0]^T) để chuẩn xác về mặt kích thước ma trận/vector.
>
> **2.** *"[I | A ¹]"*
>
> Lỗi gõ ký hiệu thiếu dấu trừ ở số mũ (viết nhầm thành A ¹ thay vì A⁻¹).
>
>
> **✓ Strengths**
> - Hiểu đúng quy trình chèn hàng chứa -1 vào các vị trí thiếu pivot trên đường chéo chính để đọc ra nghiệm cơ bản.
> - Trực giác rất tốt về lý do minus-1 trick hoạt động: phân tích cột không pivot thành tổ hợp tuyến tính các cột pivot và trừ đi chính nó.
> - Nắm chuẩn phương pháp biến đổi ma trận mở rộng [A | I] thành [I | A⁻¹] để tìm ma trận nghịch đảo và tự cho được ví dụ minh họa đúng.
>
> **💡 Deeper notes**
> - Về thắc mắc của bạn: Việc thêm các hàng chứa -1 không làm thay đổi hệ nghiệm của Ax = 0 vì các hàng này không dùng để 'giải hệ mới' mà là một thủ thuật hình thức (algorithmic trick) nhằm gán biến tự do x_k = -1 (hoặc 1), từ đó tự động đọc ra các vector cơ sở của hạt nhân (null space) trực tiếp từ các cột của ma trận A tilde.

**🔗 See also:** [Nhìn hình học: nghiệm là giao của các đường](./21_systems_of_linear_equations.md#node-wz4kfb1) · [Point-slope, slope-intercept và standard form *(Calculus Volume 1)*](../calculus_volume_1/12_basic_classes_of_functions.md#node-zlydesz) · [2.3.4 Giải hệ bằng nghịch đảo hay A⊤A](#node-9vo41hf)

<br>

<a id="node-2f63gpu"></a>

## Ví dụ 2.9: nghịch đảo ma trận 4×4 bằng Gauss

<p align="center"><kbd><img src="assets/bs4odsssh5.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: ví dụ 2.9 là một lần chạy trọn thuật toán tìm nghịch đảo cho ma trận 4 × 4.
>
> \- Bước một: ghép 𝐀 với ma trận đơn vị bên phải, thành bảng 4 hàng 8 cột.
>
> \- Bước hai: dùng Gaussian elimination (đổi chỗ hàng, nhân hàng với hằng số khác 0, cộng các hàng) cho đến khi nửa trái thành 𝐈. Lúc đó nửa phải chính là 𝐀⁻¹. Hàng đầu của nghịch đảo là \[-1 2 -2 2\], hàng cuối là \[-1 0 -1 2\].
>
> \- Sách kiểm tra bằng cách nhân 𝐀𝐀⁻¹ và thấy ra I4. Mình thấy bước kiểm tra này đáng làm vì tính tay rất dễ sai một dấu.
>
> \- Ví dụ tự kiểm: hàng 2 của A là \[1 1 0 0\], nhân với cột 2 của nghịch đảo \[2 -1 -1 0\] ra 2 - 1 = 1, đúng là phần tử đường chéo của 𝐈. Còn nhân với cột 1 \[-1 1 1 -1\] ra -1 + 1 = 0, cũng đúng.
>
> \- Chỗ chưa chắc: mình chưa biết chọn thứ tự biến đổi hàng thế nào cho ít bước nhất, hiện chỉ làm theo cảm giác và dễ lạc.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác quy trình tìm ma trận nghịch đảo bằng phép biến đổi sơ cấp, đồng thời tự kiểm tra phép nhân ma trận rất chuẩn xác.
>
> **✓ Strengths**
> - Hiểu đúng cấu trúc ma trận bổ sung [A | I] với kích thước 4x8 và kết quả thu được [I | A^-1].
> - Chủ động thực hiện phép kiểm tra độc lập một vài phần tử tích giữa hàng của A và cột của A^-1 rất chính xác.
> - Nắm rõ 3 phép biến đổi hàng sơ cấp cơ bản trong thuật toán khử.
>
> **💡 Deeper notes**
> - Quá trình đưa ma trận về dạng bậc thang rút gọn (reduced row-echelon form / RREF) để nửa trái thành I thường được gọi cụ thể là thuật toán Gauss-Jordan (Gaussian elimination thông thường chỉ dừng ở ma trận tam giác trên).
> - Về băn khoăn chọn thứ tự biến đổi: chiến lược chuẩn là đi từ trái qua phải, làm sạch từng cột từ dưới pivot (khử xuôi để tạo ma trận tam giác), sau đó làm sạch các phần tử phía trên pivot từ phải qua trái (khử ngược).

**🔗 See also:** [Ví dụ AB và BA: nhân không giao hoán](./22_matrices.md#node-kp69uvy)

<br>

<a id="node-9vo41hf"></a>

## 2.3.4 Giải hệ bằng nghịch đảo hay A⊤A

<p align="center"><kbd><img src="assets/clde9tmwpls.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách giả sử hệ 𝐀𝐱 = 𝐛 đã có nghiệm. Nếu vô nghiệm thì phải dùng nghiệm xấp xỉ, ví dụ linear regression ở chương 9.
>
> \- Cách một: nếu 𝐀 vuông và khả nghịch thì 𝐱 = 𝐀⁻¹𝐛. Sách nói điều kiện này hay không thoả.
>
> \- Cách hai: nhân 𝐀ᵀ vào hai vế, được 𝐱 = (𝐀ᵀ𝐀)⁻¹𝐀ᵀ𝐛. Mình hiểu lại: 𝐀ᵀ𝐀 lúc nào cũng vuông, nhưng vuông chưa chắc đã khả nghịch. 𝐀ᵀ𝐀 chỉ khả nghịch khi các cột của 𝐀 độc lập tuyến tính (full column rank). Nếu các cột phụ thuộc tuyến tính thì det(𝐀ᵀ𝐀) = 0 và không tồn tại (𝐀ᵀ𝐀)⁻¹, lúc đó phải dùng ma trận giả nghịch đảo Moore-Penrose.
>
> \- Ví dụ mình nghĩ: hệ 3 phương trình, 2 ẩn thì 𝐀 là 3 × 2, không vuông, nhưng 𝐀ᵀ𝐀 là 2 × 2 nên áp dụng được.
>
> \- Mình thấy liên hệ với regression: dữ liệu nhiều hơn ẩn, giống bài toán least squares.
>
> \- Chỗ trước đây mình chưa rõ: sách ghi 'mild assumptions'. Giờ mình hiểu đó chính là điều kiện 𝐀 có các cột độc lập tuyến tính để 𝐀ᵀ𝐀 khả nghịch, không phải chi tiết kỹ thuật bỏ qua được.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu sâu sắc bản chất điều kiện 'mild assumptions' (full column rank) để ma trận $A^T A$ khả nghịch và liên hệ chính xác với bài toán bình phương tối thiểu (least squares).
>
> **✓ Strengths**
> - Nắm rất vững điều kiện khả nghịch của $A^T A$: luôn là ma trận vuông nhưng chỉ khả nghịch khi các cột của $A$ độc lập tuyến tính (full column rank).
> - Hiểu đúng và làm rõ cụm từ 'mild assumptions' trong giáo trình thay vì bỏ qua như một chi tiết phụ.
> - Liên hệ thực tế chính xác giữa hệ phương trình quá xác định (overdetermined system), ma trận giả nghịch đảo Moore-Penrose và hồi quy tuyến tính.
>
> **💡 Deeper notes**
> - Trong ví dụ 3 phương trình 2 ẩn ($A$ có kích thước $3 \times 2$), để công thức $x = (A^T A)^{-1} A^T b$ cho nghiệm chính xác của $Ax = b$, cần thêm điều kiện $b$ phải nằm trong không gian cột của $A$ (nếu không, công thức sẽ cho nghiệm xấp xỉ bình phương tối thiểu).
> - Khi $A$ có số hàng nhỏ hơn số cột (underdetermined system) và có full row rank, ma trận nghịch đảo phải được xây dựng từ bên phải: $A^T(A A^T)^{-1}$.

**🔗 See also:** [Điều kiện để nhân hai ma trận](./22_matrices.md#node-kl0zh9u) · [Minus-1 trick và ý tưởng tìm nghịch đảo](#node-eay8wa7)

<br>

