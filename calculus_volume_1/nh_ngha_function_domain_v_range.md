# Định nghĩa function: domain và range

📊 **Progress:** `5` Notes | `6` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [1.1 Review of Functions](#node-lz9g01g) |
| 2 | [Natural domain và interval notation](#node-t17545m) |
| 3 | [Piecewise function và ví dụ 1.1](#node-rztc9vj) |
| 4 | [Zeros, y-intercept và vertical line test](#node-u3inlr2) |
| 5 | [Tìm range bằng cách giải ngược x](#node-eu5f8mp) |

---

<a id="node-ulin5p1"></a>

> [!NOTE]
> Hiểu thế này: function f gồm tập input (domain), tập output (range) và một quy tắc gán mỗi input cho đúng một output. Ví dụ f(x) = x^² với domain là mọi số thực thì f(3) = 9, và vì không có số thực nào bình phương ra số âm nên range là các số không âm. Vậy hai input khác nhau được phép cho cùng một output (f(2) = f(-2) = 4), miễn là mỗi input chỉ có một output.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> The note accurately captures the core definition of a function, including the single-output requirement and the many-to-one property. The only minor technical distinction to note is between a function's codomain (target set) and its range (image).
>
> **🟡 Minor issues**
>
> **1.** *"function f gồm tập input (domain), tập output (range)"*
>
> Strictly speaking, formal mathematics distinguishes between the 'codomain' (the target set in which outputs are specified to land) and the 'range' or 'image' (the subset of actual values achieved by applying f to elements in the domain).
>
>
> **✓ Strengths**
> - Correctly states the fundamental defining property of a function: each input must map to exactly one output.
> - Provides a clear and accurate example illustrating that distinct inputs can share the same output (many-to-one mapping).
>
> **💡 Deeper notes**
> - A function is typically specified as f: X -> Y, where X is the domain and Y is the codomain; the range f(X) is equal to Y only when the function is surjective (onto).

<br>

<a id="node-lz9g01g"></a>

## 1.1 Review of Functions

<p align="center"><kbd><img src="assets/y4p9ld0s8fc.png" width="80%"></kbd></p>

<br>

<a id="node-t17545m"></a>

### Natural domain và interval notation

<p align="center"><kbd><img src="assets/qst3q2i7co.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đề không cho domain thì lấy natural domain: mọi x để f(x) ra số thực. Ví dụ √x chỉ có nghĩa khi x ≥ 0 nên domain là \[0, ∞). Mình nhớ ngoặc tròn là không lấy đầu mút, ngoặc vuông là lấy: (1, 5) khác \[1, 5\]. Còn ∞ thì không phải số thực, chỉ là ký hiệu, nên luôn đi với ngoặc tròn. Với 1/x thì domain là {x | x ≠ 0}, tức là bỏ mỗi điểm 0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures the concept of natural domain and demonstrates a solid understanding of interval and set-builder notation conventions.
>
> **✓ Strengths**
> - Correctly defines the natural domain as the set of all real inputs for which the output is a real number.
> - Accurately explains the distinction between open and closed interval notations (parentheses vs. brackets).
> - Provides a correct mathematical justification for why infinity always takes a round parenthesis.
> - Successfully applies the concept to an unmentioned example (1/x) using set-builder notation.
>
> **💡 Deeper notes**
> - In set-builder notation, it is standard practice to explicitly specify the domain of discourse for x, such as {x ∈ ℝ | x ≠ 0}, rather than just {x | x ≠ 0}, when the universal set is not already assumed to be ℝ.

<br>

<a id="node-rztc9vj"></a>

### Piecewise function và ví dụ 1.1

<p align="center"><kbd><img src="assets/8hplffr3yv.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hàm chia khúc thì xem input rơi vào khúc nào rồi dùng công thức khúc đó. Với f(x) = 3x + 1 nếu x ≥ 2 và f(x) = x^² nếu x &lt; 2, ta có f(5) = 16 và f(-1) = 1. Ở ví dụ 1.1 f(a + h) phải thay cả (a + h) vào chỗ x rồi khai triển, f(a + h) = 3a^² + 6ah + 3h^² + 2a + 2h - 1. Mình thấy f(a + h) khác f(a) + f(h), vì f(a) + f(h) sẽ có thêm -1 lần thứ hai và không có số hạng 6ah.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The student demonstrates an excellent grasp of function evaluation, correctly expanding f(a + h) and recognizing the common misconception that f(a + h) equals f(a) + f(h).
>
> **✓ Strengths**
> - Accurately evaluates and expands f(a + h) for the quadratic function.
> - Correctly notes that f(a + h) does not distribute as f(a) + f(h), identifying both the missing cross-term 6ah and the double subtraction of 1.
>
> **💡 Deeper notes**
> - The expression f(a + h) is a key building block for computing the difference quotient [f(a + h) - f(a)] / h in calculus.

<br>

<a id="node-u3inlr2"></a>

### Zeros, y-intercept và vertical line test

<p align="center"><kbd><img src="assets/satqj46ftno.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/94ld1oa2awj.png" width="80%"></kbd></p>

> [!NOTE]
> Zeros là các x để f(x) = 0, tức chỗ đồ thị cắt trục x. Ví dụ f(x) = -4x + 2 có zero tại x = 1/2 và y-intercept là (0, 2). Vertical line test: mọi đường thẳng đứng cắt đồ thị nhiều nhất một lần thì mới là function. Sửa lại: trước mình nghĩ hàm nào cũng có ít nhất một zero, nhưng không đúng. Đồ thị có thể không bao giờ cắt trục x, ví dụ f(x) = x^2 + ¹, f(x) = e^ξ hay hàm hằng f(x) = ² đều không có zero. Hàm bậc nhất f(x) = -4x + 2 có zero chỉ vì nó là đường thẳng nghiêng, còn đường nằm ngang y = c với c ≠ 0 thì không cắt trục x.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures the definitions of zeros, y-intercepts, and the vertical line test, while successfully resolving a previous misconception with valid examples.
>
> **✓ Strengths**
> - Correctly defined zeros as the input values where f(x) = 0 and accurately calculated both the zero and y-intercept for a linear function.
> - Correctly understood and applied the vertical line test criterion.
> - Effectively dismantled the misconception that all functions must have a zero by providing valid counterexamples such as f(x) = x^2 + 1, exponential functions, and nonzero constant functions.
>
> **💡 Deeper notes**
> - A function can have at most one y-intercept because x = 0 can map to at most one output value, but it can have zero, one, or multiple x-intercepts (zeros).

**🔗 See also:** [Tìm range bằng cách giải ngược x](#node-eu5f8mp)

<br>

<a id="node-eu5f8mp"></a>

### Tìm range bằng cách giải ngược x

<p align="center"><kbd><img src="assets/mbm8lh36hoq.png" width="80%"></kbd></p>

> [!NOTE]
> Ở ví dụ 1.2, để chứng minh range của f(x) = (x - 4)^² + 5 là y ≥ 5, sách đặt f(x) = y rồi giải ngược ra x = 4 ± √(y - 5). Vì y ≥ 5 nên căn có nghĩa, tức mỗi y trong tập đó đều có x tương ứng. Với 3/(x - 2) thì domain bỏ x = 2 và range bỏ y = 0. Mình thấy cách này giống giải hệ ngược: cho y, tìm x, như giải Axbold
>
> = 𝐛 để xem 𝐛 có nằm trong image không.
>
> Bổ sung (bài 1.2): với quadratic f(x) = a x² + bx + c, dấu của a cho biết parabola mở lên hay xuống, nên range có cận dưới (a &gt; 0) hoặc cận trên (a &lt; 0) tại đỉnh.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> The note accurately captures how to verify the range of a function by solving for the preimage, and draws an insightful analogy to determining if a vector lies in the image of a linear map.
>
> **🟡 Minor issues**
>
> **1.** *"(x - 4)^²"*
>
> Minor typographical redundancy combining both the caret notation and superscript exponent.
>
>
> **✓ Strengths**
> - Correctly explains the two-part logic of finding a range: showing that values must satisfy a bound and verifying that every such value has a real preimage.
> - Draws an excellent conceptual connection between finding preimages in single-variable functions and solving Ax = b to check if b is in the image of a linear transformation.
>
> **💡 Deeper notes**
> - To strictly prove surjectivity onto {y | y >= 5}, exhibiting just one valid real preimage (e.g., x = 4 + sqrt(y - 5)) is sufficient, though knowing both branches x = 4 ± sqrt(y - 5) reinforces the multi-to-one nature of the quadratic function.

**🔗 See also:** [Zeros, y-intercept và vertical line test](#node-u3inlr2)

<br>

