# 1.1 Review of Functions

📊 **Progress:** `6` Notes | `5` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Định nghĩa function: domain và range](#node-xj8nvqo) |
| 2 | [Natural domain và interval notation](#node-tevj4g3) |
| 3 | [Piecewise function và ví dụ 1.1](#node-01rw9ph) |
| 4 | [Zeros, y-intercept và vertical line test](#node-mm9leqg) |
| 5 | [Tìm range bằng cách giải ngược x](#node-e5agao7) |

---

<a id="node-oupp6dt"></a>

> [!NOTE]
> Hôm nay ôn lại function: domain, range, cách biểu diễn bằng bảng, đồ thị, công thức, rồi zeros và vertical line test. Phần lớn quen quen từ phổ thông nhưng mình thấy định nghĩa viết chặt hơn, và nó nối thẳng sang hàm mất mát trong ML.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Great high-level summary that correctly recaps the core properties of functions and recognizes their direct application to machine learning loss functions.
>
> **✓ Strengths**
> - Accurately summarizes the fundamental concepts of functions, including domain, range, representations, zeros, and the vertical line test.
> - Makes a valid and insightful connection between formal function definitions and loss functions in machine learning.
>
> **💡 Deeper notes**
> - In machine learning, loss functions typically map from high-dimensional input spaces (such as model predictions and targets) to a non-negative real scalar, where properties like differentiability, continuity, and convexity become central for optimization.

<br>

<a id="node-xj8nvqo"></a>

## Định nghĩa function: domain và range

<p align="center"><kbd><img src="assets/vsdz86dcwhs.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: function f gồm tập input (domain), tập output (range) và một quy tắc gán mỗi input cho đúng một output. Ví dụ f(x) = x^² với domain là mọi số thực thì f(3) = 9, và vì không có số thực nào bình phương ra số âm nên range là các số không âm. Vậy hai input khác nhau được phép cho cùng một output (f(2) = f(-2) = 4), miễn là mỗi input chỉ có một output.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> The note provides an accurate, intuitive, and correct summary of the definition of a function, including domain, range, and the distinction between one-to-one and many-to-one mappings.
>
> **✓ Strengths**
> - Correctly identifies that every input must be paired with exactly one output.
> - Accurately provides a concrete example showing that distinct inputs can share the same output (many-to-one is permissible for functions).
> - Correctly deduces the domain and range for the squaring function f(x) = x^2.
>
> **💡 Deeper notes**
> - In formal set theory and higher mathematics, a distinction is made between the codomain (the target set into which all outputs must fall) and the range or image (the exact subset of values achieved by the function).

<br>

<a id="node-tevj4g3"></a>

### Natural domain và interval notation

<p align="center"><kbd><img src="assets/fxsa4uyv9he.png" width="80%"></kbd></p>

> [!NOTE]
> Khi đề không cho domain thì lấy natural domain: mọi x để f(x) ra số thực. Ví dụ √x chỉ có nghĩa khi x ≥ 0 nên domain là \[0, ∞). Mình nhớ ngoặc tròn là không lấy đầu mút, ngoặc vuông là lấy: (1, 5) khác \[1, 5\]. Còn ∞ thì không phải số thực, chỉ là ký hiệu, nên luôn đi với ngoặc tròn. Với 1/x thì domain là {x | x ≠ 0}, tức là bỏ mỗi điểm 0.

<br>

<a id="node-01rw9ph"></a>

#### Piecewise function và ví dụ 1.1

<p align="center"><kbd><img src="assets/kkknl5ashk.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hàm chia khúc thì xem input rơi vào khúc nào rồi dùng công thức khúc đó. Với f(x) = 3x + 1 nếu x ≥ 2 và f(x) = x^² nếu x &lt; 2, ta có f(5) = 16 và f(-1) = 1. Ở ví dụ 1.1 f(a + h) phải thay cả (a + h) vào chỗ x rồi khai triển, f(a + h) = 3a^² + 6ah + 3h^² + 2a + 2h - 1. Mình thấy f(a + h) khác f(a) + f(h), vì f(a) + f(h) sẽ có thêm -1 lần thứ hai và không có số hạng 6ah.

<br>

<a id="node-mm9leqg"></a>

##### Zeros, y-intercept và vertical line test

<p align="center"><kbd><img src="assets/k9gf57uxi4.png" width="80%"></kbd></p>

> [!NOTE]
> Zeros là các x để f(x) = 0, tức chỗ đồ thị cắt trục x. Ví dụ f(x) = -4x + 2 có zero tại x = 1/2 và y-intercept là (0, 2). Vertical line test: mọi đường thẳng đứng cắt đồ thị nhiều nhất một lần thì mới là function. Mình nghĩ hàm nào cũng có ít nhất một zero, vì đồ thị rồi sẽ phải cắt trục x ở đâu đó, giống như hàm bậc nhất.

<br>

<a id="node-e5agao7"></a>

###### Tìm range bằng cách giải ngược x

<p align="center"><kbd><img src="assets/ljvriavcdbn.png" width="80%"></kbd></p>

> [!NOTE]
> Ở ví dụ 1.2, để chứng minh range của f(x) = (x - 4)^² + 5 là y ≥ 5, sách đặt f(x) = y rồi giải ngược ra x = 4 ± √(y - 5). Vì y ≥ 5 nên căn có nghĩa, tức mỗi y trong tập đó đều có x tương ứng. Với 3/(x - 2) thì domain bỏ x = 2 và range bỏ y = 0. Mình thấy cách này giống giải hệ ngược: cho y, tìm x, như giải Axbold
>
>  = 𝐛 để xem 𝐛 có nằm trong image không.

<br>

