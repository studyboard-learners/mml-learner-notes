# 2.1 Systems of Linear Equations

📊 **Progress:** `4` Notes | `4` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Dạng tổng quát và ví dụ vô nghiệm](#node-atn9br6) |
| 2 | [Nghiệm duy nhất và nghiệm tự do](#node-e8p1lrd) |
| 3 | [Nhìn hình học: nghiệm là giao của các đường](#node-wz4kfb1) |

---

<a id="node-wbf03fp"></a>

> [!NOTE]
> Hôm nay đọc mục 2.1 của MML: hệ phương trình tuyến tính là gì, ba ví dụ có 0, 1 và vô số nghiệm, rồi cách nhìn hình học bằng giao của các đường thẳng. Mình thấy nó khá gần với những gì đã học về function và graph.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt chính xác các điểm cốt lõi của mục 2.1 (khái niệm hệ phương trình tuyến tính, 3 trường hợp nghiệm và trực quan hình học cơ bản).
>
> **✓ Strengths**
> - Nắm rõ 3 trường hợp nghiệm của hệ phương trình tuyến tính: vô nghiệm, nghiệm duy nhất và vô số nghiệm.
> - Liên hệ tốt góc nhìn đại số với trực quan hình học và kiến thức nền tảng đã học.
>
> **💡 Deeper notes**
> - Góc nhìn 'giao của các đường thẳng' áp dụng trực tiếp cho hệ 2 ẩn trong không gian 2D; khi mở rộng lên n ẩn (n > 2), mỗi phương trình đại diện cho một siêu phẳng (hyperplane) trong không gian n chiều.

<br>

<a id="node-atn9br6"></a>

## Dạng tổng quát và ví dụ vô nghiệm

<p align="center"><kbd><img src="assets/feka1ymy7vc.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách mở đầu bằng bài toán nhà máy, có n sản phẩm và m loại nguyên liệu.
>
> \- aij là số đơn vị nguyên liệu Ri cần để làm một đơn vị sản phẩm Nj, còn bi là lượng nguyên liệu Ri đang có.
>
> \- Nếu làm xj đơn vị mỗi sản phẩm thì tổng nguyên liệu Ri dùng hết là ai1x1 + ... + ainxn, và phải bằng bi. Có m nguyên liệu thì có m phương trình như vậy, ghép lại thành hệ (2.3).
>
> \- x1, ..., xn là các ẩn (unknowns). Mỗi bộ n số (x1, ..., xn) thoả mãn cả m phương trình cùng lúc gọi là một solution.
>
> \- Ví dụ 2.2 đầu tiên: cộng phương trình (1) và (2) ra 2x1 + 3x3 = 5, mà phương trình (3) lại nói 2x1 + 3x3 = 1. Hai điều này mâu thuẫn nên hệ vô nghiệm.
>
> Ví dụ mình tự nghĩ: một quán làm bánh cần 2 trứng cho bánh A, 1 trứng cho bánh B, mà chỉ có 5 trứng và còn đòi 'đúng 7 trứng' thì không có cách nào.
>
> Mình chưa chắc: vô nghiệm nghĩa là 'không có kế hoạch sản xuất nào dùng hết nguyên liệu', chứ không phải là bài toán sai, đúng không?
>
> Bổ sung (bài 2.2): cả hệ m phương trình n ẩn có thể viết gọn thành một phép nhân ma trận, với ma trận hệ số cỡ m×n nhân vector ẩn cỡ n×1 bằng vector vế phải.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm chắc cả ý nghĩa thực tế lẫn biểu diễn toán học của hệ phương trình tuyến tính và ví dụ vô nghiệm.
>
> **✓ Strengths**
> - Diễn giải trực quan và chính xác ý nghĩa các chỉ số $a_{ij}$, ẩn $x_j$ và vế phải $b_i$ từ mô hình sản xuất.
> - Hiểu chuẩn xác cơ chế vô nghiệm qua việc cộng đại số hai phương trình để chỉ ra mâu thuẫn trong Ví dụ 2.2.
> - Phần tự vấn về ý nghĩa của 'vô nghiệm' rất chính xác: về mặt toán học và thực tế, vô nghiệm nghĩa là không tồn tại bộ giá trị nào đồng thời thỏa mãn các điều kiện đặt ra, hoàn toàn không phải bài toán bị sai.
>
> **💡 Deeper notes**
> - Trong mô hình thực tế, số lượng sản phẩm thường cần điều kiện không âm ($x_j \ge 0$), nhưng về mặt đại số tuyến tính tổng quát, nghiệm $(x_1, \dots, x_n)$ được xét trên toàn bộ không gian $\mathbb{R}^n$ (có thể nhận giá trị âm).

**🔗 See also:** [Điều kiện để nhân hai ma trận](./22_matrices.md#node-kl0zh9u)

<br>

<a id="node-e8p1lrd"></a>

## Nghiệm duy nhất và nghiệm tự do

<p align="center"><kbd><img src="assets/vu51ta2lo2.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hai ví dụ còn lại cho thấy một hệ có thể có đúng một nghiệm hoặc vô số nghiệm.
>
> \- Ví dụ (2.5): từ (1) và (3) trừ nhau ra x1 = 1, rồi (1)+(2) cho x3 = 1, và (3) cho x2 = 1. Vậy (1, 1, 1) là nghiệm duy nhất, và mình nên thế vào để kiểm tra.
>
> \- Ví dụ (2.6): (1)+(2) chính là (3), nên phương trình (3) thừa (redundancy) và bỏ đi được. Khi đó còn 2 phương trình cho 3 ẩn, nên phải chọn x3 = a làm free variable, và x1, x2 tính theo a.
>
> \- Vì a là số thực bất kỳ nên có vô số nghiệm.
>
> Mình rút ra: số phương trình bằng số ẩn chưa đủ để chắc chắn có đúng một nghiệm. Hệ chỉ có nghiệm duy nhất khi các phương trình độc lập tuyến tính (ma trận hệ số khả nghịch, định thức ≠ 0); nếu chúng phụ thuộc nhau thì có thể vô số nghiệm, còn nếu mâu thuẫn thì vô nghiệm. Ví dụ (2.5) có 3 phương trình độc lập, 3 ẩn nên ra (1, 1, 1).
>
> Ví dụ tự nghĩ: x + y = 2 và x - y = 0 cho ngay x = y = 1, cũng là 2 phương trình, 2 ẩn.
>
> Giờ mình hiểu (2.6) cũng 3 phương trình 3 ẩn mà khác (2.5) vì phương trình (3) là tổ hợp của (1) và (2), nên chỉ có 2 phương trình thực sự độc lập (hạng bằng 2 &lt; 3 ẩn), dẫn đến vô số nghiệm.
>
> Bổ sung (bài 2.3): nghiệm tự do chính là các biến không có pivot trong row-echelon form, và nghiệm tổng quát = một nghiệm riêng (particular solution) cộng tổ hợp các nghiệm của 𝐀𝐱 = 0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm vững cách giải hệ phương trình cũng như bản chất đại số tuyến tính về tính độc lập tuyến tính, hạng ma trận và số lượng nghiệm.
>
> **✓ Strengths**
> - Giải thích chính xác các bước giải và rút ra nghiệm duy nhất của hệ phương trình (2.5).
> - Kết nối rất tốt bài toán giải hệ đại số với bản chất hình học/đại số tuyến tính nâng cao (hạng của ma trận, biến tự do, tính độc lập tuyến tính, định thức khác 0).
> - Tự đưa ra ví dụ trực quan 2x2 để củng cố mô hình tư duy của bản thân.
>
> **💡 Deeper notes**
> - Điều kiện ma trận vuông khả nghịch (det khác 0) chỉ áp dụng khi số phương trình đúng bằng số ẩn; đối với hệ tổng quát m phương trình n ẩn, điều kiện nghiệm duy nhất yêu cầu hạng của ma trận hệ số bằng số ẩn n (rank(A) = rank(A|b) = n).

<br>

<a id="node-wz4kfb1"></a>

## Nhìn hình học: nghiệm là giao của các đường

<p align="center"><kbd><img src="assets/0p7bgpq39hja.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/gkjbho41gs.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách tổng kết rằng hệ thực luôn có hoặc không, hoặc đúng một, hoặc vô số nghiệm, không có trường hợp 'đúng hai nghiệm'.
>
> \- Với hai ẩn x1, x2, mỗi phương trình là một đường thẳng trên mặt phẳng x1x2. Nghiệm phải thoả mọi phương trình cùng lúc nên là giao của các đường.
>
> \- Giao có thể là một điểm, cả một đường (hai phương trình cùng một đường), hoặc rỗng (hai đường song song).
>
> \- Với ba ẩn, mỗi phương trình là một mặt phẳng trong không gian 3 chiều, giao có thể là mặt phẳng, đường, điểm hoặc rỗng.
>
> \- Hình 2.3: hai đường 2x1 - 4x2 = 1 và 4x1 + 4x2 = 5 cắt nhau tại điểm (1, 1/4).
>
> Liên hệ: mỗi đường thẳng giống graph của một function bậc nhất, nên giải hệ là tìm điểm chung của hai graph.
>
> Sách còn nói linear regression (Chương 9) giải một phiên bản của Ví dụ 2.1 khi hệ không giải được. Mình chưa hiểu 'không giải được' mà vẫn 'giải' nghĩa là gì, chắc là tìm nghiệm gần đúng.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, nắm bắt chính xác bản chất hình học của hệ phương trình tuyến tính và số lượng nghiệm. Trực giác về hồi quy tuyến tính như một phương pháp tìm nghiệm gần đúng cũng hoàn toàn chuẩn xác.
>
> **🟡 Minor issues**
>
> **1.** *"mỗi đường thẳng giống graph của một function bậc nhất"*
>
> Về mặt hình học, hầu hết các đường thẳng đều là đồ thị của hàm bậc nhất x2 = f(x1), tuy nhiên vẫn có ngoại lệ là đường thẳng thẳng đứng (dạng x1 = c) không phải là đồ thị hàm số theo x1.
>
>
> **✓ Strengths**
> - Hiểu đúng và nêu bật được tính chất cốt lõi: hệ tuyến tính thực chỉ có thể có 0, 1 hoặc vô số nghiệm.
> - Hình dung hình học rất tốt khi chuyển giao giữa không gian 2 chiều (giao các đường thẳng) và 3 chiều (giao các mặt phẳng).
> - Trực giác nhạy bén khi phán đoán rằng hồi quy tuyến tính giải hệ 'không giải được' bằng cách tìm nghiệm xấp xỉ/gần đúng.
>
> **💡 Deeper notes**
> - Về thắc mắc hồi quy tuyến tính: Khi một hệ có nhiều phương trình hơn số ẩn (overdetermined) và các đường/mặt phẳng không đồng quy (hệ vô nghiệm), ta không thể tìm được nghiệm chính xác. Hồi quy tuyến tính (least squares) sẽ tìm một điểm sao cho tổng bình phương khoảng cách sai số đến các phương trình là nhỏ nhất.

**🔗 See also:** [Minus-1 trick và ý tưởng tìm nghịch đảo](./23_solving_systems_of_linear_equations.md#node-eay8wa7)

<br>

