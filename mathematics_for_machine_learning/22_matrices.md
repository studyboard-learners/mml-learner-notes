# 2.2 Matrices

📊 **Progress:** `4` Notes | `3` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Điều kiện để nhân hai ma trận](#node-kl0zh9u) |
| 2 | [Ví dụ AB và BA: nhân không giao hoán](#node-kp69uvy) |
| 3 | [Matrix, phép cộng và phép nhân](#node-f676v16) |

---

<a id="node-q1bikf6"></a>

> [!NOTE]
> Hôm nay đọc mục 2.2 của MML: matrix là gì, cách cộng và nhân ma trận, và ví dụ cho thấy AB khác BA. Cảm nhận ban đầu là phép nhân ma trận khó nhớ hơn mình tưởng, phải ghi kỹ điều kiện về kích thước.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> Ghi chú tóm tắt chính xác các điểm cốt lõi của mục 2.2, đặc biệt là nhận thức rõ về tính không giao hoán và điều kiện kích thước trong phép nhân ma trận.
>
> **✓ Strengths**
> - Nhận biết chính xác tính chất không giao hoán nói chung của phép nhân ma trận (AB khác BA).
> - Xác định đúng mấu chốt quan trọng nhất khi nhân ma trận là điều kiện ràng buộc về kích thước các chiều.
>
> **💡 Deeper notes**
> - Điều kiện kích thước để nhân được ma trận: số cột của A phải bằng số hàng của B (nếu A thuộc R^{m x k} thì B phải thuộc R^{k x n}, cho ra ma trận kết quả cỡ m x n).
> - Ngay cả khi cả AB và BA cùng tồn tại và cùng kích thước (khi A và B là ma trận vuông cùng cấp), nhìn chung AB vẫn khác BA trừ các trường hợp đặc biệt (như với ma trận đơn vị hoặc ma trận nghịch đảo).

<br>

<a id="node-kl0zh9u"></a>

## Điều kiện để nhân hai ma trận

<p align="center"><kbd><img src="assets/r4k8hfykwj.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách giải thích cách tính từng phần tử của tích và đưa ra điều kiện để nhân được.
>
> \- Để tính cij thì lấy hàng thứ i của A nhân từng phần tử với cột thứ j của B rồi cộng lại, sau này sách gọi đó là dot product của hàng và cột.
>
> \- Điều kiện là hai kích thước nằm cạnh nhau phải bằng nhau: A cỡ n×k nhân B cỡ k×m ra C cỡ n×m. Mình từng nghĩ cứ AB làm được thì BA cũng làm được, nhưng thực ra sai: AB cần số cột của A bằng số hàng của B, còn BA lại cần số cột của B bằng số hàng của A. Ví dụ A cỡ n×k và B cỡ k×m với m ≠ n thì AB ra ma trận n×m, còn BA không xác định vì số cột của B (m) khác số hàng của A (n). Kể cả khi cả hai cùng làm được thì nhìn chung vẫn AB ≠ BA, nên điều kiện này không đối xứng.
>
> \- Ví dụ tự nghĩ: A cỡ 2×3 và B cỡ 3×2 thì AB ra ma trận 2×2. Còn x là vector cột 3×1 thì Ax ra vector 2×1.
>
> \- Sách nhấn mạnh nhân ma trận không phải nhân từng phần tử, tức là cij ≠ aij bij. Kiểu nhân từng phần tử trong lập trình với mảng mới gọi là Hadamard product.
>
> \- Chỗ mình còn lấn cấn là khi nào thì Hadamard product được dùng trong machine learning.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, hiểu sâu sắc bản chất điều kiện chiều khi nhân ma trận cũng như sự khác biệt giữa tích thông thường và Hadamard product.
>
> **✓ Strengths**
> - Nắm rất vững quy tắc ghép chiều của phép nhân ma trận và chỉ ra rõ ràng tính chất không giao hoán (AB xác định không đồng nghĩa BA xác định, hoặc nếu cả hai cùng xác định thì kết quả vẫn khác nhau).
> - Tự đưa ra ví dụ trực quan chính xác về nhân ma trận với ma trận và ma trận với vector cột.
> - Phân biệt chuẩn xác giữa tích ma trận đại số tuyến tính và tích từng phần tử (Hadamard product).
>
> **💡 Deeper notes**
> - Để giải đáp thắc mắc về Hadamard product trong ML: phép toán này rất phổ biến ở các cơ chế cổng (gating) trong LSTM/GRU, khi áp dụng mặt nạ (dropout mask/attention mask), hoặc khi kích hoạt phi tuyến kết hợp các đặc trưng cùng kích thước.

**🔗 See also:** [Dạng tổng quát và ví dụ vô nghiệm](./21_systems_of_linear_equations.md#node-atn9br6) · [Ví dụ AB và BA: nhân không giao hoán](#node-kp69uvy) · [2.3.4 Giải hệ bằng nghịch đảo hay A⊤A](./23_solving_systems_of_linear_equations.md#node-9vo41hf)

<br>

<a id="node-kp69uvy"></a>

## Ví dụ AB và BA: nhân không giao hoán

<p align="center"><kbd><img src="assets/c9izot5n9w6.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: ví dụ 2.3 cho một cặp A cỡ 2×3 và B cỡ 3×2, tính được cả AB lẫn BA nhưng hai kết quả hoàn toàn khác nhau.
>
> \- AB là ma trận 2×2, còn BA là ma trận 3×3, nên khác nhau ngay từ kích thước chứ không chỉ khác giá trị.
>
> \- Từ đó sách kết luận nhân ma trận không giao hoán, tức là AB ≠ BA. Mình hiểu là phải luôn để ý thứ tự khi viết.
>
> \- Ví dụ tự nghĩ với ma trận vuông: P = \[1 1; 0 1\], Q = \[1 0; 1 1\] thì PQ = \[2 1; 1 1\] còn QP = \[1 1; 1 2\]. Cùng cỡ mà vẫn khác nhau.
>
> \- Mình tự hỏi có cặp ma trận nào đặc biệt mà AB = BA không. Chắc có, ví dụ nhân với ma trận đơn vị, nhưng mình chưa chắc còn trường hợp nào khác.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu đúng bản chất phép nhân ma trận không giao hoán và còn chủ động tự xây dựng ví dụ ma trận vuông chính xác.
>
> **✓ Strengths**
> - Hiểu rõ việc AB và BA có thể khác nhau ngay từ kích thước (chiều không gian) cho tới giá trị cụ thể.
> - Tự đưa ra ví dụ bổ sung cho trường hợp ma trận vuông để chứng minh tính không giao hoán kể cả khi cùng kích thước, tính toán hoàn toàn chuẩn xác.
> - Đặt câu hỏi mở rộng rất hay và tự nhận diện được trường hợp ma trận đơn vị.
>
> **💡 Deeper notes**
> - Để AB = BA có thể xảy ra, điều kiện cần đầu tiên là cả A và B đều phải là ma trận vuông cùng kích thước n×n.
> - Một số trường hợp phổ biến khác mà hai ma trận giao hoán (AB = BA) bao gồm: ma trận vô hướng (dạng cI), hai ma trận là lũy thừa của nhau (A và A^k), ma trận khả nghịch và ma trận nghịch đảo của nó (A và A^(-1)), hoặc hai ma trận chéo hóa được đồng thời (có chung hệ vector riêng).

**🔗 See also:** [Điều kiện để nhân hai ma trận](#node-kl0zh9u) · [Ví dụ 2.9: nghịch đảo ma trận 4×4 bằng Gauss](./23_solving_systems_of_linear_equations.md#node-2f63gpu)

<br>

<a id="node-f676v16"></a>

## Matrix, phép cộng và phép nhân

<p align="center"><kbd><img src="assets/lpf3afygl4.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: matrix là một bảng số hình chữ nhật gồm m hàng và n cột, phần tử ở hàng i cột j viết là aij, và cả bảng thuộc ℝm×n.
>
> \- Ma trận chỉ có một hàng gọi là row vector, chỉ có một cột gọi là column vector, nên vector thật ra là trường hợp đặc biệt của matrix.
>
> \- Có thể xếp chồng các cột lại thành một vector dài, ví dụ ma trận 4×2 thành vector có 8 phần tử. Mình đoán cách này hay dùng khi cần đưa ma trận vào một model chỉ nhận vector.
>
> \- Phép cộng làm từng phần tử một nên hai ma trận phải cùng cỡ. Ví dụ \[1 2; 3 4\] + \[0 1; 1 0\] = \[1 3; 4 4\].
>
> \- Phép nhân C = 𝐀𝐁 thì cij = ∑ ail blj, tức là lấy hàng i của A nhân với cột j của B rồi cộng lại. Vì vậy số cột của A phải bằng số hàng của B, và kết quả có cỡ m×k.
>
> \- Mình còn chưa chắc vì sao sách định nghĩa phép nhân phức tạp như vậy thay vì nhân từng phần tử cho đơn giản.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác, súc tích và nắm trọn vẹn các khái niệm cơ bản về ma trận, phép cộng, phép nhân và phép trải phẳng (vectorization).
>
> **✓ Strengths**
> - Nắm vững định nghĩa kích thước ma trận, quy ước vector hàng/vector cột và điều kiện về số chiều khi cộng/nhân ma trận.
> - Hiểu đúng bản chất của phép trải phẳng ma trận (stacking columns) và phép nhân ma trận theo tích vô hướng giữa hàng và cột.
> - Đưa ra ví dụ minh họa cụ thể và có liên hệ thực tế tốt về việc đưa dữ liệu vào mô hình.
>
> **💡 Deeper notes**
> - Về thắc mắc 'vì sao phép nhân định nghĩa phức tạp': Phép nhân ma trận được định nghĩa như vậy để tương ứng với phép hợp thành (composition) của hai ánh xạ tuyến tính. Nếu định nghĩa nhân từng phần tử (gọi là Hadamard product), phép toán đó sẽ không biểu diễn được sự kết hợp liên tiếp của các phép biến đổi tuyến tính.

**🔗 See also:** [Data là vector, model, learning](./1_introduction_and_motivation.md#node-p352cjp) · [Function là gì: relation đặc biệt *(Calculus Volume 1)*](../calculus_volume_1/11_review_of_functions.md#node-w708qia) · [Định nghĩa sin, cos, tan qua toạ độ (x, y) *(Calculus Volume 1)*](../calculus_volume_1/13_trigonometric_functions.md#node-0kphu91)

<br>

