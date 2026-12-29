# 1.2 Basic Classes of Functions

📊 **Progress:** `3` Notes | `2` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**2 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Vì sao hệ số a chính là slope](#node-n862y9c) |
| 2 | [Point-slope, slope-intercept và standard form](#node-zlydesz) |

---

<a id="node-17uuanw"></a>

> [!NOTE]
> Hôm nay mình mới đọc đầu mục 1.2, chủ yếu là linear function, slope và các dạng phương trình của đường thẳng. Phần này nghe quen từ hồi cấp ba, nhưng sách nói rõ vì sao slope chính là hệ số a nên mình đọc chậm lại.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú mang tính chất nhật ký theo dõi học tập, thể hiện thái độ học tập tốt khi chú trọng tìm hiểu bản chất của hệ số góc thay vì chỉ ghi nhớ máy móc.
>
> **✓ Strengths**
> - Người học thể hiện tư duy học tập sâu sắc khi chú ý đến lý do bản chất vì sao hệ số a lại chính là hệ số góc (slope) trong hàm số tuyến tính.
>
> **💡 Deeper notes**
> - Trong hàm số tuyến tính dạng y = ax + b, hệ số a phản ánh tỷ lệ thay đổi không đổi giữa tung độ và hoành độ (Δy / Δx), đồng thời chính là đạo hàm của hàm số tại mọi điểm.

<br>

<a id="node-n862y9c"></a>

## Vì sao hệ số a chính là slope

<p align="center"><kbd><img src="assets/7muumntphbt.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách định nghĩa slope m = Δy / Δx = (y2 - y1) / (x2 - x1), rồi kiểm tra xem định nghĩa đó khớp với công thức f(x) = ax + b thế nào.
>
> \- Thay x = 0 thì f(0) = b, nên (0, b) nằm trên đường. Thay x = 1 thì f(1) = a + b, nên (1, a + b) cũng nằm trên đường.
>
> \- Lấy hai điểm này tính slope: ((a + b) - b) / (1 - 0) = a. Vậy hệ số a chính là slope, còn b là y-intercept, tức chỗ đường cắt trục y.
>
> \- Vì hay dùng chữ m cho slope nên viết f(x) = mx + b, gọi là slope-intercept form.
>
> \- Nếu biết đường đi qua (x1, y1) với slope m, thì mọi điểm (x, f(x)) khác đều thoả m = (f(x) - y1) / (x - x1).
>
> Ví dụ mình nghĩ: f(x) = 3x - 2 thì slope là 3 và cắt trục y tại (0, -2). Mình thấy cách chọn hai điểm x = 0 và x = 1 khá gọn, vì mẫu số chỉ còn 1.
>
> Chỗ mình còn lăn tăn: sách chỉ thử hai điểm đặc biệt này, mình tin được vì phần trước đã nói slope không đổi.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chuẩn xác, nắm vững bản chất của dạng slope-intercept form và liên hệ tốt với công thức độ dốc tổng quát.
>
> **✓ Strengths**
> - Tóm tắt chính xác các bước tính toán từ sách và hiểu rõ ý nghĩa hình học của hai hệ số a và b.
> - Tự đưa ra ví dụ minh họa cụ thể f(x) = 3x - 2 để củng cố cách xác định hệ số góc và tung độ gốc.
> - Có tư duy phản biện tốt khi đặt câu hỏi về tính tổng quát khi chỉ chọn hai điểm đặc biệt x = 0 và x = 1.
>
> **💡 Deeper notes**
> - Để giải tỏa băn khoăn về tính tổng quát: bạn hoàn toàn có thể chọn hai điểm bất kỳ (x1, ax1 + b) và (x2, ax2 + b) với x1 khác x2. Khi đó độ dốc là [(ax2 + b) - (ax1 + b)] / (x2 - x1) = a(x2 - x1) / (x2 - x1) = a, chứng minh độc lập rằng độ dốc luôn bằng a trên toàn bộ đường thẳng mà không cần dựa vào giả định trước đó.

<br>

<a id="node-zlydesz"></a>

## Point-slope, slope-intercept và standard form

<p align="center"><kbd><img src="assets/9bg58s2bzr.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: một đường thẳng có thể viết bằng ba dạng, tuỳ mình biết gì về nó.
>
> \- Point-slope: y - y1 = m(x - x1), dùng khi biết một điểm (x1, y1) và slope m. Dạng này suy ra từ m = (f(x) - y1) / (x - x1) bằng cách nhân chéo.
>
> \- Slope-intercept: y = mx + b, dùng khi biết slope và chỗ cắt trục y.
>
> \- Standard form: ax + by = c với a, b không đồng thời bằng 0. Dạng này tổng quát hơn vì viết được cả đường thẳng đứng x = k.
>
> Mình hiểu lại: không phải đường thẳng nào cũng là graph của một linear function. Đường thẳng đứng x = k không phải graph của hàm số nào (một giá trị x ứng với vô số giá trị y), và slope của nó không xác định (undefined), chứ không phải là m rất lớn. Nên y = mx + b và point-slope chỉ dùng được cho đường không đứng; đường thẳng đứng phải viết bằng standard form ax + by = c (với b = 0) hay x = k.
>
> Ví dụ mình nghĩ: đường qua (1, 2) với slope 3 là y - 2 = 3(x - 1), khai triển ra y = 3x - 1, còn nếu viết theo standard form thì 3x - y = 1.
>
> Chỗ mình chưa chắc là khi nào nên chọn dạng nào, chắc cứ nhìn đề cho gì thì dùng dạng đó, nhưng nếu đường thẳng đứng (slope không xác định) thì bắt buộc dùng x = k hay standard form.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm vững bản chất của cả ba dạng phương trình đường thẳng và giải thích chuẩn xác lý do đường thẳng đứng không phải là đồ thị hàm số.
>
> **✓ Strengths**
> - Hiểu rất rõ và chính xác sự khác biệt cùng phạm vi áp dụng của ba dạng: point-slope, slope-intercept và standard form.
> - Nắm chuẩn bản chất đường thẳng đứng: có hệ số góc không xác định (undefined) chứ không phải 'rất lớn', và không thể biểu diễn bằng hàm số do một giá trị x tương ứng vô số y.
> - Tự lấy ví dụ và chuyển đổi mượt mà, chính xác qua lại giữa cả ba dạng phương trình.
>
> **💡 Deeper notes**
> - Khi xét công thức định nghĩa hệ số góc ban đầu m = (y - y1)/(x - x1), điều kiện mẫu số x khác x1 là bắt buộc; việc nhân chéo sang dạng point-slope y - y1 = m(x - x1) giúp phương trình bao hàm được cả chính điểm (x1, y1).

**🔗 See also:** [Minus-1 trick và ý tưởng tìm nghịch đảo *(Mathematics for Machine Learning)*](../mathematics_for_machine_learning/23_solving_systems_of_linear_equations.md#node-eay8wa7)

<br>

