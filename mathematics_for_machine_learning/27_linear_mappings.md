# 2.7 Linear Mappings

📊 **Progress:** `5` Notes | `3` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Linear mapping và ma trận biến đổi](#node-awgxlnm) |
| 2 | [Toạ độ phụ thuộc vào basis](#node-ktauh73) |
| 3 | [Basis change: Ã = T⁻¹ A S](#node-99pesn7) |
| 4 | [Image, kernel và rank-nullity](#node-9aoh9yi) |

---

<a id="node-9cuqwbk"></a>

> [!NOTE]
> Hôm nay học linear mapping, ma trận biến đổi (transformation matrix), basis change, rồi image/kernel và rank-nullity. Phần basis change nhìn hơi rối nhưng ý chính là đổi 'góc nhìn' toạ độ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **90/100** · ✓ Move on
>
> The note accurately captures the high-level intuition that a change of basis corresponds to changing the coordinate 'perspective' without altering the underlying vectors.
>
> **✓ Strengths**
> - Identified the correct intuitive interpretation of basis change as representing the same geometric objects from a different coordinate perspective.
>
> **💡 Deeper notes**
> - Remember that while the coordinates of vectors transform using the transition matrix P (via [v]_B = P [v]_B'), linear operator matrices transform via similarity: A' = P^(-1) A P.

<br>

<a id="node-awgxlnm"></a>

## Linear mapping và ma trận biến đổi

<p align="center"><kbd><img src="assets/nyo92oc8nd.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: Φ là linear nếu Φ(x + y) = Φ(x) + Φ(y) và Φ(λx) = λΦ(x). Để có ma trận của Φ thì lấy từng vector của basis B, tính Φ(bj), viết theo toạ độ trong basis C, rồi xếp thành cột j của A. Ví dụ nhỏ tự nghĩ: Φ(x1, x2) = (x1 + x2, 2x1) có ma trận \[1 1; 2 0\] với basis chuẩn. Từ đó toạ độ ra = A nhân toạ độ vào, giống Axbold
>
>  ở mục 2.2.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Excellent note that accurately captures the definition and construction of a transformation matrix, supported by a correct self-constructed concrete example.
>
> **✓ Strengths**
> - Correctly identifies the procedure of mapping basis vectors from B, expressing their images in basis C, and placing them as columns of the matrix.
> - Successfully verifies the concept with an accurate concrete 2D example using standard bases.
>
> **💡 Deeper notes**
> - Note that the transformation matrix depends heavily on the chosen ordered bases B and C; changing either basis alters the resulting matrix representation.

**🔗 See also:** [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](./22_matrices.md#node-6som0vo) · [Định nghĩa function: domain và range *(Calculus Volume 1)*](../calculus_volume_1/nh_ngha_function_domain_v_range.md#node-ulin5p1)

<br>

<a id="node-ktauh73"></a>

## Toạ độ phụ thuộc vào basis

<p align="center"><kbd><img src="assets/cwufg3co2uo.png" width="80%"></kbd></p>

> [!NOTE]
> Một vector x không đổi, nhưng toạ độ của nó đổi theo basis. Ví dụ sách 2.20: x = \[2, 3\] trong basis chuẩn, còn với b1 = \[1, -1\], b2 = \[1, 1\] thì toạ độ là \[-1/2, 5/2\]. Mình kiểm lại: -1/2 nhân b1 cộng 5/2 nhân b2 = \[-1/2 + 5/2, 1/2 + 5/2\] = \[2, 3\]. Đúng. Vì basis là một hệ trục toạ độ nên đổi basis là đổi hệ trục.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately explains that a vector is an invariant geometric object whose coordinate representation depends on the chosen basis, supported by a correct numerical verification.
>
> **✓ Strengths**
> - Correctly distinguishes between the invariant geometric vector and its basis-dependent coordinates.
> - Accurately carries out the numerical verification via linear combination of the basis vectors.
>
> **💡 Deeper notes**
> - While the basis vectors in this specific example happen to be orthogonal with length sqrt(2), a general basis requires only linear independence and spanning, without needing orthogonality or unit lengths.

**🔗 See also:** [Generating set, span và basis](./26_basis_v_rank.md#node-ftaes11)

<br>

<a id="node-99pesn7"></a>

### Basis change: Ã = T⁻¹ A S

<p align="center"><kbd><img src="assets/jlnw1zy6qik.png" width="80%"></kbd></p>

> [!NOTE]
> Công thức: Ã = T^-⁻¹ A S, S đổi toạ độ từ basis mới B̃ sang B cũ trong V, T làm tương tự cho W. Đọc từ phải sang trái: S trước, rồi A, rồi T^-⁻¹. Ví dụ 2.23: A = \[2 1; 1 2\] đổi sang basis (1,1), (1,-1) thì ra Ã = \[3 0; 0 1\], chéo hoá được nên dễ tính hơn. Khi V = W và dùng cùng một basis thì S = T, tức Ã = S^-⁻¹ A S, nên A và Ã similar và có cùng rank.
>
>
>
> Sửa lại: mình đã nghĩ sai là đổi basis thì ma trận nào cũng chéo hoá được. Thực ra A chỉ chéo hoá được khi có đủ n eigenvector độc lập tuyến tính, và ma trận khuyết như \[0 1; 0 0\] thì đổi basis kiểu similar kiểu gì cũng không thành ma trận chéo. Nếu cho phép basis khác nhau ở miền và đích (S ≠ T) thì đó là matrix equivalence, chỉ đưa được về dạng chuẩn chứa ma trận đơn vị cỡ rank(A), chứ không phải chéo hoá.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **96/100** · ✓ Move on
>
> The note demonstrates an excellent grasp of the basis change formula and clearly distinguishes between similarity transformations and general matrix equivalence.
>
> **🟡 Minor issues**
>
> **1.** *"T^-⁻¹ A S"*
>
> A minor notation/typographical glitch appears with double superscripts/minus signs in writing the matrix inverse.
>
>
> **✓ Strengths**
> - Accurately explains the coordinate change direction for S and T and the right-to-left composition order.
> - Correctly notes the specialization of the formula to similarity transformations when V = W under the same basis.
> - Shows strong conceptual maturity by self-correcting the misconception about diagonalizability versus matrix equivalence canonical form.
>
> **💡 Deeper notes**
> - When different bases are allowed for the domain and codomain (S ≠ T), any m × n matrix of rank r can be transformed via equivalence to a block matrix with I_r in the top-left corner and zeros elsewhere.

**🔗 See also:** [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](./22_matrices.md#node-c0jcrpt)

<br>

<a id="node-9aoh9yi"></a>

## Image, kernel và rank-nullity

> [!NOTE]
> ker(Φ) là các vector bị đưa về 0, Im(Φ) là span các cột của A nên rk(A) = dim(Im(Φ)). Rank-nullity: dim(ker) + dim(Im) = dim(V). Ví dụ: Φ : R3 → R2 với A = \[1 0 0; 0 1 0\] có Im = R2 (dim 2) nên ker có dim 3 - 2 = 1, chính là trục x3. Ker chỉ có {0} thì Φ injective.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **98/100** · ✓ Move on
>
> The note provides an accurate, concise, and intuitive explanation of kernel, image, the Rank-Nullity Theorem, and injectivity, supported by a correct concrete example.
>
> **✓ Strengths**
> - Correctly states definitions and geometric interpretations of both the kernel and image of a linear map.
> - Accurately applies the Rank-Nullity Theorem to a concrete matrix projection example.
> - Correctly identifies the equivalence between a trivial kernel and injectivity.
>
> **💡 Deeper notes**
> - The Rank-Nullity Theorem requires the domain V to be finite-dimensional.
> - Equating Im(Φ) directly with the column span of A implicitly assumes that a basis has been chosen to represent Φ as a matrix.

**🔗 See also:** [Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$](./23_gii_h_phng_trnh_tuyn_tnh.md#node-6il31ng) · [Rank: cột độc lập = hàng độc lập](./26_basis_v_rank.md#node-bgegojs) · [Affine mapping và hyperplane](./28_affine_spaces.md#node-meevd9j) · [Tìm range bằng cách giải ngược x *(Calculus Volume 1)*](../calculus_volume_1/nh_ngha_function_domain_v_range.md#node-eu5f8mp)

<br>

