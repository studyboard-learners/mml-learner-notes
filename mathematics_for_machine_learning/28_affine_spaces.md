# 2.8 Affine Spaces

📊 **Progress:** `10` Notes | `8` Screenshots | `10` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**9 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Affine subspace = điểm đỡ + direction space](#node-lpmg5dl) |
| 2 | [Phương trình tham số của đường và mặt phẳng](#node-zku6f2s) |
| 3 | [Định nghĩa norm: 3 tính chất](#node-dwpjau2) |
| 4 | [Absolutely homogeneous và positive definite](#node-u6hj1af) |
| 5 | [Triangle inequality và hình tam giác](#node-oh5w63r) |
| 6 | [Manhattan norm (ℓ1)](#node-8ioj462) |
| 7 | [Hình: đường thẳng L = x0 + λb1](#node-y3s839x) |
| 8 | [Nghiệm của Ax = b là affine subspace, số chiều n − rk(A)](#node-6guybaz) |
| 9 | [Affine mapping và hyperplane](#node-meevd9j) |

---

<a id="node-h3rrsrz"></a>

> [!NOTE]
> Hôm nay học affine subspace: không gian bị dịch ra khỏi gốc toạ độ nên không còn là subspace nữa. Khá trực quan vì nó là 'subspace + một điểm', và nối được với nghiệm của Ax = b ở 2.3.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Great intuitive grasp of affine subspaces and their direct connection to the solution sets of linear systems Ax = b.
>
> **🟡 Minor issues**
>
> **1.** *"không gian bị dịch ra khỏi gốc toạ độ nên không còn là subspace nữa"*
>
> An affine subspace does not strictly exclude linear subspaces; every linear subspace is itself an affine subspace where the translation vector belongs to the subspace (e.g., the zero vector).
>
>
> **✓ Strengths**
> - Correctly recognized that an affine subspace can be viewed geometrically as a linear subspace translated by a fixed vector.
> - Accurately connected affine subspaces to the structure of the general solution set of Ax = b (particular solution plus null space).
>
> **💡 Deeper notes**
> - Formally, an affine subspace is formed by adding a translation vector to a vector subspace (L = x_0 + U); distinguishing between 'points' and 'displacement vectors' is technically important in formal affine geometry.
> - The connection to Ax = b holds specifically when the system is consistent (i.e., at least one solution x_p exists).

<br>

<a id="node-lpmg5dl"></a>

## Affine subspace = điểm đỡ + direction space

<p align="center"><kbd><img src="assets/nyzcc6lzlg.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: L = x0 + U, với U là một subspace thật sự, còn x0 là support point. Nếu x0 ∉ U thì L không chứa 0 nên không phải vector subspace. Ví dụ số: U = span\[(1, 1)\] trong R2, x0 = (0, 2) thì L là đường thẳng y = x + 2, không đi qua gốc.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Excellent conceptual understanding and concrete illustration. You clearly formulated the definition of an affine subspace and accurately demonstrated why it is not a vector subspace when shifted away from the origin.
>
> **✓ Strengths**
> - Correctly represents an affine subspace as a linear subspace offset by a support vector (L = x0 + U).
> - Accurately reasons that 0 belongs to L if and only if x0 belongs to U, showing why shifting outside U breaks subspace properties.
> - Provides a precise and geometrically clear 2D example (y = x + 2).
>
> **💡 Deeper notes**
> - Every vector subspace is technically also an affine subspace (the special case where the support vector x0 is in U, such as x0 = 0).
> - The choice of support vector x0 is not unique; any point in L can serve as the translation vector for U.

**🔗 See also:** [Subspace: 3 điều kiện cần kiểm tra](./24_vector_spaces.md#node-58ksh9y)

<br>

<a id="node-zku6f2s"></a>

## Phương trình tham số của đường và mặt phẳng

> [!NOTE]
> Nếu (b1, ..., bk) là basis của U thì mọi x ∈ L viết duy nhất được là x = x0 + λ1 b1 + ... + λk bk. Đường thẳng thì k = 1, mặt phẳng thì k = 2 và b1, b2 phải linearly independent. Ví dụ: x0 = (1, 0, 0), b1 = (1, 0, 0), b2 = (0, 1, 0) thì L là mặt phẳng song song với mặt xy, đi qua x0. Chỗ này dùng lại basis và dimension ở 2.6.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> The note accurately explains affine subspaces and the unique representation of points using a basis for the direction space. The only minor point is that the chosen example point already lies on the xy-plane, making the resulting plane coincident with rather than offset from the xy-plane.
>
> **🟡 Minor issues**
>
> **1.** *"Ví dụ: x0 = (1, 0, 0), b1 = (1, 0, 0), b2 = (0, 1, 0) thì L là mặt phẳng song song với mặt xy, đi qua x0."*
>
> Since x0 = (1, 0, 0) already lies in the span of b1 and b2, L is identical to (coincides with) the xy-plane itself rather than a strictly shifted parallel plane. To illustrate an affine plane displaced from the xy-plane, x0 would need a non-zero z-coordinate (e.g., (0, 0, 1)).
>
>
> **✓ Strengths**
> - Correctly states that vectors in an affine subspace have a unique coordinate representation given a basis of the underlying directional subspace.
> - Accurately associates the dimension k = 1 with lines and k = 2 with planes.
>
> **💡 Deeper notes**
> - In affine geometry, two affine subspaces with the same directional space U are considered parallel, which includes the case of coincidence when x0 is in U.

**🔗 See also:** [Basis không duy nhất, nhưng số phần tử thì cố định](./26_basis_v_rank.md#node-uudvv2h) · [Hình: đường thẳng L = x0 + λb1](#node-y3s839x)

<br>

<a id="node-dwpjau2"></a>

### Định nghĩa norm: 3 tính chất

<p align="center"><kbd><img src="assets/qjs5n1tgwer.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: norm là hàm gán cho mỗi vector x một độ dài ∥x∥ thuộc ℝ, phải thoả 3 điều: absolutely homogeneous, triangle inequality, positive definite. Ví dụ số: x = \[3 -4\] thì ∥2x∥ = 2∥x∥ vì nhân 2 thì độ dài gấp đôi. Nhân với số âm thì độ dài vẫn không âm, nên phải có dấu giá trị tuyệt đối.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures the definition and core axioms of a norm, with good intuitive reasoning for absolute homogeneity.
>
> **✓ Strengths**
> - Correctly lists the three formal axioms defining a norm: absolute homogeneity, triangle inequality, and positive definiteness.
> - Provides a clear intuitive explanation for why the absolute value is required in the homogeneity property when scaling by negative numbers.
>
> **💡 Deeper notes**
> - While the codomain is formally defined over real numbers ℝ, the positive definiteness axiom ensures that norm values always lie in the non-negative reals [0, ∞).

**🔗 See also:** [2.4 Vector Spaces](./24_vector_spaces.md#node-bpre9wn) · [Natural domain và interval notation *(Calculus Volume 1)*](../calculus_volume_1/nh_ngha_function_domain_v_range.md#node-t17545m) · [Piecewise function và ví dụ 1.1 *(Calculus Volume 1)*](../calculus_volume_1/nh_ngha_function_domain_v_range.md#node-rztc9vj)

<br>

<a id="node-u6hj1af"></a>

#### Absolutely homogeneous và positive definite

<p align="center"><kbd><img src="assets/isz8onmy0qi.png" width="80%"></kbd></p>

> [!NOTE]
> Chỗ này mình chưa chắc nhưng thử hiểu: ∥λx∥ = |λ|∥x∥ nghĩa là kéo dài vector λ lần thì độ dài nhân |λ| lần. Còn positive definite thì ∥x∥ ≥ 0, và ∥x∥ = 0 ⟺ x = 0, nên mọi vector khác 0 đều có ∥x∥ &gt; 0 chứ không chỉ ≥ 0. Sửa lại: mình đã nhầm khi nghĩ hai vector cùng norm thì bằng nhau. Norm chỉ đo độ dài chứ không đo hướng, ví dụ trong R^2 thì (1, 0) và (0, 1) đều có norm 1 nhưng khác nhau, và x với −x luôn cùng norm dù khác nhau khi x ≠ 0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note demonstrates an excellent geometric intuition of norm properties, correctly interpreting absolute homogeneity, positive definiteness, and recognizing that norm measures length rather than direction.
>
> **✓ Strengths**
> - Accurately deduces that positive definiteness implies ||x|| > 0 for any non-zero vector.
> - Correctly self-corrects the misconception about equal norms implying vector equality by providing valid counterexamples.
>
> **💡 Deeper notes**
> - Absolute homogeneity includes the absolute value |λ| specifically because scaling by a negative scalar reverses the vector's direction while norms are strictly non-negative.

<br>

<a id="node-oh5w63r"></a>

##### Triangle inequality và hình tam giác

<p align="center"><kbd><img src="assets/57kbejefc4f.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/il4u8smem9m.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: ∥x + y∥ ≤ ∥x∥ + ∥y∥, tức là đi thẳng luôn ngắn hơn hoặc bằng đi vòng qua hai cạnh. Ví dụ: x = \[3 0\], y = \[0 4\] thì ∥x + y∥ = 5 còn ∥x∥ + ∥y∥ = 7, đúng 5 ≤ 7. Dấu bằng xảy ra khi hai vector cùng hướng.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> The student demonstrates a solid intuitive and geometric understanding of the triangle inequality with a correct numerical example. However, the note implicitly relies on the standard Euclidean norm without stating it, which affects both the calculation and the equality condition.
>
> **🟡 Minor issues**
>
> **1.** *"Ví dụ: x = [3 0], y = [0 4] thì ∥x + y∥ = 5 còn ∥x∥ + ∥y∥ = 7"*
>
> This computation assumes the Euclidean (ℓ2) norm without stating so. In the Manhattan (ℓ1) norm shown right below in the excerpt, ∥x + y∥₁ would equal 3 + 4 = 7, making both sides equal.
>
> **2.** *"Dấu bằng xảy ra khi hai vector cùng hướng."*
>
> Equality holding strictly when vectors point in the same direction applies to strictly convex norms like the Euclidean norm (ℓ2), but does not hold for all norms (e.g., in the ℓ1 norm, equality holds whenever xi and yi have the same sign for all components, even if the vectors are not collinear).
>
>
> **✓ Strengths**
> - Clearly articulates the geometric intuition behind the triangle inequality.
> - Correctly applies the Euclidean norm in a concrete 2D numerical example.
>
> **💡 Deeper notes**
> - The equality condition for the triangle inequality depends on the specific norm: strictly convex norms like ℓ2 require vectors to be positive scalar multiples of each other, whereas non-strictly convex norms like ℓ1 allow equality across entire coordinate orthants.

<br>

<a id="node-8ioj462"></a>

###### Manhattan norm (ℓ1)

<p align="center"><kbd><img src="assets/13uwlzhsi6lf.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 3.1: ∥x∥1 = |x1| + ... + |xn|, cộng giá trị tuyệt đối các thành phần. Ví dụ x = \[3 -4\] thì ∥x∥1 = 3 + 4 = 7, trong khi độ dài thông thường là 5. Tập các vector có ∥x∥1 = 1 trong ℝ^² là hình thoi (Figure 3.3 bên trái), khác với đường tròn của Euclidean.
>
> Bổ sung (bài 3.3): sách nói Manhattan norm là ví dụ của norm không có inner product tương ứng, tức không phải norm nào cũng sinh ra từ inner product, chỉ chiều ngược lại (inner product → norm) thì luôn đúng.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures the definition of the Manhattan norm (L1 norm), provides a correct numerical example contrasting it with the Euclidean norm, and correctly interprets the unit ball geometry in Figure 3.3.
>
> **✓ Strengths**
> - Correctly defines the L1 norm as the sum of absolute values of the components.
> - Provides a clear and accurate concrete 2D example contrasting L1 norm (7) with L2 norm (5).
> - Correctly identifies that the unit sphere under the L1 norm in R^2 is a diamond/rhombus shape, unlike the Euclidean circle.
>
> **💡 Deeper notes**
> - In 2D, the L1 unit 'sphere' is specifically a square rotated by 45 degrees (a regular rhombus with vertices on the coordinate axes).

<br>

<a id="node-y3s839x"></a>

## Hình: đường thẳng L = x0 + λb1

<p align="center"><kbd><img src="assets/zkktl7zudu.png" width="80%"></kbd></p>

> [!NOTE]
> Vẽ lại hình 2.13: từ gốc 0 đi tới x0, rồi từ x0 chạy dọc hướng b1 thì ra cả đường L. Mọi điểm y trên L đều là x0 cộng một bội của b1. Đường này song song với span\[b1\] đi qua gốc, chỉ bị dịch đi một đoạn x0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note provides an accurate and clear geometric intuition for an affine line as a subspace translated by a vector.
>
> **✓ Strengths**
> - Correctly describes an affine line as the translation of the linear subspace span(b1) by a base vector x0.
>
> **💡 Deeper notes**
> - The choice of translation vector x0 is not unique; any point lying on line L can serve as the base vector.
> - For L to be a 1D line rather than a single point, the direction vector b1 is implicitly assumed to be non-zero.

**🔗 See also:** [Phương trình tham số của đường và mặt phẳng](#node-zku6f2s)

<br>

<a id="node-6guybaz"></a>

### Nghiệm của Ax = b là affine subspace, số chiều n − rk(A)

<p align="center"><kbd><img src="assets/ey31s7s13o.png" width="80%"></kbd></p>

> [!NOTE]
> Sách nói nghiệm của hệ Ax = b hoặc là tập rỗng, hoặc là affine subspace của Rn có dimension n − rk(A). Nối với 2.3: nghiệm riêng chính là support point x0, còn nghiệm của Ax = 0 là direction space U. Ví dụ A = \[1 1\], b = 2 trong R2 thì rk(A) = 1, nghiệm là đường thẳng 2 − 1 = 1 chiều. Sửa lại: mình từng nghĩ hễ b ≠ 0 thì hệ luôn có nghiệm, nhưng như vậy là sai, vì b ≠ 0 chưa đủ. Hệ chỉ có nghiệm khi b nằm trong col(A), tức rk(A) = rk(\[A|b\]), và chỉ lúc đó nghiệm mới là affine subspace. Nếu không thì tập nghiệm là ∅, ví dụ A = \[1 1; 1 1\], b = (1, 2)ᵀ thì hai phương trình mâu thuẫn nhau nên vô nghiệm.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Excellent note that thoroughly connects the solution set of linear systems to the geometric concept of affine subspaces, accurately identifying the particular solution as the support point and the null space as the direction space.
>
> **✓ Strengths**
> - Correctly links the particular solution of a linear system to the support point and the homogeneous solution space to the direction space.
> - Accurately explains the solvability criterion using column space membership and rank equality (Rouché-Capelli theorem).
> - Provides clear and mathematically correct concrete examples for both consistent and inconsistent systems.
>
> **💡 Deeper notes**
> - In the example of a 1D line in R^2 (dimension 2 - 1 = 1), this affine subspace specifically fits the textbook's definition of a hyperplane since its dimension is n - 1.

**🔗 See also:** [Nghiệm của Ax = 0 là subspace, Ax = b thì không](./24_vector_spaces.md#node-59pebz4)

<br>

<a id="node-meevd9j"></a>

## Affine mapping và hyperplane

> [!NOTE]
> Chỗ này mình chưa chắc: sách định nghĩa affine mapping là linear mapping cộng thêm một phép tịnh tiến, nên nhiều tính chất của linear mapping vẫn đúng, ví dụ hợp của hai affine mapping vẫn là affine mapping. Hyperplane trong Rn là affine subspace (n − 1) chiều, nên trong R2 đường thẳng là hyperplane, trong R3 mặt phẳng là hyperplane. Trang cuối bị cắt giữa chừng nên mình sẽ đọc lại định nghĩa 2.26 đầy đủ sau.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Great intuitive grasp of affine mappings and hyperplanes with correct geometric examples in R^2 and R^3.
>
> **✓ Strengths**
> - Correctly understands that an affine mapping consists of a linear mapping combined with a translation, and that their composition remains an affine mapping.
> - Accurately defines a hyperplane in R^n as an (n - 1)-dimensional affine subspace, correctly identifying lines in R^2 and planes in R^3 as hyperplanes.
>
> **💡 Deeper notes**
> - While affine maps share structural properties like closure under composition, they do not preserve vector addition or scalar multiplication when the translation vector is non-zero; instead, they preserve affine combinations (linear combinations where coefficients sum to 1).

**🔗 See also:** [Image, kernel và rank-nullity](./27_linear_mappings.md#node-9aoh9yi)

<br>

