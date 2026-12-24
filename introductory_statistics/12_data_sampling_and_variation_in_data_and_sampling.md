# 1.2 Data, Sampling, and Variation in Data and Sampling

📊 **Progress:** `4` Notes | `3` Screenshots | `4` AI Reviews

---

<a id="ban-do"></a>

### 🗺️ Bản đồ mục này

**3 note** — mục này chưa có video. Bấm tên note để nhảy tới.

| # | Ghi chú |
|:-:|:--|
| 1 | [Sample và simple random sample](#node-pb1ifal) |
| 2 | [Sinh số ngẫu nhiên để chọn mẫu](#node-ofhybrn) |
| 3 | [Stratified, cluster và systematic sample](#node-bqczowe) |

---

<a id="node-h1wwkcq"></a>

> [!NOTE]
> Hôm nay mình đọc về các cách lấy mẫu ngẫu nhiên (stratified, cluster, systematic), convenience sampling, và chuyện có hoàn lại hay không hoàn lại. Cảm nhận ban đầu là phần phân biệt các kiểu lấy mẫu hơi dễ lẫn, phải tự nghĩ ví dụ mới nhớ.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ⚠️ **85/100** · ✓ Move on
>
> Ghi chú mang tính nhật ký học tập, tóm tắt đúng phạm vi các phương pháp lấy mẫu cơ bản và nhận diện chính xác điểm dễ nhầm lẫn khi học phần này.
>
> **✓ Strengths**
> - Xác định đúng các nhóm phương pháp lấy mẫu quan trọng và việc phân biệt có hoàn lại (with replacement) hay không hoàn lại (without replacement).
> - Có chiến lược học tập tốt khi nhận biết cần liên hệ ví dụ thực tế để phân biệt rõ ràng giữa các phương pháp lấy mẫu.
>
> **💡 Deeper notes**
> - Một mẹo cốt lõi để không nhầm lẫn giữa stratified (phân tầng) và cluster (chùm): Stratified lấy mẫu từ TẤT CẢ các tầng (nội bộ tầng đồng nhất, các tầng khác biệt nhau), trong khi Cluster chọn NGẪU NHIÊN một số chùm (nội bộ chùm đa dạng như một tiểu quần thể, các chùm tương đương nhau).

<br>

<a id="node-pb1ifal"></a>

## Sample và simple random sample

<p align="center"><kbd><img src="assets/2w5xuxl9ial.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: không thể hỏi cả population vì quá tốn kém hoặc gần như bất khả thi, nên mình lấy một sample.
>
> \- Sample phải có đặc điểm giống population mà nó đại diện. Để làm được vậy người ta dùng random sampling, tức là mỗi thành viên ban đầu có cơ hội được chọn bằng nhau.
>
> \- Simple random sample là cách dễ mô tả nhất: mọi nhóm n người đều có khả năng được chọn như nhau, nghĩa là mọi mẫu cùng cỡ có cơ hội ngang nhau.
>
> \- Ví dụ mình tự nghĩ: lớp mình có 40 bạn, muốn chọn 5 bạn đi khảo sát thì ghi tên vào giấy, bỏ vào hộp, xóc đều rồi bốc 5 lá. Giống chuyện Lisa bỏ 31 cái tên vào mũ rồi bốc 3 tên.
>
> \- Cách hiện đại hơn là gán cho mỗi người một số ID hai chữ số rồi dùng máy tính sinh số ngẫu nhiên.
>
> \- Mình nghĩ nếu ai cũng có cơ hội bằng nhau thì mẫu chắc chắn sẽ đại diện tốt cho population. Mình chưa chắc điều này có đúng khi mẫu rất nhỏ không, vì sách cũng nói mỗi mẫu vẫn có thể khác nhau.

> [!TIP]
> 🤖 **AI Check** — 🟡 Minor issues — ✅ **90/100** · ✓ Move on
>
> Ghi chú thể hiện khả năng tiếp thu và tóm tắt bài học rất tốt, biết tự lấy ví dụ áp dụng thực tế. Chỉ cần làm rõ thêm rằng chọn mẫu ngẫu nhiên không đảm bảo mẫu luôn chắc chắn đại diện hoàn hảo cho quần thể do tồn tại sai số lấy mẫu.
>
> **🟡 Minor issues**
>
> **1.** *"Mình nghĩ nếu ai cũng có cơ hội bằng nhau thì mẫu chắc chắn sẽ đại diện tốt cho population."*
>
> Chọn mẫu ngẫu nhiên chỉ giúp loại bỏ sai lệch có hệ thống (bias) chứ không đảm bảo 'chắc chắn' mẫu luôn đại diện hoàn hảo cho tổng thể, vì luôn tồn tại biến thiên ngẫu nhiên (sampling variability/error) giữa các lần lấy mẫu.
>
>
> **✓ Strengths**
> - Nắm chuẩn định nghĩa cốt lõi của Simple Random Sample: mọi nhóm có cùng kích thước n đều có cơ hội được chọn như nhau.
> - Tự xây dựng được ví dụ bốc thăm tương đương và liên hệ chính xác phương pháp dùng ID ngẫu nhiên.
>
> **💡 Deeper notes**
> - Hiện tượng biến thiên do chọn mẫu (sampling variability) giải thích cho nghi vấn của bạn: cỡ mẫu càng nhỏ thì xác suất sai lệch so với tổng thể càng lớn, và các mẫu cùng cỡ vẫn sẽ cho ra các ước lượng hơi khác nhau.

**🔗 See also:** [Population, sample và vì sao phải lấy mẫu](./11_definitions_of_statistics_probability_and_key_terms.md#node-3ib5wgi) · [Stratified, cluster và systematic sample](#node-bqczowe)

<br>

<a id="node-ofhybrn"></a>

## Sinh số ngẫu nhiên để chọn mẫu

<p align="center"><kbd><img src="assets/cwfhobz0hb7.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: sau khi gán ID 00 đến 30 cho cả lớp, Lisa dùng máy tính sinh các số ngẫu nhiên rồi đọc từng nhóm hai chữ số để tìm người được chọn.
>
> \- Ví dụ số 0.94360 được đọc thành 94, 43, 36, 60. Số nào không nằm trong khoảng 00 đến 30 thì bỏ qua, như 94 hay 99.
>
> \- Số 0.14669 chứa 14 nên chọn Macierz. Số 14 lặp lại ở lần sau thì không lấy lại, vì mỗi người chỉ được chọn một lần. Sau đó đến 05 (Cuningham) và 04 (Cuarismo).
>
> \- Sách cũng chỉ cách dùng lệnh randInt trên máy tính, ví dụ randInt(0, 30, 3) sinh ba số một lần.
>
> \- Mình thấy đây là cách làm cho việc chọn không phụ thuộc cảm tính của người chọn. Nó cũng giống việc lấy ngẫu nhiên index trong code khi chia dữ liệu train và test của machine learning.
>
> \- Mình chưa rõ vì sao phải bỏ số lặp. Mình đoán là để mẫu đủ 3 người khác nhau.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **95/100** · ✓ Move on
>
> Ghi chú rất tốt, nắm vững toàn bộ quy trình chọn mẫu ngẫu nhiên đơn giản từ việc tách cặp số, lọc khoảng giá trị đến thao tác trên máy tính cầm tay.
>
> **✓ Strengths**
> - Nắm chính xác cách tách các nhóm hai chữ số từ số thập phân ngẫu nhiên và điều kiện lọc số (nằm ngoài khoảng 00–30 thì loại bỏ).
> - Hiểu đúng bản chất của phương pháp chọn ngẫu nhiên không thiên vị và liên hệ thực tế rất tốt với việc chia tập train/test trong machine learning.
> - Phỏng đoán chính xác lý do bỏ số lặp là để chọn đủ 3 cá thể phân biệt vào nhóm.
>
> **💡 Deeper notes**
> - Khái niệm bỏ số lặp trong thống kê được gọi là 'chọn mẫu không hoàn lại' (sampling without replacement), đảm bảo mỗi cá thể chỉ xuất hiện tối đa một lần trong nhóm mẫu.
> - Lưu ý thêm một điều kiện trong đề bài: 'Each random number may only contribute one class member' — tức là mỗi số ngẫu nhiên sinh ra chỉ lấy tối đa 1 người, nếu phía sau còn cặp số hợp lệ khác thì vẫn phải bỏ qua để chuyển sang số ngẫu nhiên tiếp theo.

**🔗 See also:** [Data là vector, model, learning *(Mathematics for Machine Learning)*](../mathematics_for_machine_learning/1_introduction_and_motivation.md#node-p352cjp)

<br>

<a id="node-bqczowe"></a>

## Stratified, cluster và systematic sample

<p align="center"><kbd><img src="assets/qmwfqvexse9.png" width="80%"></kbd></p>

> [!NOTE]
> Hiểu thế này: ngoài simple random còn ba cách lấy mẫu có yếu tố ngẫu nhiên.
>
> \- Stratified: chia population thành các nhóm gọi là strata, rồi lấy số người tỉ lệ từ mỗi nhóm bằng simple random. Ví dụ chia sinh viên theo khoa rồi lấy theo tỉ lệ.
>
> \- Cluster: chia thành các cluster rồi chọn ngẫu nhiên vài cluster. Cluster khác stratified: ở cluster mình chỉ chọn ngẫu nhiên vài cluster rồi lấy TOÀN BỘ người trong các cluster được chọn, các cluster còn lại bỏ hẳn; còn stratified thì lấy một phần người từ TẤT CẢ các nhóm.
>
> \- Systematic: chọn ngẫu nhiên điểm bắt đầu rồi lấy mỗi người thứ n. Ví dụ danh bạ 20,000 số, cần 400 tên thì lấy cách mỗi 50 tên. Cách này hay được dùng vì đơn giản.
>
> \- Ví dụ mình nghĩ: lớp có 5 tổ, stratified là bốc vài bạn ở mỗi tổ để mẫu có đủ tổ nào cũng có đại diện.
>
> \- Về mục đích: stratified dùng để tăng độ chính xác và đảm bảo nhóm nhỏ cũng có đại diện (các nhóm khác nhau nhiều, trong mỗi nhóm giống nhau); cluster dùng để giảm chi phí đi lại, tổ chức thu thập (mỗi cụm như một quần thể thu nhỏ). Ví dụ lớp có 5 tổ: cluster là bốc ngẫu nhiên 2 tổ rồi hỏi cả hai tổ đó.

> [!TIP]
> 🤖 **AI Check** — 🟢 Pass — ✅ **100/100** · ✓ Move on
>
> Ghi chú nắm rất chắc và chính xác bản chất của ba phương pháp chọn mẫu (stratified, cluster, systematic), đồng thời phân biệt sâu sắc sự khác nhau về bản chất và mục đích ứng dụng giữa stratified và cluster sampling.
>
> **✓ Strengths**
> - So sánh xuất sắc sự khác biệt cốt lõi giữa stratified (chọn một phần từ TẤT CẢ các nhóm) và cluster (chọn TẤT CẢ các thành viên từ MỘT VÀI cụm được chọn ngẫu nhiên).
> - Bổ sung chính xác đặc điểm nâng cao về tính đồng nhất/dị thể: stratified yêu cầu bên trong nhóm giống nhau và giữa các nhóm khác nhau, còn cluster thì mỗi cụm đóng vai trò như một quần thể thu nhỏ.
>
> **💡 Deeper notes**
> - Trong phương pháp chọn mẫu hệ thống (systematic sampling), cần lưu ý danh sách không được có tính chu kỳ (periodicity) trùng với bước nhảy k, vì điều này có thể dẫn đến sai lệch mẫu nghiêm trọng.
> - Trong thực tế, stratified sampling còn có dạng lấy mẫu không theo tỷ lệ (disproportionate stratified sampling) nhằm phân tích sâu hơn các phân nhóm rất nhỏ trong quần thể.

**🔗 See also:** [Statistic và parameter: ước lượng và giá trị thật](./11_definitions_of_statistics_probability_and_key_terms.md#node-vrw0gvm) · [Sample và simple random sample](#node-pb1ifal)

<br>

