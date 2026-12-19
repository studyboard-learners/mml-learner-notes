# 1.2 Basic Classes of Functions

📊 **Progress:** `6` Notes | `6` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Slope và dạng slope-intercept](#node-78ytvjt) |
| 2 | [Point-slope, standard form và đường thẳng đứng](#node-df7gnyo) |
| 3 | [Polynomial, degree và power function](#node-fnv1i2z) |
| 4 | [End behavior và quadratic formula](#node-2mcuyhu) |
| 5 | [Ví dụ 1.15: doanh thu là quadratic, đỉnh ở p = 12.5](#node-w3zw7t2) |

---

<a id="node-448we89"></a>

> [!NOTE]
> Hôm nay học các lớp hàm cơ bản: linear (slope), polynomial, quadratic formula, end behavior và mô hình doanh thu. Phần slope nhìn quen vì giống ý tưởng đạo hàm sau này, còn end behavior thì cần nhớ kỹ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> Ghi chú tóm tắt tốt nội dung buổi học và thể hiện liên tưởng trực giác chính xác giữa hệ số góc (slope) và đạo hàm.
>
> **✓ Strengths**
> - Nhận diện đúng mối liên hệ trực giác giữa hệ số góc của đường thẳng và khái niệm đạo hàm (tốc độ thay đổi tức thời) trong giải tích.
>
> **💡 Deeper notes**
> - Đối với hàm tuyến tính, hệ số góc (slope) là một hằng số cố định, trong khi với hàm phi tuyến (như đa thức bậc 2 trở lên), hệ số góc thay đổi tại mỗi điểm và được biểu diễn chính xác qua đạo hàm f'(x).

<br>

<a id="node-78ytvjt"></a>

## Slope và dạng slope-intercept

<p align="center"><kbd><img src="assets/wg7qdjy0hg.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: slope m = (y2 − y1)/(x2 − x1) = Δy/Δx, đo độ dốc và hướng của đường thẳng. Với f(x) = ax + b thì sách tính hai điểm (0, b) và (1, a + b) ra slope đúng bằng a, nên b là y-intercept. Ví dụ tự nghĩ: f(x) = 2x + 1 thì x tăng 1 đơn vị, y tăng 2. Mình thấy slope này giống Delta của tỉ số thay đổi, chắc sau này thành đạo hàm.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất toán học của hệ số góc, tự lấy ví dụ minh họa chính xác và có trực giác liên hệ rất tốt với khái niệm đạo hàm sau này.
>
> **✓ Strengths**
> - Hiểu rõ cách dẫn xuất hệ số góc a thông qua hai điểm đặc biệt (0, b) và (1, a + b).
> - Tự đưa ra ví dụ cụ thể f(x) = 2x + 1 để minh họa trực quan cho tốc độ biến thiên Δy/Δx.
> - Liên hệ trực giác chính xác giữa tỉ số biến thiên trung bình và nền tảng của đạo hàm.
>
> **💡 Deeper notes**
> - Về mặt logic suy luận, b là tung độ gốc (y-intercept) vì f(0) = b (giao điểm với trục tung), chứ không phải do hệ số góc bằng a suy ra.

<br>

<a id="node-df7gnyo"></a>

## Point-slope, standard form và đường thẳng đứng

<p align="center"><kbd><img src="assets/e4dqwckj6ad.png" width="80%"></kbd></p>

> [!NOTE]
> Có 3 dạng: point-slope y − y1 = m(x − x1), slope-intercept y = mx + b, và standard form ax + by = c. Đường thẳng đứng x = k không phải graph của function (vertical line test) nên chỉ viết được bằng standard form. Ví dụ 1.12: qua (11, −4) và (−4, 5) thì m = 9/(−15) = −3/5.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất vững và tổng hợp chính xác 3 dạng phương trình đường thẳng cùng lý do đường thẳng đứng cần dùng dạng tổng quát (standard form). Phép tính độ dốc trong ví dụ cũng hoàn toàn chính xác.
>
> **✓ Strengths**
> - Nắm đúng 3 dạng biểu diễn đường thẳng cơ bản và giải thích chuẩn xác lý do đường thẳng đứng x = k không thể biểu diễn dưới dạng slope-intercept hay point-slope.
> - Tính toán hệ số góc m từ hai điểm đã cho rất chính xác và rút gọn phân số đúng.
>
> **💡 Deeper notes**
> - Trong dạng standard form ax + by = c, cần lưu ý điều kiện a và b không đồng thời bằng 0 (not both zero, tức a^2 + b^2 ≠ 0); đối với đường thẳng đứng x = k thì b = 0 và a ≠ 0.

<br>

<a id="node-fnv1i2z"></a>

## Polynomial, degree và power function

<p align="center"><kbd><img src="assets/kp8nw389uxi.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: polynomial f(x) = an xⁿ + ... + a1 x + a0 với an ≠ 0, n gọi là degree. Mình nghĩ power function f(x) = a xⁿ chỉ là polynomial khi n là số nguyên không âm. Nếu n âm hoặc phân số thì không phải, ví dụ x ¹ hay x^1/2. Với n nguyên, n chẵn thì even function, n lẻ thì odd function vì f(−x) = −f(x). Ví dụ x² là even, x³ là odd.
>
>
>
> Sửa lại: f(x) = x³ + 1 không phải odd function, vì f(−x) = −x³ + 1 ≠ −f(x). Nó cũng không phải even, nên là không chẵn không lẻ. Hằng số a0 là số hạng bậc chẵn (x^0), nên trộn với số hạng bậc lẻ thì mất tính chẵn lẻ.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất chắc bản chất mối quan hệ giữa hàm lũy thừa và đa thức, cũng như quy tắc xét tính chẵn lẻ của hàm số.
>
> **🟡 Minor issues**
>
> **1.** *"ví dụ x ¹ hay x^1/2"*
>
> Có lỗi gõ (typo) ở ký hiệu 'x ¹', ngữ cảnh cho thấy bạn đang muốn lấy ví dụ về số mũ âm (chẳng hạn x⁻¹).
>
>
> **✓ Strengths**
> - Phân biệt chính xác điều kiện để hàm lũy thừa là đa thức (số mũ phải là số nguyên không âm).
> - Hiểu đúng và giải thích rõ ràng tại sao hàm f(x) = x³ + 1 không chẵn không lẻ khi kết hợp giữa số hạng bậc lẻ và hằng số (bậc chẵn).
>
> **💡 Deeper notes**
> - Khi xét tính chẵn/lẻ với số mũ âm (ví dụ x⁻¹, x⁻²), tập xác định bị khuyết điểm 0 (D = R \ {0}) nhưng vẫn đối xứng qua gốc tọa độ nên tính chẵn/lẻ vẫn được bảo toàn trên tập xác định.

<br>

<a id="node-2mcuyhu"></a>

## End behavior và quadratic formula

<p align="center"><kbd><img src="assets/phfnbkeanpg.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: end behavior do leading term quyết định. Quadratic a x² + bx + c có a &gt; 0 thì mở lên, f(x) → ∞ khi x → ±∞. Cubic a &gt; 0 thì f → ∞ khi x → ∞ và f → −∞ khi x → −∞. Zeros của quadratic dùng x = (−b ± √(b² − 4ac))/2a, discriminant &lt; 0 thì không có nghiệm thực. Ví dụ x² + 1 = 0 vô nghiệm thực.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> Ghi chú rất chính xác và liên hệ tốt giữa dạng đồ thị hàm số (end behavior) với công thức nghiệm và biệt thức của phương trình bậc hai.
>
> **✓ Strengths**
> - Hiểu đúng và diễn giải chuẩn xác cách xác định dáng điệu vô cùng (end behavior) dựa vào hệ số bậc cao nhất cho cả hàm bậc hai và bậc ba.
> - Nắm vững công thức nghiệm bậc hai và ý nghĩa hình học/đại số của biệt thức (discriminant) khi nhỏ hơn 0.
>
> **💡 Deeper notes**
> - Đối với phương trình bậc hai ax² + bx + c = 0, cần lưu ý điều kiện tiên quyết a ≠ 0 để phương trình thực sự là bậc hai trước khi áp dụng công thức nghiệm.

<br>

<a id="node-w3zw7t2"></a>

## Ví dụ 1.15: doanh thu là quadratic, đỉnh ở p = 12.5

<p align="center"><kbd><img src="assets/f0q2xw5ezk6.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/3dfpoxtia5p.png" width="80%"></kbd></p>

> [!NOTE]
> R(p) = p⋅n = −1.04p² + 26p, a &lt; 0 nên parabola mở xuống. Zeros p = 0 và p = 25, parabola đối xứng nên đỉnh nằm giữa ở p = 12.5. Chỗ này giống bài tối ưu hàm bậc hai, mình đoán sau này dùng đạo hàm = 0 để tìm cực đại, giống tìm điểm tối ưu của loss trong ML.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác tính chất đối xứng của hàm bậc hai để tìm đỉnh và có liên hệ thực tế tốt với giải tích cũng như tối ưu hóa trong Machine Learning.
>
> **✓ Strengths**
> - Xác định chính xác đỉnh của parabol mở xuống dựa vào tính chất đối xứng qua trung điểm của hai nghiệm.
> - Liên hệ trực giác tốt giữa bài toán tìm cực trị hình học với phương pháp giải tích (đạo hàm bằng 0) và tối ưu hóa trong học máy.
>
> **💡 Deeper notes**
> - Trong Machine Learning, hàm loss thường được tối thiểu hóa (minimization) thay vì tối đa hóa (maximization) như doanh thu, dù bản chất toán học về việc tìm điểm dừng (critical points) bằng đạo hàm là tương đồng.

<br>

