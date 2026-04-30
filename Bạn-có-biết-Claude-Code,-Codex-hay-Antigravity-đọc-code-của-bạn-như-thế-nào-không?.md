Bạn có biết Claude Code, Codex hay Antigravity đọc code của bạn như thế nào không?
Trước tiên, hãy hiểu "đọc code" thực sự có nghĩa là gì
Một codebase không phải là một tài liệu văn bản thông thường. Nó là một mạng lưới phức tạp của các mối quan hệ: hàm này gọi biến kia, module này phụ thuộc module kia, thay đổi một dòng có thể tạo ra hiệu ứng domino qua hàng chục file khác nhau mà bạn không ngờ tới.
Để thực sự "hiểu" một codebase, bạn cần làm được ba điều:
1. Biết cái gì tồn tại trong codebase đó (inventory). 
2. Biết các thành phần quan hệ với nhau như thế nào (relationships). 
3. Biết thay đổi ở đây sẽ lan rộng đến đâu (impact analysis).
Một lập trình viên senior làm việc với codebase nhiều năm có đủ cả ba. Đó là thứ người ta gọi là "domain knowledge", không thể học trong một buổi sáng.
Vậy AI coding agent hiện tại đang làm được đến đâu trong ba điều này?
Khi bạn gõ một yêu cầu vào Claude Code hay Codex, điều xảy ra bên dưới là một chuỗi các thao tác mà, nếu được mô tả trung thực , nghe có vẻ rất... bình thường.
Grep và tìm kiếm văn bản. Công cụ đầu tiên và phổ biến nhất là ripgrep: về bản chất không khác gì Ctrl+F nâng cao. Model yêu cầu tìm kiếm một keyword, nhận về danh sách các dòng code chứa keyword đó, rồi mới bắt đầu suy luận. Nếu bạn đặt tên biến không rõ nghĩa, hoặc logic được chia rải rác ở nhiều file với nhiều tên khác nhau, công cụ này gần như vô dụng.
Đọc file trực tiếp theo đường dẫn. Model đoán tên file dựa trên context, sau đó yêu cầu mở và đọc. Nếu đoán đúng thì tốt. Nếu đoán sai, nó không biết mình đang bỏ sót thứ gì, vì nó không có danh mục tổng thể.
Tree-sitter và phân tích cú pháp. Đây là bước tiến hơn,công cụ đọc code và nhận ra cấu trúc cú pháp: đây là function, đây là class, đây là import. Nhưng cú pháp và ngữ nghĩa là hai thứ khác nhau. Biết "A là một function" không có nghĩa là biết "A được gọi từ 14 chỗ khác nhau trong codebase và 3 trong số đó đang dùng kết quả của nó theo cách không ai document lại."
LSP - Language Server Protocol. Đây là cơ chế gần nhất với "hiểu code" thực sự, cho phép thực hiện các thao tác như "go to definition", "find all references", "hover để xem kiểu dữ liệu". Claude Code có tích hợp LSP ở mức độ nhất định. Tốt hơn nhiều so với grep. Nhưng LSP vẫn hoạt động theo kiểu point-to-point: tôi hỏi về A, nó trả lời về A, không cung cấp cái nhìn toàn cục về toàn bộ dependency graph.
Vậy thì vấn đề thực sự nằm ở đâu?
Model không có sẵn một bản đồ của codebase. Nó xây dựng hiểu biết từng mảnh một, theo từng câu hỏi, theo từng task.
Với codebase nhỏ vài chục file, điều này không phải vấn đề lớn.
Với codebase thực tế của một doanh nghiệp, vài trăm đến vài nghìn file, nhiều năm lịch sử, nhiều team đã qua, đây là điểm gãy. Model bắt đầu đưa ra các gợi ý nghe có vẻ hợp lý nhưng thiếu context. Sửa một bug mà không biết mình vừa tạo ra ba bug khác ở nơi khác. Tự tin đề xuất refactor một function mà không biết function đó đang được dùng theo một cách hoàn toàn khác ở một nhánh code không ai nhìn đến.
(Đây là phần dễ gây tranh cãi nhưng là nhận định cá nhân của mình) Phần lớn các demo ấn tượng của AI coding agent được thực hiện trên các codebase nhỏ, sạch, được thiết kế để demo tốt. Khi áp dụng vào codebase thực tế của doanh nghiệp, hiệu quả giảm mạnh và phần lớn các công ty đang âm thầm chịu đựng điều này thay vì nói ra.
Bài toán cần giải là gì?
Câu trả lời không phải là model thông minh hơn. Opus 4.6 hay 4.7 tất cả đều đã đủ thông minh để làm tốt nếu có đủ context.
Vấn đề là context. Cụ thể hơn, vấn đề là làm thế nào để cung cấp cho model một bản đồ toàn diện, chính xác, và cập nhật của codebase trước khi nó bắt đầu làm việc, thay vì để nó tự mò mẫm xây dựng bản đồ đó trong runtime.
Đây là lý do tại sao hướng tiếp cận Knowledge Graph đang ngày càng được chú ý trong cộng đồng nghiên cứu AI. Thay vì để model tìm kiếm code như tìm kiếm văn bản, Knowledge Graph xây dựng một đồ thị quan hệ tường minh, function A gọi B với arguments nào, module X export những gì và ai đang dùng, thay đổi ở schema này sẽ ảnh hưởng đến bao nhiêu API endpoint, và đưa toàn bộ cấu trúc quan hệ đó vào context của model trước khi nó bắt đầu suy luận.
Model không cần đoán nữa. Nó làm việc với một bản đồ đầy đủ trong tay.
Đó là thứ mình đang xây dựng tại Grapuco.
Không phải một AI coding agent khác. Không phải một lớp chat interface khác đặt lên codebase của bạn.
Mà là lớp nền, Knowledge Graph layer, mà bất kỳ AI agent nào cũng cần để thực sự hoạt động hiệu quả trên codebase thực tế, ở quy mô thực tế, của doanh nghiệp thực tế.
Nếu bạn đang triển khai AI vào quy trình phát triển phần mềm và đang thấy khoảng cách giữa kỳ vọng và thực tế, có thể đây là phần còn thiếu.
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/60bad24f-e587-4f74-a838-22903b178d78" />
