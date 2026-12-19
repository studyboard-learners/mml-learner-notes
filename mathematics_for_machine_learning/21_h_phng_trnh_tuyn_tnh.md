# 2.1 Hệ phương trình tuyến tính

📊 **Progress:** `6` Notes | `3` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Dạng tổng quát của hệ phương trình tuyến tính](#node-u9xkowo) |
| 2 | [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](#node-3okju6b) |
| 3 | [Nhìn hình học: các đường cắt nhau](#node-giqbbz3) |
| 4 | [Viết gọn thành tổ hợp các vector cột](#node-9qwhgli) |
| 5 | [Liên hệ với regression](#node-psz61p6) |

---

<a id="node-jehnpfi"></a>

> [!NOTE]
> Hôm nay học mục mở đầu của Linear Algebra: hệ phương trình tuyến tính, có thể vô nghiệm, đúng một nghiệm hoặc vô số nghiệm, và cách nhìn hình học là các đường/mặt phẳng cắt nhau. Cảm giác khá quen từ cấp 3 nhưng cách viết dạng vector, ma trận mới là thứ dẫn tới ML.

<br>

<a id="node-u9xkowo"></a>

## Dạng tổng quát của hệ phương trình tuyến tính

<p align="center"><kbd><img src="assets/6ft7hsti9h6.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: có $m$ phương trình, $n$ ẩn, dạng $a_{i1}x_1 + \dots + a_{in}x_n = b_i$ với $i=1,\dots,m$. Một nghiệm là bộ $(x_1,\dots,x_n)\in\mathbb{R}^n$ thoả mãn TẤT CẢ phương trình cùng lúc. Ví dụ nhỏ tự nghĩ: $x_1+x_2=3$ và $x_1-x_2=1$ cho nghiệm $(2,1)$. Ví dụ nhà máy trong sách: $a_{ij}$ là lượng tài nguyên $R_i$ cần cho một đơn vị sản phẩm $N_j$.

**🔗 See also:** [Ba cách nhìn một vector](./1_introduction_and_motivation.md#node-63bxv7e) · [Viết gọn thành tổ hợp các vector cột](#node-9qwhgli) · [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](./22_matrices.md#node-6som0vo) · [Ba phép biến đổi sơ cấp và dạng bậc thang](./23_gii_h_phng_trnh_tuyn_tnh.md#node-n1k2y2r)

<br>

<a id="node-3okju6b"></a>

### Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm

<p align="center"><kbd><img src="assets/uxxvyuazp4.png" width="80%"></kbd></p>

> [!NOTE]
> Qua 3 ví dụ (2.4), (2.5), (2.6) của sách: (2.4) cộng hai phương trình đầu ra $2x_1+3x_3=5$ mà phương trình 3 nói $=1$ nên mâu thuẫn, vô nghiệm. (2.5) ra đúng nghiệm $(1,1,1)$. (2.6) có phương trình 3 bằng (1)+(2) nên thừa, còn lại biến tự do $x_3=a$ và vô số nghiệm. Hiểu thế này: cứ hệ có nhiều ẩn hơn phương trình thì chắc chắn vô số nghiệm, vì còn biến tự do.
>
> Bổ sung (bài 2.3): ba kết cục này đọc được từ dạng bậc thang: có dòng $0=c$ với $c\neq 0$ thì vô nghiệm, không có biến tự do thì một nghiệm, còn có biến tự do thì vô số nghiệm.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **55/100** · ✗ Fix first
>
> You analyzed the three textbook examples well, but the final generalization is incorrect: an underdetermined system (more unknowns than equations) can still be inconsistent and have no solution at all.
>
> **🔴 Critical issues**
>
> **1.** *"cứ hệ có nhiều ẩn hơn phương trình thì chắc chắn vô số nghiệm, vì còn biến tự do."*
>
> A linear system with more unknowns than equations ($n > m$) cannot have a unique solution, but it does NOT guarantee infinitely many solutions. If the equations are contradictory (e.g., $x_1 + x_2 + x_3 = 1$ and $x_1 + x_2 + x_3 = 2$), the system is inconsistent and has no solution. It only has infinitely many solutions if it is consistent.
>
>
> **✓ Strengths**
> - Correctly verified the inconsistency in example (2.4) by identifying the contradiction.
> - Accurately recognized the redundant equation and the presence of a free variable leading to infinitely many solutions in example (2.6).
>
> **💡 Deeper notes**
> - A system with fewer equations than unknowns ($m < n$) is called underdetermined. Its solution set can either be empty (no solution) or infinite, but it can never have a unique solution. It is guaranteed to have infinitely many solutions only when it is known to be consistent (e.g., homogeneous systems $Ax = 0$, where the trivial solution $x=0$ always exists).

**🔗 See also:** [Nhìn hình học: các đường cắt nhau](#node-giqbbz3) · [Liên hệ với regression](#node-psz61p6) · [Inverse và điều kiện $a_{11}a_{22}-a_{12}a_{21}\neq 0$](./22_matrices.md#node-c0jcrpt) · [Nghiệm riêng + nghiệm của $A\mathbf{x}=\mathbf{0}$](./23_gii_h_phng_trnh_tuyn_tnh.md#node-6il31ng) · [Biến cơ bản, biến tự do và điều kiện có nghiệm](./23_gii_h_phng_trnh_tuyn_tnh.md#node-cejqigq) · [Zeros, y-intercept và vertical line test *(Calculus Volume 1)*](../calculus_volume_1/nh_ngha_function_domain_v_range.md#node-u3inlr2)

<br>

<a id="node-giqbbz3"></a>

## Nhìn hình học: các đường cắt nhau

<p align="center"><kbd><img src="assets/3vmniouy0sr.png" width="80%"></kbd></p>

> [!NOTE]
> Với 2 ẩn, mỗi phương trình là một đường thẳng trên mặt phẳng $x_1x_2$, nghiệm là giao của các đường. Hai đường cắt nhau cho 1 điểm, song song thì rỗng, trùng nhau thì cả đường. Ví dụ tự nghĩ: $x_2=1$ và $x_1=2$ cắt nhau tại $(2,1)$. Với 3 ẩn thì mỗi phương trình là một mặt phẳng. Chỗ này mình chưa chắc: ba mặt phẳng thì giao nhau thế nào nhỉ, chắc sách sẽ nói tiếp.

**🔗 See also:** [Ba cách nhìn một vector](./1_introduction_and_motivation.md#node-63bxv7e) · [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](#node-3okju6b)

<br>

<a id="node-9qwhgli"></a>

## Viết gọn thành tổ hợp các vector cột

> [!NOTE]
> Sách gom hệ thành $\mathbf{a}_1 x_1 + \mathbf{a}_2 x_2 + \dots + \mathbf{a}_n x_n = \mathbf{b}$ với $\mathbf{a}_j$ là cột $j$ của hệ số. Hiểu thế này: giải hệ nghĩa là hỏi $\mathbf{b}$ có viết được thành tổ hợp tuyến tính của các cột không. Ví dụ: cột $(1,1)^\top$ và $(1,-1)^\top$ nhân với $2$ và $1$ cho $(3,1)^\top$. Bước tiếp theo sẽ gói lại thành $A\mathbf{x}=\mathbf{b}$.
>
> Bổ sung (bài 2.2): cách viết này chính là $A\mathbf{x}=\mathbf{b}$, với $A$ là ma trận $m\times n$ xếp các cột $\mathbf{a}_j$ cạnh nhau, và $A\mathbf{x}$ là tổ hợp tuyến tính của các cột đó.

**🔗 See also:** [Ba cách nhìn một vector](./1_introduction_and_motivation.md#node-63bxv7e) · [Dạng tổng quát của hệ phương trình tuyến tính](#node-u9xkowo) · [$A\mathbf{x}=\mathbf{b}$ là tổ hợp các cột của $A$](./22_matrices.md#node-6som0vo)

<br>

<a id="node-psz61p6"></a>

## Liên hệ với regression

> [!NOTE]
> Sách bảo linear regression (ch.9) giải một phiên bản của bài toán sản xuất khi hệ KHÔNG giải được chính xác. Mình nghĩ ra: data thật có nhiễu nên các phương trình hay mâu thuẫn nhau, giống ví dụ (2.4), nên phải tìm nghiệm xấp xỉ. Nối với ghi chú cũ: nhãn $y\in\mathbb{R}$ của regression chính là vế phải $\mathbf{b}$.

**🔗 See also:** [Regression khác Classification ở nhãn](./1_introduction_and_motivation.md#node-ihy569h) · [Ba kết cục: vô nghiệm, một nghiệm, vô số nghiệm](#node-3okju6b)

<br>

