# 2.5 Linear Independence

📊 **Progress:** `5` Notes | `2` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**4 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Linear combination và nghiệm tầm thường](#node-bxu55gv) |
| 2 | [Định nghĩa linearly dependent / independent](#node-q10b5vh) |
| 3 | [Ví dụ Nairobi - Kigali: một vector thừa](#node-uf641o3) |
| 4 | [Ví dụ 2.14 và so sánh số vector với số chiều](#node-xo54k0i) |

---

<a id="node-vrwzgcs"></a>

> [!NOTE]
> Hôm nay học linear combination và linear independence, rồi cách kiểm tra bằng Gaussian elimination. Khái niệm nghe quen nhưng phải đọc kỹ định nghĩa mới thấy chữ 'non-trivial' quan trọng thế nào.

<br>

<a id="node-bxu55gv"></a>

## Linear combination và nghiệm tầm thường

<p align="center"><kbd><img src="assets/rh4gsdaia5a.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: linear combination của x1, ..., xk là v = λ1 x1 + ... + λk xk với các λi thuộc ℝ. Vector 0 luôn viết được bằng cách cho mọi λi = 0, gọi là trivial. Cái sách quan tâm là cách viết non-trivial, tức ít nhất một λi ≠ 0.

**🔗 See also:** [Vector space = group cộng + phép nhân vô hướng](./24_vector_spaces.md#node-2tyzqbh) · [Định nghĩa linearly dependent / independent](#node-q10b5vh)

<br>

<a id="node-q10b5vh"></a>

## Định nghĩa linearly dependent / independent

> [!NOTE]
> Dependent nếu tồn tại cách viết 0 = λ1 x1 + ... + λk xk với ít nhất một λi ≠ 0. Independent nếu chỉ có nghiệm tầm thường λ1 = ... = λk = 0. Ví dụ tự nghĩ: x1 = (1, 0), x2 = (0, 1) thì independent. Thêm x3 = (1, 1) thì x3 = x1 + x2 nên bộ ba dependent. Hiểu theo kiểu đời thường là có vector thừa, bỏ đi không mất gì.

**🔗 See also:** [Linear combination và nghiệm tầm thường](#node-bxu55gv) · [Generating set, span và basis](./26_basis_v_rank.md#node-ftaes11)

<br>

<a id="node-uf641o3"></a>

## Ví dụ Nairobi - Kigali: một vector thừa

<p align="center"><kbd><img src="assets/sbjxceddwym.png" width="80%"></kbd></p>

> [!NOTE]
> Ví dụ trong sách: đi 506 km Northwest rồi 374 km Southwest thì tới Kigali, nên câu '751 km West' là thừa vì nó là tổ hợp của hai vector kia. Mặt phẳng chỉ có 2 chiều nên 3 vector trong mặt phẳng thì chắc chắn dependent. Mình thấy hai cái kia independent vì không cái nào là bội của cái còn lại.

**🔗 See also:** [Ba cách nhìn một vector](./1_introduction_and_motivation.md#node-63bxv7e)

<br>

<a id="node-xo54k0i"></a>

## Ví dụ 2.14 và so sánh số vector với số chiều

> [!NOTE]
> Ví dụ 2.14 có 3 vector trong R4, khử Gauss ra 3 pivot nên independent. Lúc đầu mình rút ra quy tắc là số vector không vượt quá số chiều thì luôn independent, nhưng như vậy là sai. Sửa lại: điều kiện k ≤ ≠ chỉ là điều kiện cần, tức là mới chỉ làm cho độc lập tuyến tính có thể xảy ra. Ví dụ hai vector song song, hoặc tập có chứa vector 0 trong R4 thì vẫn dependent dù k ≤ 4. Muốn kết luận independent thì phải kiểm tra số pivot bằng số vector, còn k &gt; ≠ thì chắc chắn dependent, ví dụ 5 vector trong R4.
>
> Bổ sung (bài 2.6): ví dụ 2.14 giờ nhìn lại thì 3 vector independent trong R4 là một tập độc lập nhưng chưa phải basis của R4, vì basis của R4 cần đúng 4 vector. Sách cũng có ví dụ tương tự (2.80).

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> The note demonstrates an excellent grasp of linear independence, successfully self-correcting the misconception regarding the relationship between the number of vectors and ambient dimension.
>
> **🟡 Minor issues**
>
> **1.** *"điều kiện k ≤ ≠ chỉ là điều kiện cần"*
>
> There appears to be a typo or encoding symbol error with '≠' instead of the dimension symbol (e.g., 'n' or '4'). The same symbol occurs later in 'k > ≠'.
>
>
> **✓ Strengths**
> - The student clearly distinguishes between necessary and sufficient conditions for linear independence regarding vector count versus dimension.
> - The student correctly identifies valid counterexamples (collinear vectors and sets containing the zero vector) showing why k ≤ n does not guarantee independence.
> - The student accurately connects the algorithmic criterion (number of pivots equaling the number of vectors) to the definition of linear independence.
>
> **💡 Deeper notes**
> - When placing vectors as columns of matrix A (size n x k), linear independence is equivalent to nullity(A) = 0, which by the rank-nullity theorem means rank(A) = k.

**🔗 See also:** [Basis không duy nhất, nhưng số phần tử thì cố định](./26_basis_v_rank.md#node-uudvv2h) · [Tìm basis bằng pivot column (ví dụ 2.17)](./26_basis_v_rank.md#node-05vljp4)

<br>

