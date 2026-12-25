# 1 Introduction and Motivation

📊 **Progress:** `4` Notes | `4` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Data là vector, model, learning](#node-p352cjp) |
| 2 | [Bottom-up và top-down](#node-urs7k20) |
| 3 | [Bản đồ: nền tảng và bốn trụ cột](#node-04w78cg) |

---

<a id="node-csvh6z2"></a>

> [!NOTE]
> Hôm nay đọc phần mở đầu của MML: ba thành phần của machine learning (data, model, learning) và bản đồ các chương. Chưa có công thức nặng nhưng thấy rõ vì sao phải học vector, ma trận, đạo hàm và xác suất.

<br>

<a id="node-p352cjp"></a>

## Data là vector, model, learning

<p align="center"><kbd><img src="assets/1fmzy2hn1tl.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sách coi data là vector, và có 3 cách nhìn vector: mảng số, mũi tên, hay đối tượng cộng được và nhân với số. Ví dụ một căn nhà = \[50 3 2\] (diện tích, số phòng ngủ, số tầng). Model là bản đơn giản hoá của quá trình sinh ra data. Sửa lại: training giống leo đồi để tìm đỉnh, nhưng khớp hoàn toàn trên training data chưa chắc là tốt nhất, vì model có thể học cả nhiễu (overfitting) và dự đoán kém trên data mới. Mục tiêu thật sự là model khái quát hoá tốt trên data chưa thấy, nên cần các cách như regularization hay early stopping thay vì chỉ tối đa utility function trên tập train.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn xác các góc nhìn về vector và định nghĩa mô hình từ tài liệu, đồng thời mở rộng liên hệ chính xác về bài toán tổng quát hóa (generalization) trong học máy.
>
> **✓ Strengths**
> - Tóm tắt chính xác ba góc nhìn về vector (khoa học máy tính, vật lý, toán học) kèm ví dụ trực quan dễ hiểu.
> - Hiểu đúng bản chất của model là sự đơn giản hóa quy trình sinh dữ liệu và nắm rõ mục tiêu cốt lõi là khả năng tổng quát hóa trên dữ liệu mới thay vì chỉ khớp tập train.
>
> **💡 Deeper notes**
> - Trong toán học và học máy, vector đặc trưng thường được quy ước mặc định là vector cột (column vector) thay vì vector hàng trừ khi có chú thích chuyển vị.

**🔗 See also:** [Sinh số ngẫu nhiên để chọn mẫu *(Introductory Statistics)*](../introductory_statistics/12_data_sampling_and_variation_in_data_and_sampling.md#node-ofhybrn) · [Matrix, phép cộng và phép nhân](./22_matrices.md#node-f676v16)

<br>

<a id="node-urs7k20"></a>

## Bottom-up và top-down

<p align="center"><kbd><img src="assets/2pulagiu1t5.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: bottom-up là học từ nền móng lên, top-down là bắt đầu từ bài toán thực tế rồi đào xuống kiến thức cần. Bottom-up thì dễ quên vì thiếu động lực, top-down thì nền có thể lung lay. Mình thấy mình hợp top-down hơn nên sẽ đọc Part II trước, rồi quay lại Part I khi gặp từ lạ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú tóm tắt rất chính xác bản chất và ưu/nhược điểm của hai chiến lược học (bottom-up và top-down), đồng thời đưa ra kế hoạch học tập thực tế và phù hợp.
>
> **✓ Strengths**
> - Nắm bắt chính xác định nghĩa và sự khác biệt cốt lõi giữa hai phương pháp tiếp cận bottom-up và top-down.
> - Hiểu rõ nhược điểm của bottom-up là thiếu động lực thực tế dễ dẫn đến mau quên các định nghĩa nền tảng.
> - Đưa ra chiến lược ứng dụng cụ thể và hợp lý cho việc đọc tài liệu (bắt đầu từ ứng dụng rồi tra cứu ngược lại nền tảng khi cần).
>
> **💡 Deeper notes**
> - Khi theo đuổi phương pháp top-down, cần lưu ý không bỏ qua các điều kiện tiên quyết toán học quan trọng (như tính khả nghịch, điều kiện xác định dương, chiều không gian vector) để tránh áp dụng sai mô hình trong thực tế.

<br>

<a id="node-04w78cg"></a>

## Bản đồ: nền tảng và bốn trụ cột

<p align="center"><kbd><img src="assets/9dnatmr3u6g.png" width="80%"></kbd></p>

<p align="center"><kbd><img src="assets/mo03fu4fxh.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: Part I là toán nền (linear algebra, analytic geometry, matrix decomposition, vector calculus, probability, optimization), Part II là bốn trụ cột: regression, dimensionality reduction, density estimation, classification. Ví dụ: gradient (Chapter 5) cho biết hướng đi lên đồi, dùng trong optimization (Chapter 7). Regression có nhãn y thuộc ℝ, còn dimensionality reduction và density estimation thì không có nhãn.
>
> Bổ sung (bài 2.1): hệ phương trình tuyến tính là điểm xuất phát của Chương 2, và sách nói linear regression (Chương 9) chính là giải một hệ như vậy khi nó không có nghiệm chính xác.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chính xác và đầy đủ bức tranh tổng thể của cuốn sách, liên kết tốt giữa các công cụ toán ở Phần I với 4 trụ cột học máy ở Phần II.
>
> **✓ Strengths**
> - Khái quát chuẩn xác cấu trúc 2 phần của sách Mathematics for Machine Learning gồm nền tảng toán học và 4 bài toán cốt lõi.
> - Hiểu đúng bản chất của bài toán có giám sát (regression với nhãn liên tục) và không giám sát (dimensionality reduction, density estimation không nhãn).
>
> **💡 Deeper notes**
> - Để hoàn thiện bức tranh về 4 trụ cột: Classification (phân loại) là bài toán có giám sát với nhãn rời rạc (y thuộc tập nhãn hữu hạn/phân loại), bổ sung cho Regression.

<br>

