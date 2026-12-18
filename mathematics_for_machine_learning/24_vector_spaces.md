# 2.4 Vector Spaces

📊 **Progress:** `6` Notes | `4` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Group: 4 điều kiện của Definition 2.7](#node-pu1hano) |
| 2 | [General linear group và ma trận khả nghịch](#node-5gzn30p) |
| 3 | [Vector space = group cộng + phép nhân vô hướng](#node-2tyzqbh) |
| 4 | [Subspace: 3 điều kiện cần kiểm tra](#node-58ksh9y) |
| 5 | [Nghiệm của Ax = 0 là subspace, Ax = b thì không](#node-59pebz4) |

---

<a id="node-bpre9wn"></a>

> [!NOTE]
> Hôm nay học group, vector space và subspace. Cảm giác hơi trừu tượng vì nhiều định nghĩa, nhưng đây là nền cho basis, rank và dimensionality reduction ở các mục sau.

**🔗 See also:** [Định nghĩa norm: 3 tính chất](./28_affine_spaces.md#node-dwpjau2)

<br>

<a id="node-pu1hano"></a>

## Group: 4 điều kiện của Definition 2.7

<p align="center"><kbd><img src="assets/q8o6rmnzzxs.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: group là một tập G cùng một phép toán, cần đủ 4 thứ: closure, associativity, neutral element e, và inverse element. Ví dụ số nhỏ: (ℝ, +) có e = 0 và inverse của 3 là −3, nên là group. Còn (ℝ, ⋅) thì 0 không có inverse nên không phải group. Chỗ này mình chưa chắc: inverse ở đây là theo phép toán đang xét, không phải lúc nào cũng là 1/x.

<br>

<a id="node-5gzn30p"></a>

## General linear group và ma trận khả nghịch

> [!NOTE]
> Ở 2.2 mình học inverse của A là A^-¹. Giờ sách nói tập các ma trận khả nghịch cỡ n×n với phép nhân ma trận là một group, gọi là GL(n, ℝ). Vậy A^-¹ chính là inverse element của A trong group này. Vì AB ≠ BA nên group này không Abelian. Ví dụ: 2 ma trận 2×2 khả nghịch nhân ngược thứ tự có thể ra kết quả khác nhau.

**🔗 See also:** [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](./22_matrices.md#node-c0jcrpt) · [AB khác BA](./22_matrices.md#node-awb3ckl)

<br>

<a id="node-2tyzqbh"></a>

### Vector space = group cộng + phép nhân vô hướng

<p align="center"><kbd><img src="assets/cctyu2pwnrv.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: vector space V cần (V, +) là Abelian group, cộng thêm phép nhân với scalar λ ⁻¹ ℝ thoả distributivity, associativity và 1 ⋅ x = x. Nên vector không nhất thiết là mũi tên hay mảng số, miễn là có hai phép toán đúng luật. Ví dụ ngày đầu mình biết 3 cách nhìn vector, giờ có thêm cách thứ tư: ma trận m×n cũng là vector vì cộng được và nhân scalar được. Mình nghĩ ℝ^ℝ là vector space duy nhất mà ta cần dùng trong ML.

**🔗 See also:** [Ba cách nhìn một vector](./1_introduction_and_motivation.md#node-63bxv7e) · [Linear combination và nghiệm tầm thường](./25_linear_independence.md#node-bxu55gv)

<br>

<a id="node-58ksh9y"></a>

#### Subspace: 3 điều kiện cần kiểm tra

<p align="center"><kbd><img src="assets/4dhiiflrnq2.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/xvqj0utqad.png" width="80%"></kbd></p>

> [!NOTE]
> Subspace U của V là tập con mà làm phép toán xong vẫn không ra ngoài. Cần kiểm tra: U không rỗng (có ¹⁰ ⁻¹ U), đóng với nhân scalar, và đóng với phép cộng. Ví dụ tự nghĩ trong ℝ^²: đường thẳng y = 2x đi qua gốc là subspace, vì (1, 2) + (2, 4) = (3, 6) vẫn nằm trên đó (đây mới chỉ là kiểm tra thử với một cặp, muốn chắc thì phải chứng minh cho mọi x, y ∈ U). Còn đường y = 2x + 1 thì không chứa 0 nên không phải. Sửa lại: trước mình nghĩ chỉ cần đóng với phép cộng là đủ, vì nhân scalar chỉ là cộng lặp lại, nhưng sai, vì scalar có thể là phân số, số âm hay số vô tỉ. Ví dụ ℤ^² đóng với phép cộng nhưng không phải subspace của ℝ^², vì nhân với 1/2 là ra ngoài. Nên phải kiểm tra đủ cả hai điều kiện.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Excellent conceptual understanding of vector subspaces, highlighted by great self-reflection on why closure under scalar multiplication is independent of closure under addition.
>
> **🟡 Minor issues**
>
> **1.** *"có ¹⁰ ⁻¹ U"*
>
> This appears to be an encoding or typing glitch intended to represent '0 ∈ U' (containing the zero vector).
>
>
> **✓ Strengths**
> - Correctly identifies the core requirements for a subspace: non-emptiness/containing the zero vector, closure under addition, and closure under scalar multiplication.
> - Provides an insightful counterexample (ℤ² in ℝ²) to explain why closure under addition does not imply closure under scalar multiplication over real numbers.
> - Correctly notes that testing a single pair of vectors is merely an illustrative check rather than a general proof.
>
> **💡 Deeper notes**
> - When rigorously verifying that the line y = 2x is a subspace, one should explicitly check closure under both arbitrary vector addition and arbitrary scalar multiplication: λ(x, 2x) = (λx, 2(λx)) ∈ U.

**🔗 See also:** [Nghiệm của Ax = 0 là subspace, Ax = b thì không](#node-59pebz4) · [Dimension không phải số phần tử trong một vector](./26_basis_v_rank.md#node-3z6nur5) · [Affine subspace = điểm đỡ + direction space](./28_affine_spaces.md#node-lpmg5dl)

<br>

<a id="node-59pebz4"></a>

## Nghiệm của Ax = 0 là subspace, Ax = b thì không

> [!NOTE]
> Hiểu thế này: nếu x và y cùng thoả Axbold
>
> = 0 thì A(x + y) = 0 và A(λx) = 0, nên tập nghiệm đóng với + và nhân scalar, lại chứa 0. Với Axbold
>
> = 𝐛 và 𝐛 ≠ 0 thì x = 0 không là nghiệm, nên không là subspace. Cái này khớp với 2.3: nghiệm tổng quát là nghiệm riêng cộng nghiệm của Axbold
>
> = 0, tức là một subspace bị dịch đi khỏi gốc.
>
> Bổ sung (bài 2.5): nghiệm của A𝐱 = 0 luôn có nghiệm tầm thường x = 0. Các cột của A independent khi và chỉ khi A𝐱 = 0 chỉ có đúng nghiệm đó.
>
> Bổ sung (bài 2.8): tập nghiệm của Ax = b (nếu không rỗng) không phải subspace nhưng là một affine subspace, bằng nghiệm riêng x0 cộng với subspace nghiệm của Ax = 0.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> The note accurately explains why the null space is a vector subspace, why the solution set to a non-homogeneous system is an affine subspace, and connects column independence to the uniqueness of the trivial solution.
>
> **✓ Strengths**
> - Correctly proves that the solution set of Ax = 0 is a subspace by verifying closure under addition, scalar multiplication, and inclusion of the zero vector.
> - Provides an intuitive geometric interpretation of the solution set of Ax = b (for b != 0) as a subspace shifted away from the origin.
> - Accurately relates linear independence of matrix columns to having only the trivial solution for Ax = 0.
>
> **💡 Deeper notes**
> - The characterization of the solution set of Ax = b as an affine subspace (shifted subspace) assumes the system is consistent; if no particular solution exists, the solution set is empty.

**🔗 See also:** [Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$](./23_gii_h_phng_trnh_tuyn_tnh.md#node-6il31ng) · [Subspace: 3 điều kiện cần kiểm tra](#node-58ksh9y) · [Nghiệm của Ax = b là affine subspace, số chiều n − rk(A)](./28_affine_spaces.md#node-6guybaz)

<br>

