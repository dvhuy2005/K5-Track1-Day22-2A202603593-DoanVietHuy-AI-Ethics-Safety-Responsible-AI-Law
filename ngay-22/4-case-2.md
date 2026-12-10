# 4 · Case study 2 — International Baccalaureate điều chỉnh điểm tháng 5/2020

## Brief Case

| Mục | Nội dung |
|---|---|
| 1. Tổ chức / sản phẩm AI | International Baccalaureate (IB); mô hình thống kê tính điểm DP/CP khi không thi. Nguồn xác nhận có mô hình và dữ liệu lịch sử, nhưng không nêu mô hình machine learning. |
| 2. Thời gian, địa điểm / bối cảnh | Kỳ thi IB tháng 5/2020 trên toàn cầu bị hủy do COVID-19. Kết quả đầu công bố tháng 7, IB công bố điều chỉnh ngày 17/08/2020 [1][2]. |
| 3. AI được dùng để làm gì | Kết hợp bài làm nội bộ đã được chấm, điểm giáo viên dự đoán và dữ liệu lịch sử về quan hệ của hai loại điểm ở từng trường để tính điểm cuối khi không có bài thi [2]. |
| 4. Vấn đề hoặc sự kiện đáng chú ý | **Đã xảy ra:** sau khi trường, học sinh và gia đình phản ánh, IB mở quy trình xem lại và điều chỉnh quy tắc tính điểm; học sinh đủ điều kiện được lấy điểm bài làm nội bộ làm điểm môn, không ai bị hạ điểm vì thay đổi này [1]. |
| 5. Số liệu có nguồn | Kỳ tháng 5/2020 có **174.360 thí sinh** DP/CP trên toàn cầu [3]; đây là **quy mô kỳ thi**, không phải số người bị chấm sai. IB ghi số điểm 7 giáo viên dự đoán tăng **35,4%** và số điểm 6–7 dự đoán tăng **17,5%** so với trước [1]; đây là đầu vào mà IB nêu khi giải thích mô hình, không phải tỷ lệ học sinh chịu hại. |
| 6. Nguồn | [1] *May 2020 Diploma Programme and Career-related Programme Results Adjustment FAQ* · International Baccalaureate · thông báo 17/08/2020, truy cập 10/12/2026 · https://www.ibo.org/globalassets/new-structure/assessment/pdfs/m20_faq_english.pdf <br> [2] *Diploma Programme Statistical Bulletin, May 2020 (Final)* · International Baccalaureate · bản kết quả tháng 5/2020, truy cập 10/12/2026 · https://ibo.org/contentassets/bc850970f4e54b87828f83c7976a4db6/dp-statistical-bulletin-may-2020-final-en.pdf <br> [3] *More than 170,000 students across the world receive IB results* · International Baccalaureate · 05/07/2021 · https://www-prod.ibo.org/news/news-list/more-than-170000-students-across-the-world-receive-ib-results/ |
| 7. Phân biệt bằng chứng và nhận định | **Đã xác nhận:** mô hình dùng bài nội bộ, dự đoán giáo viên và dữ liệu lịch sử; IB mở review rồi điều chỉnh điểm [1][2]. **Nhận định của tôi:** cần một đường phúc khảo hiệu quả trước khi điểm ảnh hưởng tuyển sinh. **Chưa có bằng chứng:** số học sinh thật sự bị hạ điểm sai, số người mất cơ hội đại học, mô hình có dùng machine learning hay không. |

## Harm Map Worksheet

| Trường | Phân tích của tôi |
|---|---|
| 1. High risk moment | Khi kết quả IB tháng 7/2020 dựa trên mô hình được gửi tới học sinh và có thể được dùng cho tuyển sinh, **trước** điều chỉnh 17/08 [1][2]. |
| 2. Stakeholder bị ảnh hưởng | Học sinh, gia đình, giáo viên và trường, bộ phận tuyển sinh đại học (không dùng mô hình nhưng ra quyết định dựa trên điểm). |
| 3. Failure mode | **Tin AI quá mức / over reliance** là **nguy cơ phân tích**: điểm mô hình có thể được coi là cuối cùng trước khi có review. Căn cứ hạn chế: IB xác nhận đã nhận phản ánh, mở review và sửa điểm [1]. Nguồn không chứng minh người dùng cụ thể đã bỏ kiểm tra. |
| 4. Layer bắt đầu lỗi | **Chưa đủ dữ liệu. Giả thuyết: lớp model/quy tắc tính điểm**, vì IB nói phải sửa quy tắc để cho bài nội bộ quyết định điểm trong một số trường hợp [1]; chưa có phân tích kỹ thuật chứng minh một mô-đun cụ thể gây lỗi. |
| 5. Harm xảy ra là gì? | **Đã xảy ra:** trường, học sinh và gia đình phản ánh kết quả; IB phải vận hành thêm review và điều chỉnh [1]. **Nguy cơ chưa đo:** học sinh có thể lo lắng hoặc bị ảnh hưởng cơ hội tuyển sinh; nhân viên trường/đại học có thể phải xử lý lại điểm. |
| 6. Harm lens | **Opportunity loss** (nguy cơ với học sinh) và tổn hại lòng tin vào đánh giá. |
| 7. Severity | **Chưa đủ dữ liệu để đánh giá** mức hại thực tế cho từng học sinh hoặc việc mất chỗ đại học; nguồn chỉ xác nhận có điều chỉnh [1]. |
| 8. Scale | **174.360 thí sinh** của kỳ tháng 5/2020 [3] là số người thuộc phạm vi hệ thống, **không phải** số người bị ảnh hưởng xấu. **Chưa đủ dữ liệu để đánh giá** quy mô người thực sự chịu hại. |
| 9. Probability | **Chưa đủ dữ liệu để đánh giá** tỷ lệ học sinh có điểm sai hoặc bị mất cơ hội; tỷ lệ tăng điểm giáo viên dự đoán [1] không phải xác suất chịu hại. |
| 10. Frequency | Nguồn ghi một đợt công bố kết quả tháng 7 và một đợt điều chỉnh ngày **17/08/2020** [1][2]. **Chưa đủ dữ liệu để đánh giá** tần suất lỗi trên từng học sinh hoặc kỳ thi khác. |
| 11. Vì sao? | Nguồn [1][2] xác nhận việc điều chỉnh nhưng không công bố trong các tài liệu này số trường hợp bị hạ sai hay hậu quả tuyển sinh. Vì vậy không suy từ quy mô kỳ thi [3] sang quy mô tổn hại. |
