# 1.1 Review of Functions

📊 **Progress:** `4` Notes | `4` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Function là gì: relation đặc biệt](#node-w708qia) |
| 2 | [Domain, range và ký hiệu y = f(x)](#node-xuhugy2) |
| 3 | [Graph của function là tập các điểm (x, y)](#node-sil8bxl) |

---

<a id="node-meazy4x"></a>

> [!NOTE]
> Hôm nay mình đọc lại định nghĩa function, domain, range và cách vẽ graph từ các điểm (x, y). Phần này khá quen, nhưng đọc kỹ thì thấy mình chưa bao giờ phân biệt chặt input và output.

<br>

<a id="node-w708qia"></a>

## Function là gì: relation đặc biệt

<p align="center"><kbd><img src="assets/63p1u7wx4qf.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: function là một quy tắc nối mỗi phần tử của tập input với đúng MỘT phần tử của tập output.
>
> \- Relation thì rộng hơn, chỉ cần có các cặp (x, y). Function là trường hợp đặc biệt: không được có một x mà ra hai y.
>
> \- Vì sao cần chặt vậy? Vì biết input là biết chắc output, nên mới nói 'output là hàm của input'.
>
> \- Ví dụ: diện tích hình vuông A = a² theo cạnh a, hoặc tiền gửi thư theo cân nặng của gói hàng.
>
> \- Sửa lại: mỗi input chỉ có một output, nhưng hai input khác nhau vẫn có thể ra cùng một output (many-to-one). Ví dụ f(x) = x² có f(2) = 4 và f(-2) = 4, hay hai gói hàng nặng khác nhau nhưng cùng khung cân thì cùng tiền cước. Chỉ khi "output nào cũng đến từ đúng một input" thì mới là hàm đơn ánh (injective), đó là trường hợp riêng chứ không phải mọi hàm.
>
> \- Chưa chắc: khi viết chính thức thì domain, codomain và range khác nhau chỗ nào (range là tập các output thực sự nhận được, nằm trong codomain), và nó nối với 'model' trong ML ra sao (có phải model là một hàm f(x) từ đặc trưng x sang dự đoán y không).

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú thể hiện khả năng hiểu sâu và chính xác định nghĩa hàm số từ quan hệ, đồng thời liên hệ mở rộng rất tốt về tính đơn ánh và mô hình học máy.
>
> **✓ Strengths**
> - Nắm chuẩn định nghĩa cốt lõi: mỗi phần tử của tập input tương ứng với đúng một phần tử của tập output.
> - Hiểu rõ bản chất quan hệ nhiều-một (many-to-one) vẫn là hàm số, và phân biệt chính xác nó với tính đơn ánh (injective).
>
> **💡 Deeper notes**
> - Về băn khoăn domain, codomain và range: Domain (tập xác định) là toàn bộ tập input $A$; Codomain (tập đích) là toàn bộ tập $B$ mà hàm hướng đến; còn Range (tập giá trị/ảnh) là tập hợp con của $B$ gồm các phần tử thực sự có ít nhất một $x$ ánh xạ tới.
> - Về liên hệ với ML: Đúng như bạn phỏng đoán, một mô hình ML (dự đoán/phân loại) chính xác là một hàm toán học $f: 	ext{Feature Space} 	o 	ext{Target Space}$ gán mỗi vector đặc trưng $x$ với duy nhất một kết quả dự đoán $\hat{y}$.

**🔗 See also:** [Matrix, phép cộng và phép nhân *(Mathematics for Machine Learning)*](../mathematics_for_machine_learning/22_matrices.md#node-f676v16) · [Inverse function: hàm 'undo' hàm gốc](./14_inverse_functions.md#node-ehcdn9v)

<br>

<a id="node-xuhugy2"></a>

## Domain, range và ký hiệu y = f(x)

<p align="center"><kbd><img src="assets/lhpm3jf38tl.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: một function gồm ba thứ là tập input (domain), tập output (range) và quy tắc gán.
>
> \- Ví dụ của sách: domain là mọi số thực, quy tắc là bình phương. Input x = 3 ra 3² = 9.
>
> \- Range chỉ là các số không âm, vì không có số thực nào bình phương lên mà âm. Vậy range không nhất thiết là cả tập số thực.
>
> \- Ký hiệu: x là independent variable, y là dependent variable vì y phụ thuộc x. Viết y = f(x), đọc là 'y bằng f của x'. Với hàm bình phương thì f(x) = x².
>
> \- Mình tự nghĩ ví dụ: g(x) = x + 1 với domain ℝ thì range cũng là ℝ, còn f(x) = x² thì không.
>
> \- Chưa chắc: khi bài chỉ cho công thức mà không nói domain thì phải tự tìm domain thế nào, mình sẽ đọc tiếp.
>
> Bổ sung (bài 1.3): sin và cos là function có domain là mọi góc, còn tan có domain phải bỏ các góc làm cosθ = 0, vì khi đó x = 0 và y/x không xác định.
>
> Bổ sung (bài 1.4): khi có inverse thì domain và range đổi chỗ cho nhau: domain của f ¹ là range của f, và range của f ¹ là domain của f.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và diễn giải chính xác các khái niệm cốt lõi về hàm số, domain, range và biến phụ thuộc/độc lập, đồng thời tự lấy được ví dụ so sánh tốt. Cần lưu ý bổ sung điều kiện then chốt của quy tắc gán: mỗi input chỉ được gán với duy nhất một output.
>
> **🟡 Minor issues**
>
> **1.** *"quy tắc gán"*
>
> Định nghĩa hàm số đòi hỏi quy tắc gán phải gán mỗi phần tử đầu vào với 'duy nhất một' đầu ra ('exactly one output'). Việc thiếu tính chất duy nhất này sẽ dễ gây nhầm lẫn hàm số với một quan hệ thông thường (relation).
>
>
> **✓ Strengths**
> - Tóm tắt ngắn gọn, chính xác các khái niệm domain, range, biến độc lập và biến phụ thuộc từ tài liệu.
> - Tự đưa ra ví dụ so sánh giữa hàm bậc nhất và hàm bình phương để làm rõ việc range không nhất thiết phải là toàn bộ tập số thực.
>
> **💡 Deeper notes**
> - Đối với thắc mắc của bạn: khi một hàm số chỉ cho công thức mà không ghi rõ domain, thông thường ta ngầm hiểu đó là 'miền xác định tự nhiên' (natural domain) — tức là tập hợp tất cả các giá trị thực của x sao cho biểu thức f(x) có nghĩa và trả về số thực (ví dụ mẫu số khác 0, biểu thức trong căn bậc hai không âm).
> - Trong toán học hình thức, người ta đôi khi phân biệt giữa 'codomain' (tập đích chứa các giá trị tiềm năng) và 'range' (tập giá trị thực tế đạt được).

<br>

<a id="node-sil8bxl"></a>

## Graph của function là tập các điểm (x, y)

<p align="center"><kbd><img src="assets/5o8kqzbsh2a.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/yd7kc2cgnr9.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: có thể 'nhìn' một function bằng cách vẽ các điểm (x, y) với y = f(x) trên mặt phẳng toạ độ. Tập tất cả các điểm đó là graph.
>
> \- Ví dụ của sách: domain D = {1, 2, 3}, quy tắc f(x) = 3 − x. Ta được các điểm (1, 2), (2, 1), (3, 0).
>
> \- Vì domain chỉ có 3 phần tử nên graph chỉ có 3 điểm rời nhau, không phải một đường liền.
>
> \- Vì sao quan trọng: nhìn graph thấy ngay hình dạng, xu hướng của hàm mà bảng số khó cho thấy.
>
> \- Mình vẽ lại 3 điểm này bên cạnh, thấy chúng nằm trên một đường thẳng đi xuống.
>
> \- Liên hệ ML: 'model' cũng là một function, và sau này vẽ loss theo tham số cũng là vẽ graph như vậy.
>
> \- Chưa chắc: khi domain là cả ℝ thì nối các điểm lại có luôn đúng không.
>
> Bổ sung (bài 1.2): graph của linear function f(x) = ax + b là một đường thẳng có slope a và cắt trục y tại (0, b); còn đường thẳng đứng thì không phải graph của function nào.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm vững bản chất của đồ thị hàm số và phân biệt rõ ràng giữa tập xác định rời rạc với đường nét liền.
>
> **✓ Strengths**
> - Hiểu chính xác định nghĩa đồ thị hàm số là tập hợp tất cả các điểm (x, y) thỏa mãn y = f(x).
> - Phân biệt đúng đắn việc miền xác định rời rạc D = {1, 2, 3} sẽ cho đồ thị là các điểm rời rạc chứ không phải đường nối liền.
> - Tự tính toán chính xác tọa độ các điểm tương ứng và có liên hệ thực tế tốt với Machine Learning.
>
> **💡 Deeper notes**
> - Về thắc mắc khi tập xác định là ℝ: Chỉ khi hàm số có tính chất liên tục thì đồ thị mới là một đường liền nét; nếu hàm số bị gián đoạn hoặc đứt gãy, việc tùy tiện nối các điểm rời rạc lại với nhau sẽ không chính xác.

**🔗 See also:** [Radian: đo góc bằng độ dài cung](./13_trigonometric_functions.md#node-b7lopl6) · [Frequency, relative và cumulative relative frequency *(Introductory Statistics)*](../introductory_statistics/13_frequency_frequency_tables_and_levels_of_measurement.md#node-guqb2xc) · [One-to-one và horizontal line test](./14_inverse_functions.md#node-wsvtltf)

<br>

