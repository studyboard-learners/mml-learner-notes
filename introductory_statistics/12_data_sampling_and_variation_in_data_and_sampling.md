# 1.2 Data, Sampling, and Variation in Data and Sampling

📊 **Progress:** `6` Notes | `5` Screenshots | `6` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**5 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Simple random sample và bảng số ngẫu nhiên](#node-bdra1ps) |
| 2 | [Stratified và cluster: chọn trong nhóm hay chọn cả nhóm](#node-fdl0bhy) |
| 3 | [Systematic sample: bước nhảy mỗi n phần tử](#node-il2z3ed) |
| 4 | [Có hoàn lại hay không: 9/25 và 9/24](#node-k1jyurz) |
| 5 | [Variation in samples: hai sample khác nhau đều không sai](#node-in3f4ku) |

---

<a id="node-4xkf7yv"></a>

> [!NOTE]
> Hôm nay học các cách lấy mẫu (simple random, stratified, cluster, systematic, convenience), sampling bias và variation giữa các sample. Phần phân biệt stratified với cluster hơi dễ lẫn, còn ý 'sample khác nhau mà đều đúng' thì khá hay.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú tóm tắt tốt các phương pháp lấy mẫu và nhận diện chính xác điểm dễ gây nhầm lẫn giữa stratified và cluster sampling.
>
> **✓ Strengths**
> - Nắm bắt đầy đủ danh sách các phương pháp lấy mẫu phổ biến và các khái niệm quan trọng như sampling bias và sampling variation.
> - Ý thức rõ trực giác về tính biến thiên mẫu (sampling variation) và sự khác biệt giữa các mẫu ngẫu nhiên.
>
> **💡 Deeper notes**
> - Để phân biệt stratified và cluster: Trong stratified sampling, quần thể được chia thành các tầng đồng nhất bên trong và ta lấy mẫu từ TẤT CẢ các tầng; còn trong cluster sampling, mỗi cụm là một 'tiểu quần thể' đa dạng và ta chỉ chọn ngẫu nhiên MỘT SỐ cụm để khảo sát toàn bộ (hoặc lấy mẫu tiếp bên trong cụm đó).

<br>

<a id="node-bdra1ps"></a>

## Simple random sample và bảng số ngẫu nhiên

<p align="center"><kbd><img src="assets/nuuh9f1qb5i.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: simple random sample cỡ n là mọi nhóm n người đều có cùng cơ hội được chọn, không chỉ từng người riêng lẻ. Ví dụ Lisa có 31 bạn đánh số 00 đến 30, đọc từng cặp chữ số của số ngẫu nhiên 0.14669 thì ra 14, 46, 66, 69, chỉ 14 hợp lệ. Mình thấy cách này giống hệt việc dùng random generator trong code.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ⚠️ **88/100** · ✓ Move on
>
> Ghi chú nắm rất chuẩn định nghĩa cốt lõi của mẫu ngẫu nhiên đơn giản (mọi nhóm kích thước n đều có cơ hội như nhau) và nguyên tắc lọc bỏ giá trị vượt ngưỡng, chỉ cần lưu ý cách chia cặp chữ số không được gối đầu nhau.
>
> **🟡 Minor issues**
>
> **1.** *"đọc từng cặp chữ số của số ngẫu nhiên 0.14669 thì ra 14, 46, 66, 69"*
>
> Khi tách các số có 2 chữ số từ chuỗi số ngẫu nhiên, cần lấy các khối không trùng lặp/rời nhau (14, 66, còn thừa số 9) thay vì lấy theo cửa sổ trượt gối đầu (14, 46, 66, 69). Việc lấy gối đầu sẽ làm các số liên tiếp bị phụ thuộc vào nhau, làm mất tính ngẫu nhiên độc lập.
>
>
> **✓ Strengths**
> - Phân biệt chính xác định nghĩa của mẫu ngẫu nhiên đơn giản: mọi mẫu kích cỡ n đều có cùng xác suất được chọn, chứ không chỉ dừng ở việc từng cá thể có cơ hội như nhau.
> - Hiểu đúng quy tắc gán nhãn từ 00 đến 30 và loại bỏ các số vượt quá phạm vi cho phép khi chọn mẫu.
>
> **💡 Deeper notes**
> - Trong chọn mẫu ngẫu nhiên đơn giản không hoàn lại (without replacement), nếu gặp lại một số đã được chọn hợp lệ trước đó thì cũng phải bỏ qua để chọn số tiếp theo.

<br>

<a id="node-fdl0bhy"></a>

## Stratified và cluster: chọn trong nhóm hay chọn cả nhóm

<p align="center"><kbd><img src="assets/udbxzdl6gfm.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: stratified là chia population thành các strata rồi lấy một phần theo tỉ lệ từ MỖI stratum. Cluster thì chia thành cluster, bốc ngẫu nhiên vài cluster, rồi lấy TẤT CẢ người trong cluster đó. Ví dụ 100 sinh viên, mỗi khối năm lấy 25 người là stratified, còn bốc 2 khối năm rồi lấy hết là cluster. Mình thấy stratified giống chia train/val theo từng class để giữ tỉ lệ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và phân biệt chuẩn xác bản chất giữa stratified sampling và cluster sampling thông qua ví dụ thực tế và liên hệ phân chia dữ liệu trong Machine Learning.
>
> **✓ Strengths**
> - Phân biệt chính xác điểm mấu chốt: stratified lấy mẫu từ TẤT CẢ các nhóm (strata), trong khi cluster chọn ngẫu nhiên MỘT SỐ cụm rồi khảo sát toàn bộ.
> - Ví dụ phân chia 100 sinh viên theo khối năm rất trực quan, minh họa hoàn hảo hai phương pháp.
> - Liên hệ chuẩn xác với kỹ thuật Stratified K-Fold / Train-Test Split trong Machine Learning để bảo toàn tỷ lệ nhãn lớp.
>
> **💡 Deeper notes**
> - Stratified sampling không bắt buộc lúc nào cũng phải theo đúng tỉ lệ dân số (proportional); đôi khi người ta dùng lấy mẫu phân tầng không theo tỉ lệ (disproportionate) nếu một nhóm quá nhỏ cần nghiên cứu sâu.
> - Mô tả của bạn về cluster sampling tương ứng với 'single-stage cluster sampling'. Trong thực tế còn có 'multi-stage cluster sampling', tức là bốc ngẫu nhiên vài cluster rồi lại tiếp tục lấy mẫu ngẫu nhiên bên trong các cluster đó chứ không nhất thiết lấy tất cả.

<br>

<a id="node-il2z3ed"></a>

## Systematic sample: bước nhảy mỗi n phần tử

<p align="center"><kbd><img src="assets/xc2ybulrrj.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: chọn ngẫu nhiên điểm bắt đầu rồi cứ cách đều lấy một phần tử. Sách có ví dụ 20,000 số điện thoại lấy 400, nên bước nhảy là 20000/400 = 50. Mình đã nghĩ chỉ cần điểm bắt đầu ngẫu nhiên là sample luôn không bias, nhưng như vậy là sai. Sửa lại: nếu danh sách có quy luật lặp theo chu kỳ và bước nhảy k trùng hoặc là bội của chu kỳ đó, thì mẫu chỉ toàn các phần tử cùng một dạng nên bias rất nặng. Muốn tránh thì xáo trộn ngẫu nhiên danh sách trước khi lấy, hoặc dùng simple random sampling.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất chính xác và sâu sắc về phương pháp lấy mẫu hệ thống (systematic sampling), đặc biệt là việc tự nhận thức và phân tích đúng rủi ro chệch mẫu do tính chu kỳ của dữ liệu.
>
> **✓ Strengths**
> - Nắm vững định nghĩa và cách tính bước nhảy k = N/n trong phương pháp lấy mẫu hệ thống.
> - Hiểu rất rõ điểm yếu cốt lõi của lấy mẫu hệ thống khi gặp dữ liệu có tính chu kỳ (periodicity) và đưa ra giải pháp khắc phục chính xác.
>
> **💡 Deeper notes**
> - Nếu danh sách được xáo trộn ngẫu nhiên hoàn toàn trước khi chọn mẫu hệ thống, phương pháp này về mặt lý thuyết sẽ tương đương với lấy mẫu ngẫu nhiên đơn giản (Simple Random Sampling).

<br>

<a id="node-k1jyurz"></a>

## Có hoàn lại hay không: 9/25 và 9/24

<p align="center"><kbd><img src="assets/rfn5aehaglm.png" width="80%"></kbd></p>

> [!NOTE]
> Chỗ này mình chưa chắc nhưng thử hiểu: nếu population lớn thì lấy không hoàn lại gần như giống có hoàn lại, vì 999/10000 và 999/9999 đều ra 0.0999. Còn population nhỏ như 25 người, mẫu 10 thì 9/25 = 0.3600 khác 9/24 = 0.3750 rõ rệt. Cái này làm mình nhớ tới xác suất có điều kiện.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú rất tốt và chính xác, thể hiện bạn đã nắm vững trực giác về sự khác biệt giữa chọn mẫu có hoàn lại và không hoàn lại dựa trên quy mô quần thể.
>
> **✓ Strengths**
> - Hiểu chính xác rằng khi kích thước quần thể đủ lớn, lấy mẫu không hoàn lại xấp xỉ như lấy mẫu có hoàn lại.
> - Tự tính toán và chỉ ra sự chênh lệch rõ ràng về xác suất (9/25 so với 9/24) khi quần thể nhỏ.
> - Liên hệ trực giác rất đúng đắn với khái niệm xác suất có điều kiện trong lấy mẫu không hoàn lại.
>
> **💡 Deeper notes**
> - Trong thống kê thực hành, quy tắc ngón tay cái thường quy định rằng nếu kích thước mẫu n <= 0.05N (chiếm không quá 5% quần thể), việc lấy mẫu không hoàn lại có thể được xấp xỉ bằng có hoàn lại (dùng phân phối nhị thức thay cho siêu bội) mà không làm mất tính chính xác thực tế.

<br>

<a id="node-in3f4ku"></a>

## Variation in samples: hai sample khác nhau đều không sai

<p align="center"><kbd><img src="assets/rcpz9u8xlnm.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: hai bạn cùng lấy sample 500 sinh viên để đo giờ ngủ thì trung bình sẽ khác nhau, và cả hai đều đúng. Sample lớn hơn thì gần trung bình của population hơn. Ví dụ tung xúc xắc 20 lần hai đợt cho tần số khác nhau, nên việc của statistician là nhìn xuyên qua sự dao động này.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **92/100** · ✓ Move on
>
> Ghi chú nắm rất tốt bản chất của sự biến thiên mẫu (sampling variation) và quy luật số lớn. Chỉ cần lưu ý thêm về mặt thuật ngữ khi gọi các ước lượng mẫu là 'đúng'.
>
> **🟡 Minor issues**
>
> **1.** *"và cả hai đều đúng"*
>
> Cách diễn giải mang tính khẩu ngữ; trong thống kê, các trung bình mẫu là những ước lượng ngẫu nhiên hợp lệ (valid estimates) chứ không phải là giá trị chân thực (true parameter) của quần thể, nên bản chất là cả hai đều không 'sai quy trình' thay vì cả hai đều 'đúng tuyệt đối'.
>
>
> **✓ Strengths**
> - Nắm bắt chính xác hiện tượng biến thiên mẫu: hai mẫu khác nhau từ cùng một quần thể tự nhiên sẽ cho ra các số đo khác nhau.
> - Liên hệ trực quan đúng với quy luật số lớn khi chỉ ra cỡ mẫu càng lớn thì càng phản ánh sát trung bình quần thể.
>
> **💡 Deeper notes**
> - Sự dao động ngẫu nhiên này được gọi là sai số chọn mẫu (sampling variability / sampling error) và có thể định lượng được thông qua sai số chuẩn (standard error).

<br>

