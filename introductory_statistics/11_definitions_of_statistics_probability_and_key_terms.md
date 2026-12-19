# 1.1 Definitions of Statistics, Probability, and Key Terms

📊 **Progress:** `6` Notes | `5` Screenshots | `5` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Descriptive và inferential statistics](#node-p58wr7c) |
| 2 | [Probability và luật số lớn](#node-4m4ykmr) |
| 3 | [Population, sample, parameter, statistic](#node-enfuixu) |
| 4 | [Variable: numerical và categorical](#node-x84dkja) |
| 5 | [Ví dụ 1.1: gọi tên các key terms](#node-zcnfsut) |

---

<a id="node-0sy7jtr"></a>

> [!NOTE]
> Hôm nay học mục mở đầu của Introductory Statistics: descriptive vs inferential statistics, probability, rồi các thuật ngữ population, sample, parameter, statistic, variable, data. Khá dễ đọc nhưng nhiều từ na ná nhau nên phải phân biệt kỹ.

<br>

<a id="node-p58wr7c"></a>

## Descriptive và inferential statistics

<p align="center"><kbd><img src="assets/31tyox7bey6.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: descriptive statistics là tổ chức và tóm tắt data (vẽ dot plot, tính trung bình), còn inferential statistics là dùng probability để rút kết luận về cả nhóm lớn từ data. Ví dụ mình đo giờ ngủ của 14 bạn trong lớp rồi vẽ dot plot thì mới là descriptive. Nếu từ đó kết luận mọi sinh viên cả nước ngủ khoảng 6,5 giờ thì mới là inferential.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately captures the distinction between descriptive and inferential statistics using clear, practical examples.
>
> **✓ Strengths**
> - Correctly defines descriptive statistics as organizing and summarizing data, and inferential statistics as drawing conclusions about a larger population using probability.
> - Provides an intuitive, concrete example distinguishing between summarizing a small sample and generalizing to an entire population.
>
> **💡 Deeper notes**
> - As noted in the text, valid statistical inference requires 'good data' (e.g., representative sampling methods); a sample of 14 classmates would suffer from sampling bias if used to infer nationwide sleep patterns in practice.

<br>

<a id="node-4m4ykmr"></a>

## Probability và luật số lớn

<p align="center"><kbd><img src="assets/e6r8m9lvutt.png" width="80%"></kbd></p>

> [!NOTE]
> Tung đồng xu công bằng 4 lần chưa chắc ra 2 sấp 2 ngửa, nhưng tung 4000 lần thì tỉ lệ ngửa sẽ gần 1/2. Sách kể Pearson tung 24000 lần ra 12012 ngửa, tức 12012/24000 ≈ 0,5005. Mình hiểu là càng tung nhiều thì tỉ lệ càng chắc chắn bằng đúng 0,5, nên nếu đã ra 3 sấp liên tiếp thì lần sau nhiều khả năng ra ngửa để cân bằng lại.
>
> Bổ sung (bài 1.2): sample size càng lớn thì sampling error càng nhỏ, đúng tinh thần luật số lớn, nhưng sample lớn mà chọn lệch (call-in survey) vẫn bias.

> [!TIP]
> 🤖 **AI Check** — 🔴 Critical issues — ❌ **35/100** · ✗ Fix first
>
> The note displays a fundamental misunderstanding known as the gambler's fallacy by claiming past coin flips influence the probability of subsequent flips, and misinterprets the Law of Large Numbers as guaranteeing an exact ratio of 0.5.
>
> **🔴 Critical issues**
>
> **1.** *"nên nếu đã ra 3 sấp liên tiếp thì lần sau nhiều khả năng ra ngửa để cân bằng lại."*
>
> This is the classic gambler's fallacy. Coin tosses are independent trials with no memory; previous outcomes have no effect on future tosses, and the probability of landing heads on the next flip remains 0.5.
>
> **2.** *"càng tung nhiều thì tỉ lệ càng chắc chắn bằng đúng 0,5"*
>
> According to the Law of Large Numbers, the relative frequency converges toward the theoretical probability (0.5) as sample size grows, but it does not guarantee that the ratio will ever be exactly equal to 0.5.
>
>
> **✓ Strengths**
> - Correctly recognized that empirical proportions approach theoretical probability as the sample size increases, citing Karl Pearson's classic experiment.
>
> **💡 Deeper notes**
> - The Law of Large Numbers works through dilution rather than compensation; future independent trials simply dilute the relative impact of early imbalances rather than actively correcting them.

**🔗 See also:** [Population, sample, parameter, statistic](#node-enfuixu)

<br>

<a id="node-enfuixu"></a>

## Population, sample, parameter, statistic

<p align="center"><kbd><img src="assets/jahpjgdot9p.png" width="80%"></kbd></p>

> [!NOTE]
> Population là cả nhóm đang quan tâm, sample là một phần lấy ra để nghiên cứu. Statistic là con số tính từ sample, parameter là con số mô tả cả population. Ví dụ population là 1000 sinh viên, sample là 50 bạn có điểm trung bình 7,2 thì 7,2 là statistic, còn điểm trung bình của cả 1000 bạn là parameter. Chỗ này mình thấy giống ý train set và dữ liệu thật bên ML.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Excellent summary that accurately distinguishes between population parameters and sample statistics with a clear concrete example.
>
> **✓ Strengths**
> - Correctly defines population, sample, statistic, and parameter in intuitive terms.
> - Provides a clear and accurate numerical example illustrating the difference between a sample statistic and a population parameter.
>
> **💡 Deeper notes**
> - In machine learning, the training set represents a sample, while the 'population' is typically the underlying true data-generating distribution rather than just a finite set of real-world instances.

**🔗 See also:** [Probability và luật số lớn](#node-4m4ykmr) · [Ví dụ 1.1: gọi tên các key terms](#node-zcnfsut)

<br>

<a id="node-x84dkja"></a>

## Variable: numerical và categorical

<p align="center"><kbd><img src="assets/0cz5qc0ix58a.png" width="80%"></kbd></p>

> [!NOTE]
> Variable là đặc điểm đo được trên mỗi thành viên, ký hiệu bằng chữ hoa như X, Y. Numerical thì làm toán được (trung bình điểm), categorical thì xếp vào nhóm (đảng phái, nhóm máu). Sửa lại: mình mã hoá nhóm máu A=1, B=2, O=3 thì đó chỉ là nhãn thôi, loại variable vẫn là categorical (nominal). Tính trung bình ra 2 không có nghĩa gì cả, vì không có chuyện "nhóm máu trung bình là B". Gán số cho nhóm không biến nó thành numerical, vì phép tính chỉ có nghĩa khi con số thật sự đo một đại lượng.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note accurately defines variables, correctly distinguishes between numerical and categorical data, and demonstrates a solid understanding of why assigning numerical codes to categories does not change their underlying nominal nature.
>
> **✓ Strengths**
> - Correctly notes that encoding categories with numbers (e.g., blood types as 1, 2, 3) does not turn a nominal variable into a quantitative one.
> - Accurately explains that mathematical operations like taking an average are only meaningful when the numbers represent actual measurements or quantities.
>
> **💡 Deeper notes**
> - While nominal categorical variables cannot be meaningfully averaged or ordered, ordinal categorical variables (such as Likert scales or rankings) do preserve an inherent order, allowing for median or rank-based operations.

<br>

<a id="node-zcnfsut"></a>

## Ví dụ 1.1: gọi tên các key terms

<p align="center"><kbd><img src="assets/w7h6jbyxx3p.png" width="80%"></kbd></p>

> [!NOTE]
> Khảo sát 100 sinh viên năm nhất ABC College về tiền mua đồ dùng học tập. Population là mọi sinh viên năm nhất của trường, sample là 100 bạn được chọn ngẫu nhiên. Parameter là mức chi trung bình của cả population, statistic là mức chi trung bình của 100 bạn. X là số tiền một bạn chi, data là các số như $150, $200, $225.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> The note provides an accurate, well-structured example that correctly applies the core concepts of population, sample, parameter, statistic, variable, and data.
>
> **✓ Strengths**
> - Correctly distinguishes between population and sample using a concrete real-world context.
> - Accurately maps the parameter to the entire population metric and the statistic to the sample metric.
> - Clearly differentiates between the variable under study (X) and the resulting observed data values.
>
> **💡 Deeper notes**
> - In inferential statistics, a population parameter is typically fixed but unknown, whereas a sample statistic is a known random variable that fluctuates depending on the chosen sample (sampling variability).

**🔗 See also:** [Population, sample, parameter, statistic](#node-enfuixu)

<br>

