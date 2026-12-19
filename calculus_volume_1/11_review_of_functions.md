# 1.1 Review of Functions

📊 **Progress:** `6` Notes | `5` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Định nghĩa function: domain và range](#node-13os2z2) |
| 2 | [Natural domain và interval notation](#node-0c749ll) |
| 3 | [Piecewise function và ví dụ 1.1](#node-1jn0wpv) |
| 4 | [Zeros, y-intercept và vertical line test](#node-uqbq59n) |
| 5 | [Tìm range bằng cách giải ngược x](#node-n2paphk) |

---

<a id="node-3g15bi9"></a>

> [!NOTE]
> Hôm nay ôn lại function: domain, range, cách biểu diễn bằng bảng, đồ thị, công thức, rồi zeros và vertical line test. Phần lớn quen quen từ phổ thông nhưng mình thấy định nghĩa viết chặt hơn, và nó nối thẳng sang hàm mất mát trong ML.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures core foundational concepts of functions and correctly connects their formal mathematical definition to machine learning loss functions.
>
> **✓ Strengths**
> - Accurately summarizes key properties and representations of functions (domain, range, representations, zeros, vertical line test).
> - Rightly identifies the direct conceptual bridge between mathematical functions and loss/objective functions in machine learning.
>
> **💡 Deeper notes**
> - In machine learning, loss functions typically map high-dimensional parameter spaces or predictions/labels to a non-negative scalar (often with codomain $[0, \infty)$), where finding minimum values (or zeros in optimal cases) drives optimization.

<br>

<a id="node-13os2z2"></a>

## Định nghĩa function: domain và range

<p align="center"><kbd><img src="assets/r4dlkkga01k.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: function f gồm tập input (domain), tập output (range) và một quy tắc gán mỗi input cho đúng một output. Ví dụ f(x) = x^² với domain là mọi số thực thì f(3) = 9, và vì không có số thực nào bình phương ra số âm nên range là các số không âm. Vậy hai input khác nhau được phép cho cùng một output (f(2) = f(-2) = 4), miễn là mỗi input chỉ có một output.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> The note accurately captures the definition and essential properties of a function, including the single-valued requirement and the many-to-one possibility. The illustrative example of f(x) = x^2 is correct and demonstrates sound understanding.
>
> **✓ Strengths**
> - Clearly grasps the core rule that every input must map to exactly one output.
> - Correctly identifies that multiple distinct inputs can share the same output (many-to-one relationship).
> - Uses a concrete, accurate example (f(x) = x^2 on real numbers) to correctly identify domain, range, and evaluation.
>
> **💡 Deeper notes**
> - Strict mathematical definitions distinguish between the 'codomain' (the target set into which outputs fall) and the 'range' or 'image' (the subset of actual outputs achieved by the function).

<br>

<a id="node-0c749ll"></a>

### Natural domain và interval notation

<p align="center"><kbd><img src="assets/ppd3jnsnyl.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đề không cho domain thì lấy natural domain: mọi x để f(x) ra số thực. Ví dụ √x chỉ có nghĩa khi x ≥ 0 nên domain là \[0, ∞). Mình nhớ ngoặc tròn là không lấy đầu mút, ngoặc vuông là lấy: (1, 5) khác \[1, 5\]. Còn ∞ thì không phải số thực, chỉ là ký hiệu, nên luôn đi với ngoặc tròn. Với 1/x thì domain là {x | x ≠ 0}, tức là bỏ mỗi điểm 0.

<br>

<a id="node-1jn0wpv"></a>

#### Piecewise function và ví dụ 1.1

<p align="center"><kbd><img src="assets/mjpzvh65kmc.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hàm chia khúc thì xem input rơi vào khúc nào rồi dùng công thức khúc đó. Với f(x) = 3x + 1 nếu x ≥ 2 và f(x) = x^² nếu x &lt; 2, ta có f(5) = 16 và f(-1) = 1. Ở ví dụ 1.1 f(a + h) phải thay cả (a + h) vào chỗ x rồi khai triển, f(a + h) = 3a^² + 6ah + 3h^² + 2a + 2h - 1. Mình thấy f(a + h) khác f(a) + f(h), vì f(a) + f(h) sẽ có thêm -1 lần thứ hai và không có số hạng 6ah.

<br>

<a id="node-uqbq59n"></a>

##### Zeros, y-intercept và vertical line test

<p align="center"><kbd><img src="assets/9zal449guee.png" width="80%"></kbd></p>

> [!NOTE]
> Zeros là các x để f(x) = 0, tức chỗ đồ thị cắt trục x. Ví dụ f(x) = -4x + 2 có zero tại x = 1/2 và y-intercept là (0, 2). Vertical line test: mọi đường thẳng đứng cắt đồ thị nhiều nhất một lần thì mới là function. Mình nghĩ hàm nào cũng có ít nhất một zero, vì đồ thị rồi sẽ phải cắt trục x ở đâu đó, giống như hàm bậc nhất.

<br>

<a id="node-n2paphk"></a>

###### Tìm range bằng cách giải ngược x

<p align="center"><kbd><img src="assets/13260ofr8oo.png" width="80%"></kbd></p>

> [!NOTE]
> Ở ví dụ 1.2, để chứng minh range của f(x) = (x - 4)^² + 5 là y ≥ 5, sách đặt f(x) = y rồi giải ngược ra x = 4 ± √(y - 5). Vì y ≥ 5 nên căn có nghĩa, tức mỗi y trong tập đó đều có x tương ứng. Với 3/(x - 2) thì domain bỏ x = 2 và range bỏ y = 0. Mình thấy cách này giống giải hệ ngược: cho y, tìm x, như giải Axbold
>
>  = 𝐛 để xem 𝐛 có nằm trong image không.

<br>

