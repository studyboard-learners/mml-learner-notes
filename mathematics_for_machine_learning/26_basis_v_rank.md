# 2.6 Basis và Rank

📊 **Progress:** `6` Notes | `4` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Generating set, span và basis](#node-ftaes11) |
| 2 | [Basis không duy nhất, nhưng số phần tử thì cố định](#node-uudvv2h) |
| 3 | [Dimension không phải số phần tử trong một vector](#node-3z6nur5) |
| 4 | [Tìm basis bằng pivot column (ví dụ 2.17)](#node-05vljp4) |
| 5 | [Rank: cột độc lập = hàng độc lập](#node-bgegojs) |

---

<a id="node-e371j9i"></a>

> [!NOTE]
> Hôm nay học generating set, span, basis, dimension rồi rank. Cảm giác là khái niệm cũ (linear independence) được dùng để "đếm" số chiều, khá gọn nhưng có vài chỗ dễ nhầm.

<br>

<a id="node-ftaes11"></a>

## Generating set, span và basis

<p align="center"><kbd><img src="assets/ldi6fzqj72.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: span\[A\] là tập mọi linear combination của các vector trong A. Nếu span đó bằng cả V thì A là generating set của V. Basis là generating set nhỏ nhất, cũng chính là generating set mà các vector linearly independent. Ví dụ trong R2, {\[1 0\], \[0 1\]} là basis, còn thêm \[1 1\] vào thì vẫn span được nhưng thừa.

**🔗 See also:** [Định nghĩa linearly dependent / independent](./25_linear_independence.md#node-q10b5vh) · [Toạ độ phụ thuộc vào basis](./27_linear_mappings.md#node-ktauh73)

<br>

<a id="node-uudvv2h"></a>

### Basis không duy nhất, nhưng số phần tử thì cố định

<p align="center"><kbd><img src="assets/j4p5cp72qjq.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ 2.16 cho thấy R3 có nhiều basis: basis chuẩn, B1, B2. Sách nói mọi basis của V đều có cùng số phần tử, và số đó là dim(V). Ví dụ tự nghĩ: trong R2, {\[1 0\], \[0 1\]} và {\[1 1\], \[1 -1\]} đều có 2 vector. Hệ quả mình rút ra: cứ có 3 vector trong R3 mà independent thì chắc chắn là basis của R3 rồi.

**🔗 See also:** [Ví dụ 2.14 và so sánh số vector với số chiều](./25_linear_independence.md#node-xo54k0i) · [Phương trình tham số của đường và mặt phẳng](./28_affine_spaces.md#node-zku6f2s)

<br>

<a id="node-3z6nur5"></a>

## Dimension không phải số phần tử trong một vector

<p align="center"><kbd><img src="assets/phcahgbzyzd.png" width="80%"></kbd></p>

> [!NOTE]
> Chỗ này mình thấy hay: sách bảo span\[\[0 1\]\] chỉ có dimension 1 dù vector có 2 số. Dimension là số hướng độc lập, tức số basis vector. Nên một đường thẳng đi qua gốc trong R2 là subspace 1 chiều. Nếu U là subspace của V thì dim(U) ≤ dim(V), và bằng nhau khi U = V.
>
> Bổ sung (bài 3.1): norm cho mình một cách đo "độ lớn" của vector, còn dimension chỉ đếm số chiều; vector \[3 -4\] có dimension 2 nhưng ∥x∥1 = 7.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> The note demonstrates a solid conceptual grasp of dimension, basis, and subspaces in vector spaces, correctly connecting the algebraic definition to geometric intuition.
>
> **✓ Strengths**
> - Correctly distinguishes between the dimension of ambient space (vector component count) and the dimension of a subspace (basis size).
> - Accurately identifies a line passing through the origin in R^2 as a 1-dimensional subspace.
> - Correctly articulates the subspace dimension inequality and the condition under which dimensions coincide in finite-dimensional spaces.
>
> **💡 Deeper notes**
> - The property that dim(U) = dim(V) implies U = V holds strictly for finite-dimensional vector spaces; in infinite-dimensional spaces, a proper subspace can have the same dimension as the whole space.

**🔗 See also:** [Subspace: 3 điều kiện cần kiểm tra](./24_vector_spaces.md#node-58ksh9y)

<br>

<a id="node-05vljp4"></a>

### Tìm basis bằng pivot column (ví dụ 2.17)

<p align="center"><kbd><img src="assets/ulxhvc7ihze.png" width="80%"></kbd></p>

> [!NOTE]
> Cách làm: xếp các vector spanning thành cột của ma trận A, khử về row-echelon form, rồi nhìn xem cột nào có pivot. Ví dụ 2.17 có x1, x2, x3, x4 trong R5, REF có pivot ở cột 1, 2, 4 nên basis là {x1, x2, x4}. Sửa lại: pivot của REF chỉ cho mình biết \*chỉ số\* cột nào, còn basis phải lấy các vector gốc tương ứng trong A, vì phép biến đổi hàng làm đổi không gian cột nên các cột của REF không còn nằm trong U. Nếu đặt vector thành \*hàng\* thì khác, lúc đó các hàng khác 0 của REF mới dùng trực tiếp làm basis được.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **45/100** · ✗ Fix first
>
> You correctly identified how pivot columns indicate which original vectors form a basis, but your conclusion that the columns of the row-echelon form itself can be used as the basis is incorrect.
>
> **🔴 Critical issues**
>
> **1.** *"Mình nghĩ cột pivot của REF chính là các cột của ma trận sau khi khử, nên basis là những cột đó của REF luôn, không cần quay lại vector gốc."*
>
> Elementary row operations alter the column space of a matrix. The columns of the row-echelon form (REF) generally do not span the original subspace U and may not even belong to U. You must always use the pivot column indices to select the corresponding vectors from the original matrix A.
>
>
> **✓ Strengths**
> - Correctly recognized that spanning vectors should be arranged as columns of matrix A and row reduced to identify pivot positions.
> - Correctly identified in the Example 2.17 walkthrough that pivots in columns 1, 2, and 4 correspond to vectors x1, x2, and x4.
>
> **💡 Deeper notes**
> - If vectors are placed as the rows of a matrix instead of columns, row operations do preserve the row space; in that case, the non-zero rows of the REF directly form a basis without referring back to the original vectors.

**🔗 See also:** [Biến cơ bản, biến tự do và điều kiện có nghiệm](./23_gii_h_phng_trnh_tuyn_tnh.md#node-cejqigq) · [Ví dụ 2.14 và so sánh số vector với số chiều](./25_linear_independence.md#node-xo54k0i)

<br>

<a id="node-bgegojs"></a>

## Rank: cột độc lập = hàng độc lập

> [!NOTE]
> rk(A) là số cột độc lập, và sách bảo bằng số hàng độc lập, tức rk(A) = rk(Atranspose
>
> ). Ví dụ 2.18: A = \[1 0 1; 0 1 1; 0 0 0\] có rk = 2. Một số tính chất: A vuông cỡ ntimes
>
> n khả nghịch ⟺ rk(A) = n; Ax = b có nghiệm ⟺ rk(A) = rk(A|b); nghiệm của Ax = 0 có dimension n - rk(A).
>
> Bổ sung (bài 2.7): rank của A chính là dim(Im(Φ)) với Φ : x ↦ A x, tức số chiều của column space, và kết hợp rank-nullity thì dim(ker) = n - rk(A).

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> The note accurately captures the fundamental properties of matrix rank, the Rouché–Capelli theorem, and the rank-nullity theorem. Minor phrasing imprecisions exist regarding the maximal number of independent vectors and specifying the dimension of the matrix domain.
>
> **🟡 Minor issues**
>
> **1.** *"rk(A) là số cột độc lập, và sách bảo bằng số hàng độc lập"*
>
> Technically, rank is the *maximal* number of linearly independent columns (or rows), not just any subset of independent columns/rows.
>
> **2.** *"nghiệm của Ax = 0 có dimension n - rk(A)"*
>
> More precisely, the *solution space* (or null space) of Ax = 0 has dimension n - rk(A), where n is specifically the number of columns (the dimension of the domain), not necessarily assuming a square matrix.
>
>
> **✓ Strengths**
> - Correctly connects column rank and row rank, noting that rk(A) = rk(A^T).
> - Accurately states the invertibility criterion for square matrices using rank.
> - Correctly remembers the Rouché–Capelli theorem for solvability of linear systems (rk(A) = rk(A|b)).
>
> **💡 Deeper notes**
> - For the Rank-Nullity theorem (dim(null(A)) = n - rk(A)), remember that n refers strictly to the number of columns of A (the ambient dimension of the input vector x), even when A is rectangular (m x n).

**🔗 See also:** [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](./22_matrices.md#node-c0jcrpt) · [Biến cơ bản, biến tự do và điều kiện có nghiệm](./23_gii_h_phng_trnh_tuyn_tnh.md#node-cejqigq) · [Image, kernel và rank-nullity](./27_linear_mappings.md#node-9aoh9yi)

<br>

