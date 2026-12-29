# 1.4 Inverse Functions

📊 **Progress:** `4` Notes | `4` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Inverse function: hàm 'undo' hàm gốc](#node-ehcdn9v) |
| 2 | [Định nghĩa inverse và f⁻¹ không phải 1/f](#node-x02jcvi) |
| 3 | [One-to-one và horizontal line test](#node-wsvtltf) |

---

<a id="node-0h89dsr"></a>

> [!NOTE]
> Hôm nay mình đọc đầu mục 1.4 của Calculus Volume 1: inverse function là gì, vì sao chỉ hàm one-to-one mới có inverse, và horizontal line test. Mình thấy phần này khá giống việc 'đảo ngược một quy trình', nên dễ hình dung hơn mình nghĩ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú thể hiện sự nắm bắt trực giác chính xác và tự nhiên về hàm ngược như một quá trình đảo ngược thao tác ban đầu.
>
> **✓ Strengths**
> - Liên hệ trực giác tốt khi ví hàm ngược như việc 'đảo ngược một quy trình', giúp nắm bắt bản chất của ánh xạ 1-1 và kiểm tra đường nằm ngang (horizontal line test).
>
> **💡 Deeper notes**
> - Trong thực tế giải tích, nhiều hàm không thỏa mãn tiêu chuẩn đường nằm ngang trên toàn tập xác định (như f(x) = x^2 hay các hàm lượng giác) vẫn có thể có hàm ngược nếu ta thu hẹp miền xác định (domain restriction).

<br>

<a id="node-ehcdn9v"></a>

## Inverse function: hàm 'undo' hàm gốc

<p align="center"><kbd><img src="assets/cipuxn6gspb.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: inverse function là hàm làm ngược lại đúng những gì hàm gốc đã làm, nên mọi thứ f làm thì inverse sẽ 'undo'.
>
> \- Sách lấy ví dụ f(x) = x³ + 4. Đặt y = x³ + 4 rồi giải ra x, ta được x là hàm của y, và đó chính là f ¹.
>
> \- Vì sao quan trọng: nếu có output y mà muốn biết input x nào đã tạo ra nó thì ta cần inverse.
>
> \- Ví dụ mình tự nghĩ: f(x) = 2x + 1 là 'nhân đôi rồi cộng 1', thì f ¹ phải là 'trừ 1 rồi chia đôi'. Thử với x = 3: f(3) = 7, rồi f ¹(7) = 3, về đúng chỗ cũ.
>
> \- Mục này còn nói sẽ xem đồ thị của f và f ¹ liên hệ với nhau thế nào, rồi áp dụng sang inverse trigonometric functions.
>
> \- Chỗ mình còn chưa chắc: lúc nào thì inverse 'tồn tại', sách mới chỉ nói là cần 'điều kiện' mà chưa nói rõ ngay ở đoạn này.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất tốt, thể hiện sự hiểu bài sâu sắc và trực quan chính xác về bản chất của hàm ngược. Bạn còn chủ động tự lấy ví dụ riêng và đặt câu hỏi mở rất chuẩn xác về điều kiện tồn tại.
>
> **✓ Strengths**
> - Nắm bắt chính xác bản chất trực quan của hàm ngược là phép toán 'undo' (đảo ngược lại tác động của hàm gốc).
> - Tự đặt ví dụ minh họa trực quan (f(x) = 2x + 1) và thử lại giá trị cụ thể để kiểm chứng suy luận.
> - Bao quát đúng lộ trình của tài liệu và tự đặt câu hỏi rất đúng trọng tâm về điều kiện tồn tại của hàm ngược.
>
> **💡 Deeper notes**
> - Để hàm ngược tồn tại như một hàm số hợp lệ, mỗi giá trị đầu ra y chỉ được tương ứng với duy nhất một giá trị đầu vào x; điều kiện này gọi là tính đơn ánh (one-to-one), thể hiện qua tiêu chuẩn đường nằm ngang (horizontal line test).
> - Trong thực hành giải tích, sau khi giải ra x theo y (x = f⁻¹(y)), thông thường ta sẽ hoán đổi lại ký hiệu biến thành y = f⁻¹(x) để tuân thủ quy ước x là biến độc lập đầu vào.

**🔗 See also:** [Function là gì: relation đặc biệt](./11_review_of_functions.md#node-w708qia)

<br>

<a id="node-x02jcvi"></a>

## Định nghĩa inverse và f⁻¹ không phải 1/f

<p align="center"><kbd><img src="assets/2mvr7hzxjm8.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: nếu f có domain D và range R thì inverse f ¹ có domain R và range D, sao cho f ¹(y) = x khi f(x) = y.
>
> \- Hai điều kiện đi cùng nhau: f ¹(f(x)) = x với mọi x trong D, và f(f ¹(y)) = y với mọi y trong R.
>
> \- Domain và range đổi chỗ cho nhau, giống hình 1.37 trong sách: range của f trở thành domain của f ¹.
>
> \- Sách nhấn mạnh dấu −1 ở đây KHÔNG phải số mũ, nên f ¹(x) ≠ 1/f(x). Mình dễ nhầm chỗ này vì x ¹ thì lại là 1/x.
>
> \- Ví dụ mình nghĩ ra: f(x) = 2x thì f ¹(x) = x/2, còn 1/f(x) = 1/(2x), hai cái khác hẳn nhau.
>
> \- Mình thấy cách nhớ này khá giống A ¹ trong ma trận: cũng là 'undo', chứ không phải một phép chia.
>
> \- Chưa chắc: không biết khi f ¹ có công thức thì hai điều kiện trên có luôn đủ để kết luận không.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác định nghĩa hàm ngược, phân biệt tốt ký hiệu số mũ với nghịch đảo và tự lấy được ví dụ minh họa trực quan.
>
> **✓ Strengths**
> - Nắm chuẩn định nghĩa và sự hoán đổi tập xác định - tập giá trị giữa hàm gốc và hàm ngược.
> - Tự đưa ra ví dụ so sánh f⁻¹(x) = x/2 và 1/f(x) = 1/(2x) rất rõ ràng, tránh nhầm lẫn ký hiệu.
> - Liên hệ tốt với phép nghịch đảo ma trận A⁻¹ mang bản chất hoàn tác ('undo') thay vì phép chia.
>
> **💡 Deeper notes**
> - Giải đáp thắc mắc cuối ghi chú: Nếu một hàm g thỏa mãn đồng thời cả hai điều kiện g(f(x)) = x với mọi x thuộc D và f(g(y)) = y với mọi y thuộc R thì g chắc chắn là hàm ngược duy nhất của f.
> - Điều kiện cốt lõi để hàm ngược tồn tại là hàm số f phải là một song ánh (cụ thể là đơn ánh trên D để mỗi y chỉ tương ứng duy nhất một x).

**🔗 See also:** [Minus-1 trick và ý tưởng tìm nghịch đảo *(Mathematics for Machine Learning)*](../mathematics_for_machine_learning/23_solving_systems_of_linear_equations.md#node-eay8wa7)

<br>

<a id="node-wsvtltf"></a>

## One-to-one và horizontal line test

<p align="center"><kbd><img src="assets/u14jnzxai9.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/zbthg1xhvak.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: để định nghĩa inverse thì mỗi output phải quay về đúng MỘT input. Hàm f(x) = x² không làm được vì x = ± căn của y, nên mỗi y &gt; 0 có hai input.
>
> \- Hàm gửi mỗi input sang một output khác nhau gọi là one-to-one: f(x1) ≠ f(x2) khi x1 ≠ x2. Ví dụ x³ + 4 thì ổn.
>
> \- Cách kiểm tra bằng đồ thị là horizontal line test: vẽ đường nằm ngang, nếu nó cắt đồ thị nhiều hơn một lần thì hàm không one-to-one.
>
> \- Phải phân biệt với vertical line test, cái đó chỉ cho biết một đồ thị có phải là function hay không.
>
> \- Cách mình dùng: với parabol y = x², mình thử đường ngang y = 1 và y = 4 trên TOÀN BỘ đồ thị thì thấy mỗi đường cắt hai điểm (x = ±1 và x = ±2), nên f(x) = x² không one-to-one. Chỉ khi thu hẹp miền xác định về x ≥ 0 (bỏ nhánh trái) thì mỗi đường ngang mới cắt đúng một lần và hàm mới là one-to-one.
>
> \- Mình đã hiểu: để bác bỏ one-to-one chỉ cần MỘT đường ngang cắt đồ thị từ 2 điểm trở lên; còn để khẳng định one-to-one thì phải đúng với MỌI đường ngang, nên thử vài đường chỉ là trực quan, không thay được chứng minh (ví dụ dùng f(x1) = f(x2) ⇒ x1 = x2).
>
> \- Hình vẽ bên cạnh: parabol bị đường ngang cắt hai điểm.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm vững bản chất của hàm đơn ánh (one-to-one), phân biệt rõ ràng giữa vertical line test và horizontal line test, cũng như hiểu sâu về việc thu hẹp miền xác định.
>
> **🟡 Minor issues**
>
> **1.** *"mỗi đường ngang mới cắt đúng một lần"*
>
> Theo horizontal line test, đường nằm ngang cắt đồ thị 'tối đa một lần' (at most once). Với các đường nằm ngang phía dưới trục hoành (y < 0), chúng không cắt đồ thị điểm nào, do đó diễn đạt 'cắt tối đa một lần' sẽ chuẩn xác hơn 'cắt đúng một lần'.
>
>
> **✓ Strengths**
> - Nắm rất chuẩn bản chất hàm one-to-one và lý do tại sao f(x) = x² không có hàm nghịch đảo trên toàn miền xác định.
> - Phân biệt chính xác mục đích của vertical line test (kiểm tra hàm số) và horizontal line test (kiểm tra đơn ánh).
> - Hiểu rõ tư duy chứng minh: chỉ cần một đường ngang cắt tại từ hai điểm trở lên để phản biện, nhưng để khẳng định cần thỏa mãn với mọi đường ngang hoặc chứng minh bằng đại số.
>
> **💡 Deeper notes**
> - Dạng mệnh đề phản đảo f(x₁) = f(x₂) ⇒ x₁ = x₂ là công cụ chuẩn và tiện lợi nhất khi làm bài toán chứng minh đại số hàm đơn ánh.

**🔗 See also:** [Graph của function là tập các điểm (x, y)](./11_review_of_functions.md#node-sil8bxl)

<br>

