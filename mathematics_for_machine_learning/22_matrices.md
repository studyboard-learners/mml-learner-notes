# 2.2 Matrices

📊 **Progress:** `5` Notes | `3` Screenshots | `2` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Matrix Multiplication and Dimensions](#node-8gh559y) |
| 2 | [AB khác BA](#node-awb3ckl) |
| 3 | [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](#node-c0jcrpt) |
| 4 | [Ma trận A của inner product và Định nghĩa 3.4](#node-uazv5mg) |
| 5 | [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](#node-6som0vo) |

---

<a id="node-e8jb0ip"></a>

> [!NOTE]
> Hôm nay học định nghĩa matrix, phép cộng, nhân, identity, inverse, transpose và cách viết hệ phương trình thành $A\mathbf{x} = \mathbf{b}$. Cảm giác: nhìn quen nhưng nhân ma trận phải để ý kích thước và thứ tự khá kỹ.

<br>

<a id="node-8gh559y"></a>

## Matrix Multiplication and Dimensions

<p align="center"><kbd><img src="assets/2hpislmsp0s.png" width="80%"></kbd></p>

<br>

<a id="node-awb3ckl"></a>

## AB khác BA

> [!NOTE]
> Ví dụ 2.3 của sách: $A$ cỡ $2\times 3$, $B$ cỡ $3\times 2$ thì $AB$ cỡ $2\times 2$ còn $BA$ cỡ $3\times 3$, kích thước còn không bằng nhau. Mình tự thử với $\begin{bmatrix}1&0\\0&0\end{bmatrix}$ và $\begin{bmatrix}0&1\\0&0\end{bmatrix}$ thì hai tích cũng khác nhau. Hiểu thế này: nhân ma trận có associativity và distributivity nhưng không commutative. Vì $AI = IA = A$ nên mình nghĩ $I$ giống số 1, và mọi ma trận vuông khác $0$ đều có inverse giống như số khác 0 đều có nghịch đảo.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **60/100** · ✗ Fix first
>
> You correctly grasped matrix non-commutativity and tested valid counterexamples, but your conclusion that all non-zero square matrices are invertible is a critical error.
>
> **🔴 Critical issues**
>
> **1.** *"mọi ma trận vuông khác $0$ đều có inverse giống như số khác 0 đều có nghịch đảo"*
>
> Unlike real numbers, a non-zero square matrix is not guaranteed to have an inverse. A square matrix is invertible if and only if it has full rank (or equivalently, a non-zero determinant). In fact, the matrix you tested, $\begin{bmatrix}1&0\\0&0\end{bmatrix}$, is non-zero yet singular (has no inverse).
>
>
> **✓ Strengths**
> - Correctly observed that matrix multiplication is generally non-commutative, both due to dimension differences and when restricted to square matrices.
> - Showed great proactive thinking by testing a concrete counterexample with square matrices to verify that $AB \neq BA$.
>
> **💡 Deeper notes**
> - In matrix rings over fields, non-zero elements can be zero divisors (e.g., $M_2 M_1 = 0$ even though $M_1, M_2 \neq 0$), which is why non-zero square matrices do not form a division ring or field.

**🔗 See also:** [General linear group và ma trận khả nghịch](./24_vector_spaces.md#node-5gzn30p)

<br>

<a id="node-c0jcrpt"></a>

### Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$

<p align="center"><kbd><img src="assets/z7ry1wh0ll.png" width="80%"></kbd></p>

> [!NOTE]
> Với $A\in\mathbb{R}^{2\times 2}$, $A^{-1} = \frac{1}{a_{11}a_{22}-a_{12}a_{21}}\begin{bmatrix}a_{22}&-a_{12}\\-a_{21}&a_{11}\end{bmatrix}$, chỉ tồn tại khi mẫu khác 0. Ví dụ $\begin{bmatrix}1&2\\2&4\end{bmatrix}$ có $1\cdot4-2\cdot2=0$ nên singular. Chỗ này mình chưa chắc: sách bảo mẫu số là determinant, sẽ học ở mục 4.1. Ngoài ra $(AB)^{-1}=B^{-1}A^{-1}$ đảo thứ tự, và $(A+B)^{-1}\neq A^{-1}+B^{-1}$.

**🔗 See also:** [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](./21_h_phng_trnh_tuyn_tnh.md#node-3okju6b) · [Ma trận A của inner product và Định nghĩa 3.4](#node-uazv5mg) · [Tìm inverse bằng Gaussian elimination](./23_gii_h_phng_trnh_tuyn_tnh.md#node-egta9ws) · [General linear group và ma trận khả nghịch](./24_vector_spaces.md#node-5gzn30p) · [Rank: cột độc lập = hàng độc lập](./26_basis_v_rank.md#node-bgegojs) · [Basis change: Ã = T⁻¹ A S](./27_linear_mappings.md#node-99pesn7)

<br>

<a id="node-uazv5mg"></a>

## Ma trận A của inner product và Định nghĩa 3.4

> [!NOTE]
> $A^\top$ có $b_{ij}=a_{ji}$, tức là cột của $A$ thành hàng của $A^\top$. Nếu $A\in\mathbb{R}^{2\times 3}$ thì $A^\top\in\mathbb{R}^{3\times 2}$. Quy tắc $(AB)^\top = B^\top A^\top$ cũng đảo thứ tự giống inverse. Symmetric: $A=A^\top$, chỉ có ma trận vuông mới đối xứng được. Tổng hai ma trận đối xứng vẫn đối xứng, còn tích thì thường không.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, súc tích và nắm vững các tính chất cốt lõi của phép chuyển vị cũng như ma trận đối xứng.
>
> **✓ Strengths**
> - Định nghĩa chuyển vị và sự biến đổi số chiều được giải thích rõ ràng, chính xác.
> - Liên hệ tốt quy tắc đảo thứ tự của phép nhân chuyển vị với phép nghịch đảo.
> - Nắm chắc các tính chất đại số cơ bản của ma trận đối xứng đối với phép cộng và phép nhân.
>
> **💡 Deeper notes**
> - Tích của hai ma trận đối xứng A và B sẽ đối xứng khi và chỉ khi chúng giao hoán với nhau (tức AB = BA).

**🔗 See also:** [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](#node-c0jcrpt)

<br>

<a id="node-6som0vo"></a>

## $A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$

<p align="center"><kbd><img src="assets/ywkgb4gn42s.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hệ (2.35) viết gọn thành $A\mathbf{x}=\mathbf{b}$ với $A$ là ma trận hệ số $3\times 3$. Tích $A\mathbf{x}$ chính là $x_1\mathbf{a}_1+x_2\mathbf{a}_2+x_3\mathbf{a}_3$, trong đó $\mathbf{a}_j$ là cột thứ $j$. Ví dụ nhỏ: $\begin{bmatrix}1&0\\0&2\end{bmatrix}\begin{bmatrix}3\\1\end{bmatrix}=3\begin{bmatrix}1\\0\end{bmatrix}+1\begin{bmatrix}0\\2\end{bmatrix}$. Đây là đúng cách nhìn ở mục 2.1, giờ có ký hiệu gọn hơn.

**🔗 See also:** [Viết gọn thành tổ hợp các vector cột](./21_h_phng_trnh_tuyn_tnh.md#node-9qwhgli) · [Dạng tổng quát của hệ phương trình tuyến tính](./21_h_phng_trnh_tuyn_tnh.md#node-u9xkowo) · [Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$](./23_gii_h_phng_trnh_tuyn_tnh.md#node-6il31ng) · [Minus-1 trick](./23_gii_h_phng_trnh_tuyn_tnh.md#node-61j4y73) · [Linear mapping và ma trận biến đổi](./27_linear_mappings.md#node-awgxlnm)

<br>

