# 1.3 Trigonometric Functions

📊 **Progress:** `4` Notes | `4` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Radian: đo góc bằng độ dài cung](#node-b7lopl6) |
| 2 | [Sáu hàm lượng giác và góc ở standard position](#node-d6wvnv3) |
| 3 | [Định nghĩa sin, cos, tan qua toạ độ (x, y)](#node-0kphu91) |

---

<a id="node-jdwa6it"></a>

> [!NOTE]
> Hôm nay mình đọc phần đầu của mục 1.3: radian, rồi định nghĩa sin, cos, tan trên unit circle. Cảm giác ban đầu là khá quen vì đã học ở cấp 3, nhưng cách sách gắn mọi thứ vào toạ độ (x, y) của một điểm làm mình thấy nó giống một function thật sự hơn.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú thể hiện góc nhìn rất chuẩn xác: việc định nghĩa trên đường tròn đơn vị giúp mở rộng lượng giác từ hình học tam giác thành các hàm số thực nhận đầu vào là góc radian.
>
> **✓ Strengths**
> - Nắm bắt tốt bản chất hàm số của các hàm lượng giác khi liên kết trực tiếp góc quay radian với tọa độ (x, y) trên đường tròn đơn vị.
>
> **💡 Deeper notes**
> - Trên đường tròn đơn vị tâm gốc tọa độ bán kính 1, điểm tương ứng với góc θ có tọa độ chính xác là (cos θ, sin θ); cách định nghĩa này mở rộng tập xác định của sin và cos sang toàn bộ tập số thực R (kể cả góc âm và góc lớn hơn 2π).

<br>

<a id="node-b7lopl6"></a>

## Radian: đo góc bằng độ dài cung

<p align="center"><kbd><img src="assets/8yiahc08gc5.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: radian là cách đo góc bằng độ dài cung trên unit circle, tức đường tròn bán kính 1.
>
> \- Góc θ ứng với cung dài s thì số đo radian của nó chính là s. Vậy góc ứng với cung dài 1 là 1 radian.
>
> \- Cả vòng 360° ứng với chu vi 2π, nên 360° = 2π rad và 180° = π rad. Từ đó muốn đổi độ sang radian thì nhân với π/180, đổi ngược lại thì nhân với 180/π.
>
> \- Ví dụ tự nghĩ: 90° ⋅ π/180 = π/2, còn 2π/3 rad ⋅ 180/π = 120°. Bảng 1.8 chỉ là các góc hay gặp để mình thuộc luôn.
>
> \- Sách nói radian 'tự nhiên' hơn độ vì gắn trực tiếp với unit circle. Mình hiểu là khi dùng radian thì không cần hằng số đổi đơn vị nào cả.
>
> \- Chỗ còn chưa chắc: vì sao sách cứ nhấn mạnh radian trong khi độ nhìn quen hơn. Chắc sau này lúc tính đạo hàm của sin thì mới thấy rõ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, hiểu đúng bản chất định nghĩa radian trên đường tròn đơn vị và tự phát triển tốt quy tắc chuyển đổi độ - radian cùng dự đoán chính xác về vai trò của nó trong giải tích.
>
> **✓ Strengths**
> - Nắm vững định nghĩa góc theo radian thông qua độ dài cung tương ứng trên đường tròn đơn vị.
> - Tự suy luận chính xác công thức chuyển đổi qua lại giữa độ và radian cùng các ví dụ cụ thể.
> - Có trực giác toán học rất tốt khi liên hệ tính 'tự nhiên' của radian với các công thức giải tích (đạo hàm) sau này.
>
> **💡 Deeper notes**
> - Trên đường tròn tổng quát bán kính r bất kỳ, góc chắn cung s được tính là θ = s / r, giải thích vì sao radian thực chất là tỉ số giữa hai độ dài nên là đại lượng không thứ nguyên (dimensionless).
> - Dự đoán của bạn về đạo hàm là hoàn toàn chính xác: các hệ thức cơ bản như lim(x→0) (sin x)/x = 1 hay (sin x)' = cos x chỉ đúng khi x đo bằng radian; nếu dùng độ, ta luôn bị vướng hằng số π/180.

**🔗 See also:** [Graph của function là tập các điểm (x, y)](./11_review_of_functions.md#node-sil8bxl) · [Sáu hàm lượng giác và góc ở standard position](#node-d6wvnv3)

<br>

<a id="node-d6wvnv3"></a>

## Sáu hàm lượng giác và góc ở standard position

<p align="center"><kbd><img src="assets/h586nvzxlcq.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: các hàm lượng giác biến một góc thành toạ độ của một điểm trên đường tròn, và cũng làm được chiều ngược lại là cho điểm rồi tìm góc.
>
> \- Đoạn này chưa viết công thức mà chỉ dựng bối cảnh: lấy unit circle tâm O, một điểm P = (x, y) nằm trên nó.
>
> \- Góc θ có cạnh đầu (initial side) nằm trên trục x dương, cạnh cuối (terminal side) là đoạn OP. Góc đặt như vậy gọi là standard position.
>
> \- Sau đó sáu hàm của θ sẽ được định nghĩa qua x và y. Mình đoán sin và cos là hai hàm gốc, còn các hàm còn lại là tỉ số của chúng.
>
> \- Sách còn nói hàm lượng giác dùng được cho bất kỳ đường tròn nào, không chỉ unit circle, và cho cả các cạnh trong tam giác.
>
> \- Ví dụ tự nghĩ: góc 90° thì P nằm ngay trên trục y, tức P = (0, 1).
>
> \- Chỗ chưa chắc: góc âm hay góc lớn hơn một vòng thì cạnh cuối nằm ở đâu, chắc ví dụ phía sau sẽ giải thích.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác và đầy đủ các ý cốt lõi trong đoạn văn bản gốc, đồng thời có ví dụ minh họa và đặt câu hỏi mở rộng rất tốt.
>
> **✓ Strengths**
> - Nắm rõ định nghĩa góc ở vị trí chuẩn (standard position) gồm trục dương Ox làm cạnh đầu và đoạn OP làm cạnh cuối.
> - Hiểu đúng mục đích của hàm lượng giác trong việc liên kết góc với toạ độ trên đường tròn đơn vị và đường tròn tổng quát.
> - Tự đưa ra ví dụ trực quan đúng đắn cho góc 90° ứng với toạ độ (0, 1).
>
> **💡 Deeper notes**
> - Đối với băn khoăn về góc âm hoặc góc lớn hơn một vòng: góc dương quay ngược chiều kim đồng hồ, góc âm quay cùng chiều kim đồng hồ; các góc hơn kém nhau bội số của 360° (hoặc 2π) sẽ có cùng vị trí cạnh cuối (coterminal angles).

**🔗 See also:** [Radian: đo góc bằng độ dài cung](#node-b7lopl6) · [Định nghĩa sin, cos, tan qua toạ độ (x, y)](#node-0kphu91)

<br>

<a id="node-0kphu91"></a>

## Định nghĩa sin, cos, tan qua toạ độ (x, y)

<p align="center"><kbd><img src="assets/q04ycxyuxe.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/nzqlv8vun3.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: với P = (x, y) trên unit circle và góc θ như trên thì sinθ = y, cosθ = x, tanθ = y/x. Ba hàm còn lại là nghịch đảo: cscθ = 1/y, secθ = 1/x, cotθ = x/y.
>
> \- Hàm nào có mẫu bằng 0 thì không xác định. Nếu x = 0 thì sec và tan không xác định, nếu y = 0 thì cot và csc không xác định.
>
> \- Với vòng tròn bán kính r bất kỳ, mình rút ra là cosθ = x/r và sinθ = y/r. Suy ra x = r cosθ và y = r sinθ, nên chỉ cần biết r và góc là tìm ra điểm.
>
> \- Ví dụ tự nghĩ: r = 5 và θ = 60° thì x = 5 ⋅ 1/2 = 2.5, còn y = 5 ⋅ √3/2.
>
> \- Mình thấy công thức này giống việc đổi toạ độ cực sang toạ độ vuông góc, và nó cũng hao hao ma trận quay trong MML.
>
> \- Chỗ chưa chắc: tanθ = y/x nhưng khi nào thì nó 'nổ' thì mình phải nhớ cho kỹ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác định nghĩa các hàm lượng giác trên đường tròn đơn vị cũng như trường hợp mở rộng bán kính r. Ví dụ tính toán tự lấy và liên hệ sang hệ toạ độ cực/ma trận quay đều rất chuẩn xác.
>
> **✓ Strengths**
> - Nắm chuẩn định nghĩa 6 hàm lượng giác cùng điều kiện xác định tương ứng khi mẫu số bằng 0.
> - Hiểu đúng và chuyển đổi chuẩn xác mối liên hệ toạ độ x, y qua bán kính r và góc θ (toạ độ cực sang toạ độ Descartes).
> - Tự lấy ví dụ tính toán số học cụ thể chính xác và có liên hệ thực tế sang kiến thức ma trận quay trong MML.
>
> **💡 Deeper notes**
> - Để giải đáp băn khoăn khi nào tanθ 'nổ' (không xác định): tanθ = y/x không xác định khi x = 0, tức điểm P nằm trên trục tung, tương ứng các góc θ = π/2 + kπ (90°, 270°,...).

**🔗 See also:** [Sáu hàm lượng giác và góc ở standard position](#node-d6wvnv3) · [Matrix, phép cộng và phép nhân *(Mathematics for Machine Learning)*](../mathematics_for_machine_learning/22_matrices.md#node-f676v16)

<br>

