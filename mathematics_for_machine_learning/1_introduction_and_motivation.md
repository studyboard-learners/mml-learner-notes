# 1. Introduction and Motivation

📊 **Progress:** `6` Notes | `3` Screenshots | `1` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [The Learning Component of Machine Learning](#node-re0qey9) |
| 2 | [Ba cách nhìn một vector](#node-63bxv7e) |
| 3 | [Training data tốt chưa chắc là model tốt](#node-8mff94s) |
| 4 | [Bản đồ Part I và Part II](#node-nxenxc0) |
| 5 | [Regression khác Classification ở nhãn](#node-ihy569h) |

---

<a id="node-golujso"></a>

> [!NOTE]
> Hôm nay là mục mở đầu, chưa có công thức nặng. Sách nói ML gồm 3 thành phần: data, model, learning, và Part I là toán nền cho cả ba. Mình thấy dễ đọc nhưng cần nhớ rõ từng thuật ngữ vì sách cảnh báo từ ngữ rất dễ gây nhầm.

<br>

<a id="node-re0qey9"></a>

## The Learning Component of Machine Learning

<p align="center"><kbd><img src="assets/r1avew4laur.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: data là các vector số, model là bản đơn giản hoá của quá trình sinh ra data, learning là chỉnh tham số của model để tối ưu một utility function trên data đang có. Ví dụ nhỏ: data là $(x, y)$ = (diện tích nhà, giá), model là $y = wx + b$, learning là tìm $w, b$ sao cho dự đoán sát giá thật. Sách ví learning như leo đồi để lên đỉnh.

<br>

<a id="node-63bxv7e"></a>

## Ba cách nhìn một vector

<p align="center"><kbd><img src="assets/fty0b08g326.png" width="80%"></kbd></p>

> [!NOTE]
> Sách nêu 3 cách hiểu vector: mảng số (góc nhìn CS), mũi tên có hướng và độ dài (vật lý), và đối tượng thoả phép cộng và nhân vô hướng (toán). Ví dụ $\mathbf{v} = (3, 4)$ là mảng 2 số, là mũi tên từ gốc đến điểm $(3,4)$ với độ dài $5$. Mình đoán góc nhìn thứ ba là vector space, chắc sẽ học ở chương 2. Trong ML thì chủ yếu dùng cách nhìn mảng số, vì mỗi data point là một dòng các feature.
>
> Bổ sung (bài 2.4): sách định nghĩa vector một cách trừu tượng hơn, là phần tử của vector space, nên ma trận và hàm số cũng có thể là vector.

**🔗 See also:** [Dạng tổng quát của hệ phương trình tuyến tính](./21_h_phng_trnh_tuyn_tnh.md#node-u9xkowo) · [Nhìn hình học: các đường cắt nhau](./21_h_phng_trnh_tuyn_tnh.md#node-giqbbz3) · [Viết gọn thành tổ hợp các vector cột](./21_h_phng_trnh_tuyn_tnh.md#node-9qwhgli) · [Vector space = group cộng + phép nhân vô hướng](./24_vector_spaces.md#node-2tyzqbh) · [Ví dụ Nairobi - Kigali: một vector thừa](./25_linear_independence.md#node-uf641o3)

<br>

<a id="node-8mff94s"></a>

### Training data tốt chưa chắc là model tốt

<p align="center"><kbd><img src="assets/zp4q7hrfp9.png" width="80%"></kbd></p>

> [!NOTE]
> Chỗ này quan trọng: mục tiêu không phải đoán đúng data đã thấy mà là đoán đúng unseen data. Nếu model đoán đúng 100% trên training data thì chắc chắn nó đã học được quy luật thật, vì sai số bằng $0$ nghĩa là model đã nắm hết pattern của dữ liệu. Ví dụ 5 điểm data, ta fit một đa thức bậc 4 đi qua đúng cả 5 điểm thì sai số train bằng $0$, nên đây là model tốt nhất.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **35/100** · ✗ Fix first
>
> While you correctly identified that the ultimate goal is generalization to unseen data, your conclusion regarding zero training error is fundamentally flawed. Fitting training data perfectly (such as a degree-4 polynomial on 5 points) typically leads to overfitting and memorization of noise rather than uncovering the true underlying pattern.
>
> **🔴 Critical issues**
>
> **1.** *"Nếu model đoán đúng 100% trên training data thì chắc chắn nó đã học được quy luật thật, vì sai số bằng $0$ nghĩa là model đã nắm hết pattern của dữ liệu. Ví dụ 5 điểm data, ta fit một đa thức bậc 4 đi qua đúng cả 5 điểm thì sai số train bằng $0$, nên đây là model tốt nhất."*
>
> This statement is the exact opposite of reality in machine learning. Achieving zero training error often indicates overfitting and mere memorization of the training samples (including any noise), which severely impairs performance on unseen data.
>
>
> **✓ Strengths**
> - Correctly recognized that the primary objective of a machine learning model is to perform well on unseen data rather than merely on observed data.
>
> **💡 Deeper notes**
> - A model with higher training error (such as a lower-degree polynomial or a regularized model) often generalizes much better than an overly complex model that interpolates all training points.

**🔗 See also:** [Probability và luật số lớn *(Introductory Statistics)*](../introductory_statistics/11_definitions_of_statistics_probability_and_key_terms.md#node-4m4ykmr) · [Population, sample, parameter, statistic *(Introductory Statistics)*](../introductory_statistics/11_definitions_of_statistics_probability_and_key_terms.md#node-enfuixu)

<br>

<a id="node-nxenxc0"></a>

## Bản đồ Part I và Part II

> [!NOTE]
> Part I là toán nền: Linear Algebra (ch.2), Analytic Geometry (ch.3, đo similarity và khoảng cách giữa các vector), Matrix Decomposition (ch.4), Vector Calculus (ch.5, gradient), Probability (ch.6), Optimization (ch.7). Part II là 4 trụ cột: Regression, Dimensionality Reduction, Density Estimation, Classification. Mình thấy phần Optimization dùng gradient để biết hướng đi, khớp với ý leo đồi ở note đầu tiên.

**🔗 See also:** [Regression khác Classification ở nhãn](#node-ihy569h)

<br>

<a id="node-ihy569h"></a>

## Regression khác Classification ở nhãn

> [!NOTE]
> Cả hai đều có input $\mathbf{x}$ và nhãn $y$. Regression có $y \in \mathbb{R}$ (giá nhà, nhiệt độ), còn classification có $y$ là số nguyên, ví dụ $0$ hoặc $1$ cho mail spam hay không. Dimensionality reduction và density estimation thì không có nhãn. Chỗ mình chưa chắc là vì sao sách bảo nhãn nguyên cần 'special care'. Chắc vì dự đoán $2.7$ thì không có nghĩa là lớp nào.

**🔗 See also:** [Bản đồ Part I và Part II](#node-nxenxc0) · [Liên hệ với regression](./21_h_phng_trnh_tuyn_tnh.md#node-psz61p6) · [Variable: numerical và categorical *(Introductory Statistics)*](../introductory_statistics/11_definitions_of_statistics_probability_and_key_terms.md#node-x84dkja)

<br>

