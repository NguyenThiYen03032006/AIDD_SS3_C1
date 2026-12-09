# Trả lời

Nếu Nam giao luôn mà không hỏi chị Linh, agent buộc phải tự đoán bốn điều: bảng tính của chị đọc những dòng nào của báo cáo, phần việc chưa giao đặt ở đâu trong báo cáo, việc đã xong mà chưa có người thì có ghi vào phần mới không, và chị cần phần này để làm gì. Bốn điều này không nằm trong mã, test, dữ liệu hay lịch sử commit của `todo-app` nên agent chỉ có thể suy diễn chứ không đọc được. Vì vậy nếu báo cáo làm ra sai ý, chỗ sai thuộc nguồn "điều người cần kết quả muốn nhưng chưa nói ra" (điều trong đầu chị Linh), chứ không phải nguồn mã hay dữ liệu của `todo-app`.
