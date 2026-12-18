# 2.3 Giải hệ phương trình tuyến tính

📊 **Progress:** `6` Notes | `3` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$](#node-6il31ng) |
| 2 | [Ba phép biến đổi sơ cấp và dạng bậc thang](#node-n1k2y2r) |
| 3 | [Biến cơ bản, biến tự do và điều kiện có nghiệm](#node-cejqigq) |
| 4 | [Minus-1 trick](#node-61j4y73) |
| 5 | [Tìm inverse bằng Gaussian elimination](#node-egta9ws) |

---

<a id="node-eeydx3v"></a>

> [!NOTE]
> Hôm nay học cách giải $A\mathbf{x}=\mathbf{b}$ một cách có hệ thống: nghiệm riêng + nghiệm tổng quát, biến đổi sơ cấp, dạng bậc thang, minus-1 trick và tìm inverse. Cảm giác ban đầu là nhiều thuật ngữ nhưng ý chính khá gọn: đưa về dạng đơn giản rồi đọc nghiệm ra.

<br>

<a id="node-6il31ng"></a>

## Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$

<p align="center"><kbd><img src="assets/75bx90uxo7d.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: để giải $A\mathbf{x}=\mathbf{b}$ sách làm 3 bước: tìm một particular solution, tìm mọi nghiệm của $A\mathbf{x}=\mathbf{0}$, rồi cộng lại thành general solution. Ví dụ số nhỏ mình tự nghĩ: $x_1+x_2=3$ có nghiệm riêng $(3,0)$, và nghiệm của vế phải $0$ là $\lambda(1,-1)$. Vậy mọi nghiệm là $(3,0)+\lambda(1,-1)$. Giống như một điểm cộng với một đường thẳng đi qua gốc. Vì hệ có nhiều ẩn hơn phương trình nên chắc chắn luôn có vô số nghiệm.

**🔗 See also:** [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](./21_h_phng_trnh_tuyn_tnh.md#node-3okju6b) · [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](./22_matrices.md#node-6som0vo) · [Nghiệm của Ax = 0 là subspace, Ax = b thì không](./24_vector_spaces.md#node-59pebz4) · [Image, kernel và rank-nullity](./27_linear_mappings.md#node-9aoh9yi)

<br>

<a id="node-n1k2y2r"></a>

### Ba phép biến đổi sơ cấp và dạng bậc thang

<p align="center"><kbd><img src="assets/il0q4ei12mk.png" width="80%"></kbd></p>

> [!NOTE]
> Ba phép biến đổi: đổi chỗ hai hàng, nhân một hàng với $\lambda\neq 0$, cộng hàng này vào hàng khác. Chúng không làm đổi tập nghiệm, nên mình biến đổi ma trận mở rộng $[A\,|\,\mathbf{b}]$ cho đến khi ra row-echelon form (REF). Pivot là số khác 0 đầu tiên của mỗi hàng và luôn nằm lệch sang phải so với hàng trên, tạo thành hình bậc thang. Chỗ này mình chưa chắc: vì sao nhân với $0$ bị cấm? Chắc là vì nhân $0$ làm mất thông tin của phương trình.

**🔗 See also:** [Dạng tổng quát của hệ phương trình tuyến tính](./21_h_phng_trnh_tuyn_tnh.md#node-u9xkowo)

<br>

<a id="node-cejqigq"></a>

## Biến cơ bản, biến tự do và điều kiện có nghiệm

> [!NOTE]
> Trong ví dụ 2.6 sau khi về REF còn dòng $0=a+1$, nên hệ chỉ có nghiệm khi $a=-1$. Biến ứng với cột pivot là basic variable, các biến còn lại là free variable. Ở (2.45) thì $x_1,x_3,x_4$ là basic, $x_2,x_5$ là free. Mình hiểu là số free variable luôn bằng số ẩn trừ số phương trình ban đầu, ví dụ 5 ẩn 4 phương trình thì có đúng 1 biến tự do. Mỗi free variable cho một tham số $\lambda$ trong nghiệm tổng quát.

**🔗 See also:** [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](./21_h_phng_trnh_tuyn_tnh.md#node-3okju6b) · [Tìm basis bằng pivot column (ví dụ 2.17)](./26_basis_v_rank.md#node-05vljp4) · [Rank: cột độc lập = hàng độc lập](./26_basis_v_rank.md#node-bgegojs)

<br>

<a id="node-61j4y73"></a>

### Minus-1 trick

<p align="center"><kbd><img src="assets/5aexgm1mm6x.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: nếu $A$ đã ở reduced REF thì thêm các hàng $[0\cdots 0\;-1\;0\cdots 0]$ vào chỗ thiếu pivot để được ma trận vuông $\tilde{A}$ có đường chéo toàn $1$ hoặc $-1$. Các cột có $-1$ trên đường chéo chính là nghiệm của $A\mathbf{x}=\mathbf{0}$. Ví dụ nhỏ: $A=[1\;3]$ thêm hàng $[0\;-1]$, cột thứ hai là $(3,-1)^\top$, kiểm tra $1\cdot 3+3\cdot(-1)=0$ đúng. Sách nói các cột này tạo thành basis của kernel, mình sẽ gặp lại ở mục 2.6 và 2.7.

**🔗 See also:** [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](./22_matrices.md#node-6som0vo)

<br>

<a id="node-egta9ws"></a>

## Tìm inverse bằng Gaussian elimination

> [!NOTE]
> Để tìm $A^{-1}$ thì viết $[A\,|\,I_n]$ rồi khử về reduced REF thành $[I_n\,|\,A^{-1}]$. Ví dụ $A=\begin{bmatrix}2&0\\0&1\end{bmatrix}$: nhân hàng 1 với $\tfrac12$ là xong, $A^{-1}=\begin{bmatrix}\tfrac12&0\\0&1\end{bmatrix}$. Nó nối với công thức inverse $2\times2$ hôm trước. Sách còn nói $x=(A^\top A)^{-1}A^\top b$ giải được mọi hệ $A\mathbf{x}=\mathbf{b}$ mà không cần $A$ vuông, nên mình nghĩ lúc nào cũng dùng công thức này được.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **50/100** · ✗ Fix first
>
> You correctly understand finding matrix inverses via Gauss-Jordan elimination, but assuming $(A^\top A)^{-1}A^\top b$ can always be used to solve any system is a major misconception.
>
> **🔴 Critical issues**
>
> **1.** *"Sách còn nói x=(A^\top A)^{-1}A^\top b giải được mọi hệ A\mathbf{x}=\mathbf{b}$ mà không cần A vuông, nên mình nghĩ lúc nào cũng dùng công thức này được."*
>
> This formula cannot always be used. First, $A^\top A$ is invertible if and only if $A$ has full column rank, meaning it fails for rank-deficient matrices and underdetermined systems ($m < n$). Second, when the system is inconsistent, this yields a least-squares approximation minimizing $\|Ax - b\|_2$, not an exact solution to $Ax = b$.
>
>
> **✓ Strengths**
> - Correctly applies Gauss-Jordan elimination on the augmented matrix $[A\mid I]$ to find the inverse of an elementary diagonal matrix.
>
> **💡 Deeper notes**
> - For underdetermined systems ($m < n$) with full row rank, the minimum-norm exact solution uses the right pseudo-inverse $x = A^\top (A A^\top)^{-1} b$ rather than $(A^\top A)^{-1}A^\top b$.

**🔗 See also:** [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](./22_matrices.md#node-c0jcrpt)

<br>

