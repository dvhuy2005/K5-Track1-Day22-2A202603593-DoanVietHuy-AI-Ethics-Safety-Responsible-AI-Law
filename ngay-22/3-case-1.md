# 3 · Case study 1 — Ofqual và điểm A-level năm 2020

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | Ofqual và các hội đồng thi tại Anh; phương pháp **thuật toán thống kê** chuẩn hóa điểm A-level. Nguồn không xác nhận đây là mô hình machine learning. |
| 2. Thời gian, địa điểm / bối cảnh | Anh, kỳ thi hè 2020 bị hủy do COVID-19. Điểm tính được công bố ngày 13/08; ngày 17/08/2020 Ofqual đổi sang điểm giáo viên dự đoán hoặc điểm tính, lấy mức cao hơn [1]. |
| 3. AI được dùng để làm gì | Dùng thứ hạng học sinh do trường nộp, kết quả lịch sử của trường và năng lực trước đó của khóa học để chuẩn hóa điểm giáo viên dự đoán [1]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra:** nhiều điểm tính thấp hơn đánh giá của giáo viên; Ofqual phải cấp lại điểm [1]. Không thể suy ra rằng mọi điểm giáo viên đều là “điểm đúng” khi kỳ thi thực tế không diễn ra [1]. |
| 5. Số liệu có nguồn | **39% số lượt môn A-level** có điểm giáo viên cao hơn điểm tính [1]. Trong tập phân tích gồm **246.110 thí sinh**, **68%** có ít nhất một môn được nâng khi cấp điểm cuối [1]. **10,3% thí sinh** có tổng chênh lệch từ ba bậc điểm trở lên [1]. Các mẫu số khác nhau; không gọi 39% là tỷ lệ học sinh. |
| 6. Nguồn | [1] *Grading gaps in summer 2020: who was affected by differences between centre assessment grades and calculated grades?* · GOV.UK / nhóm nghiên cứu Ofqual–DfE · cập nhật 02/08/2021 · https://www.gov.uk/government/publications/evaluation-of-centre-assessment-grades-and-grading-gaps-in-summer-2020/grading-gaps-in-summer-2020-who-was-affected-by-differences-between-centre-assessment-grades-and-calculated-grades |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** công thức chuẩn hóa, tỷ lệ chênh lệch và quyết định cấp lại điểm [1]. **Nhận định của tôi:** dùng lịch sử trường cho quyết định cá nhân có nguy cơ làm người học khó giải thích và phản đối kết quả. **Chưa có bằng chứng:** một thí sinh cụ thể mất chỗ đại học vì công thức; điểm nào phản ánh đúng năng lực nếu đã thi; hệ thống dùng machine learning. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Ngày 13/08/2020, điểm **đã chuẩn hóa bằng thuật toán** được công bố như kết quả A-level cho từng thí sinh, trước đợt sửa ngày 17/08 [1]. |
| 2. Stakeholder bị ảnh hưởng | Thí sinh (người nhận điểm), gia đình, giáo viên/trường, bộ phận tuyển sinh đại học (không vận hành thuật toán nhưng dùng điểm). |
| 3. Failure mode | **Thiên lệch / fairness:** chênh lệch giữa điểm giáo viên và điểm tính liên quan đến hiệu suất lịch sử của trường [1]. Đây là rủi ro phân bổ cơ hội, **không** khẳng định nguồn đã chứng minh thuật toán kỳ thị nhóm được bảo vệ; nguồn nói phân tích tổng thể không thấy chênh lệch bảo vệ mới rõ rệt [1]. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: lớp model/quy tắc chuẩn hóa**, vì nguồn xác nhận dùng thứ hạng và thành tích lịch sử trường [1], nhưng không xác định một thành phần phần mềm riêng đã “hỏng”. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** thí sinh nhận kết quả tính thấp hơn mức giáo viên đánh giá, phải chờ cấp lại; Ofqual ghi nhận thiếu niềm tin và lo lắng [1]. **Nguy cơ:** ảnh hưởng quyết định tuyển sinh, gây thêm việc cho trường và đơn vị tuyển sinh; nguồn không đo thiệt hại cụ thể của từng bên. |
| 6. Harm lens | **Opportunity loss** (nguy cơ mất cơ hội học tiếp), cùng tổn hại lòng tin trong đánh giá. |
| 7. Severity | **Chưa đủ dữ liệu để đánh giá** mức hậu quả cuối cùng cho từng thí sinh; nguồn nói một điểm có thể quyết định cơ hội đại học, nhưng không đếm ca mất chỗ thực tế [1]. |
| 8. Scale | **39% lượt môn** có CAG cao hơn điểm tính; **68% trong 246.110 thí sinh** của mẫu phân tích có ít nhất một môn được nâng khi cấp lại [1]. Đây là quy mô chênh lệch điểm, không phải số người mất chỗ học. |
| 9. Probability | **Chưa đủ dữ liệu để đánh giá** xác suất một học sinh tương lai bị tổn hại trong hệ thống khác; tỷ lệ năm 2020 là kết quả của tình huống đặc biệt. |
| 10. Frequency | Một lần công bố điểm tính **13/08/2020** và một lần đổi chính sách **17/08/2020** được nguồn ghi nhận [1]; không đủ dữ liệu để đánh giá tần suất lặp lại của cùng lỗi. |
| 11. Vì sao? | Nguồn [1] có số liệu về **chênh lệch điểm** nên chấm Scale được; không đo hậu quả tuyển sinh của từng người hoặc xác suất tái diễn nên để trống đánh giá Severity/Probability. Phân biệt điểm giáo viên với điểm đúng khi không có bài thi thực tế. |
