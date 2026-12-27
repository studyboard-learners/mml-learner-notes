# 1.1 Definitions of Statistics, Probability, and Key Terms

📊 **Progress:** `4` Notes | `3` Screenshots | `3` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Statistic và parameter: ước lượng và giá trị thật](#node-vrw0gvm) |
| 2 | [Population, sample và vì sao phải lấy mẫu](#node-3ib5wgi) |
| 3 | [Variable: numerical hay categorical, và data](#node-hcwubhf) |

---

<a id="node-rdvxjyz"></a>

> [!NOTE]
> Hôm nay mình bắt đầu cuốn Introductory Statistics: statistics là gì, probability là gì, và các thuật ngữ nền như population, sample, statistic, parameter, variable, data. Cảm giác ban đầu là nhiều từ na ná nhau, phải phân biệt cho kỹ.

<br>

<a id="node-vrw0gvm"></a>

## Statistic và parameter: ước lượng và giá trị thật

<p align="center"><kbd><img src="assets/ds0u4v8cpb8.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: statistic là con số tính từ sample, còn parameter là con số mô tả cả population.
>
> \- Statistic dùng để ước lượng parameter.
>
> \- Ví dụ sách: điểm trung bình của một lớp toán là statistic, điểm trung bình của mọi lớp toán là parameter.
>
> Ví dụ mình nghĩ: điểm trung bình của 30 bạn mình hỏi là statistic, điểm trung bình thật của cả trường là parameter, mà mình không bao giờ biết chắc.
>
> \- Câu hỏi chính của thống kê là statistic ước lượng parameter chính xác đến đâu. Điều đó phụ thuộc mẫu có đại diện (representative sample) không.
>
> Mình hiểu lại rồi: mẫu lớn không tự làm statistic bằng parameter. Nếu cách lấy mẫu bị lệch (bias) thì lấy nhiều đến đâu vẫn ước lượng sai, nên mẫu đại diện quan trọng hơn mẫu to. Còn với mẫu ngẫu nhiên thì statistic chỉ tiến gần parameter khi mẫu tăng và vẫn có sai số lấy mẫu (sampling error), chỉ khi khảo sát toàn bộ quần thể (census) mới đúng hẳn.
>
> \- Sách cũng nói ở inferential statistics ta quan tâm cả hai, và sau này dùng statistic để kiểm tra parameter đã cho.
>
> Liên hệ: giống như model ước lượng hàm thật từ dữ liệu, nhưng ở đây là ước lượng một con số.
>
> Bổ sung (bài 1.2): statistic tính từ sample chỉ tốt khi sample đại diện, nên cách lấy mẫu (simple random, stratified, cluster, systematic) quyết định statistic có gần parameter hay không.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất xuất sắc, nắm bắt chính xác và sâu sắc sự khác biệt giữa statistic và parameter cùng vai trò cốt lõi của tính đại diện trong mẫu.
>
> **✓ Strengths**
> - Phân biệt chính xác giữa statistic (đặc trưng đo lường từ mẫu) và parameter (đặc trưng số học của toàn bộ tổng thể).
> - Tư duy rất tốt về việc kích thước mẫu lớn không thể bù đắp cho độ lệch (bias) nếu mẫu không mang tính đại diện.
> - Tự đưa ra ví dụ cá nhân chuẩn xác và có sự liên hệ trực giác tốt với tư duy mô hình hóa.
>
> **💡 Deeper notes**
> - Trong thống kê cổ điển (Frequentist), parameter được xem là một hằng số cố định nhưng chưa biết, trong khi statistic là một biến ngẫu nhiên thay đổi theo từng mẫu được rút ra.
> - Câu nói 'không bao giờ biết chắc' parameter là thực tế phổ biến trong nghiên cứu, dù về lý thuyết nếu thực hiện điều tra toàn diện (census) thì parameter có thể được tính chính xác hoàn toàn.

**🔗 See also:** [Stratified, cluster và systematic sample](./12_data_sampling_and_variation_in_data_and_sampling.md#node-bqczowe)

<br>

<a id="node-3ib5wgi"></a>

## Population, sample và vì sao phải lấy mẫu

<p align="center"><kbd><img src="assets/dtfw5v7ylsa.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: population là cả tập người hoặc vật mình muốn nghiên cứu, còn sample là một phần nhỏ lấy ra từ đó.
>
> \- Data là kết quả của việc lấy mẫu từ population.
>
> \- Lấy mẫu vì khám cả population thì tốn quá nhiều thời gian và tiền bạc.
>
> Ví dụ mình tự nghĩ: muốn biết trung bình một sinh viên ở lớp mình ngủ bao nhiêu tiếng, mình hỏi 30 bạn thay vì cả trường. 30 bạn đó là sample, cả trường là population.
>
> \- Sách nêu ví dụ thăm dò ý kiến bầu cử: hỏi 1,000–2,000 người để đại diện cho cả nước. Nhà sản xuất lon nước ngọt cũng chỉ kiểm một vài lon xem có đủ 16 ounce không.
>
> Chỗ mình còn chưa chắc: lấy bao nhiêu người thì đủ, và chọn thế nào thì mẫu mới đại diện được. Chắc mấy chương sau sẽ nói.
>
> Liên hệ: trong machine learning, tập training giống như một sample, còn dữ liệu thật ngoài đời là population.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác các khái niệm cốt lõi về population, sample và data, kèm theo liên hệ thực tế rất tốt.
>
> **🟡 Minor issues**
>
> **1.** *"muốn biết trung bình một sinh viên ở lớp mình ngủ bao nhiêu tiếng, mình hỏi 30 bạn thay vì cả trường. 30 bạn đó là sample, cả trường là population."*
>
> Câu chữ hơi mâu thuẫn giữa câu hỏi nghiên cứu và quần thể: nếu mục tiêu là tìm hiểu 'sinh viên ở lớp mình' thì population chỉ là lớp đó; còn nếu population là 'cả trường' thì câu hỏi phải là tìm hiểu sinh viên toàn trường (hơn nữa chỉ khảo sát 30 bạn cùng lớp sẽ dễ dẫn đến mẫu thiên vị, không mang tính đại diện cho cả trường).
>
>
> **✓ Strengths**
> - Định nghĩa súc tích, chuẩn xác về population, sample và mối liên hệ với data.
> - Nêu đúng lý do thực tế cần lấy mẫu (tiết kiệm thời gian, chi phí).
> - Liên hệ rất hay và chính xác với khái niệm training set (sample) và dữ liệu thực tế (population) trong Machine Learning.
>
> **💡 Deeper notes**
> - Để một sample phản ánh đúng population, phương pháp chọn mẫu (sampling method như lấy mẫu ngẫu nhiên - random sampling) và cỡ mẫu (sample size) là yếu tố quyết định để tránh sai số chọn mẫu (sampling bias).

**🔗 See also:** [Sample và simple random sample](./12_data_sampling_and_variation_in_data_and_sampling.md#node-pb1ifal) · [Frequency, relative và cumulative relative frequency](./13_frequency_frequency_tables_and_levels_of_measurement.md#node-guqb2xc)

<br>

<a id="node-hcwubhf"></a>

## Variable: numerical hay categorical, và data

<p align="center"><kbd><img src="assets/pvnah079dam.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: variable là một đặc điểm hay phép đo xác định được cho từng thành viên của population, thường ký hiệu bằng chữ hoa X, Y.
>
> \- Numerical variable nhận giá trị với đơn vị đều nhau, như cân nặng hay thời gian.
>
> \- Categorical variable xếp người hay vật vào một nhóm.
>
> Ví dụ sách: X là số điểm của một sinh viên toán thì là numerical, Y là đảng phái chính trị thì là categorical.
>
> Ví dụ mình nghĩ: X là số giờ ngủ mỗi đêm, Y là màu ba lô.
>
> \- Với X thì tính trung bình có nghĩa, còn với Y thì tính trung bình đảng phái là vô nghĩa.
>
> \- Data là các giá trị thực của variable, có thể là số hoặc chữ, còn datum là một giá trị đơn lẻ.
>
> Chỗ mình còn chưa chắc: variable là một giá trị hay là cả quy tắc đo, vì sách viết X là điểm của MỘT sinh viên. Mình nghĩ data là các giá trị X nhận được qua nhiều sinh viên.
>
> Bổ sung (bài 1.3): categorical data tương ứng với nominal và ordinal, còn numerical data thuộc interval hoặc ratio, nên loại variable quyết định phép thống kê nào dùng được.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác, nắm vững các khái niệm cốt lõi kèm ví dụ tự lấy phù hợp, đồng thời có câu hỏi phản tư rất sâu sắc về bản chất của biến số.
>
> **✓ Strengths**
> - Phân biệt chính xác giữa numerical variable và categorical variable cũng như khả năng thực hiện phép toán trên từng loại.
> - Tự đưa ra được ví dụ minh họa mới (số giờ ngủ và màu ba lô) hoàn toàn chuẩn xác.
> - Hiểu đúng sự khác biệt giữa data (dữ liệu số nhiều) và datum (một giá trị đơn lẻ).
>
> **💡 Deeper notes**
> - Về băn khoăn của bạn: Biến số (variable) thực chất là một đặc trưng/hàm đo lường gán một giá trị cho từng phần tử trong tổng thể (chứ không phải một giá trị cố định duy nhất). Cụm từ 'điểm của một sinh viên' mang tính đại diện; khi thu thập giá trị của biến số đó trên nhiều sinh viên, tập hợp các kết quả đó chính là data.

**🔗 See also:** [Nominal và ordinal: thang đo không tính được](./13_frequency_frequency_tables_and_levels_of_measurement.md#node-27i97hi)

<br>

