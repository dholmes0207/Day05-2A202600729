# Báo cáo WorkShop - Mổ App AI thật

## 1. Chọn một sản phẩm để dùng thử

- Sản phẩm: MoMo — Moni.
- AI feature: Trợ thủ tài chính, phân tích chi tiêu, chatbot.
- Cách truy cập: App MoMo.

## 2. Dùng thử: promise vs reality

- Product hứa gì? 
Đóng vai trò là một trợ lý ảo phân tích chi tiêu và hỗ trợ các tác vụ tài chính cá nhân.

- User nào được hứa sẽ được giúp? 
Người dùng ví MoMo cần theo dõi thu chi, tìm kiếm mẹo tiết kiệm, hoặc tra cứu dịch vụ.

- Bạn kỳ vọng AI làm được task nào? 
AI (Moni) có khả năng hiểu ngữ cảnh nhiều lượt (multi-turn), truy xuất đúng dữ liệu giao dịch, biết từ chối các yêu cầu ngoài hệ thống một cách khéo léo, và cung cấp các widget trực quan thay vì chỉ trả text.

- Khi dùng thật, điểm gãy xuất hiện ở đâu? 
Bot làm rất tốt các tác vụ truy vấn dữ liệu có sẵn, xử lý ngữ cảnh mượt mà, nhưng lại "gãy ngớ ngẩn" ở khâu tự giới thiệu bản thân (Onboarding/Greeting), rơi vào vòng lặp fallback không lối thoát khi bị hỏi về phạm vi hỗ trợ.

## 3. Vẽ 4 Path
|Path |	Câu hỏi cần trả lời | Tình trạng thực tế quan sát được |
|--|--|--|
|Happy|Khi AI đúng và tự tin, user thấy gì?|Khi người dùng hỏi "tổng tiền chi tiêu nạp điện thoại của mình tháng này là bao nhiêu", bot bắt đúng Intent (nạp điện thoại) và Timeframe (tháng này), trả về con số chính xác là 0đ kèm khoảng thời gian rõ ràng.|
|Low-confidence|Khi AI không chắc, hệ thống có hỏi lại, show options hoặc chuyển người không?|Khi hỏi câu mang tính mơ hồ "dạo này mình chi tiêu hơi nhiều, làm sao để tiết kiệm hơn", bot không bị bối rối. Bot cung cấp 4 mẹo tiết kiệm, hỏi lại làm rõ ("Bạn muốn Moni giúp đặt ngân sách..."), và chủ động hiển thị một UI Widget khuyến mãi của Long Châu để user thao tác.|
|Failure|Khi AI sai, user biết bằng cách nào và sửa thế nào?|Xử lý tốt (Graceful Degradation): Khi bị yêu cầu so sánh với ngân hàng ngoài (Techcombank), bot nhận thức được giới hạn, từ chối khéo léo và đề xuất quay lại thống kê trên MoMo. Điểm gãy (Dead-end): Khi hỏi "Phạm vi hỗ trợ của Moni là gì", bot ném ra canned response chặn đứng người dùng, không cho cơ hội tương tác tiếp.|
|Correction|Khi user sửa, correction có được lưu/log/học lại không hay biến mất?|Thất bại hoàn toàn ở tầng Backend/Tool Calling. Khi user sửa thời gian thành "tháng trước", bot cập nhật biến thời gian, nhưng lại làm rớt biến "nạp điện thoại". Database trả về tổng chi tiêu, và NLU nhắm mắt điền số liệu sai đó vào template text cũ.|

## 4. Viết finding thành quyết định

Finding & Product Decision:
```
Khi user thực hiện lệnh đính chính tham số thời gian (correction) [trigger],
AI bị rớt tham số danh mục (category) khi truyền vào Tool Calling nhưng vẫn dùng template text cũ [failure],
hậu quả là cung cấp số liệu tài chính sai lệch hoàn toàn, gây hậu quả nghiêm trọng về niềm tin (trust issue) nếu người dùng dùng số này để ra quyết định [impact].
Lỗi thuộc layer Data-Tool (Parameter Mapping) + Safety.
Nên sửa bằng Requirement: Áp dụng cơ chế Strict Parameter Validation khi gọi Database Tool. Nếu user cập nhật 1 tham số, hệ thống phải carry-over (mang theo) đầy đủ các tham số cũ. Đồng thời, cần bổ sung test case bắt buộc: cross-check (kiểm tra chéo) số liệu trả về với tên danh mục trước khi render text hiển thị.
```

## 5. Sketch as-is / to-be

|As-Is (Flow hiện tại - Điểm gãy ngầm)|To-Be (Flow đề xuất - Xử lý chặt tham số)|
|--|--|
|[User] Nhập: "Tổng tiền... nạp điện thoại... tháng này?"|[User] Nhập: "Tổng tiền... nạp điện thoại... tháng này?"|
|[Moni] Tool nhận: cat=nap_tien, time=this_month ➔ Trả về: 0đ.|[Moni] Tool nhận: cat=nap_tien, time=this_month ➔ Trả về: 0đ.|
|[User] Clarify: "À không, ý mình là tháng trước"|[User] Clarify: "À không, ý mình là tháng trước"|
|[Router] Gọi lại Tool, cập nhật time=last_month, nhưng làm rớt mất biến cat.|[Router] Merge context chặt chẽ. Đẩy vào Tool đủ 2 biến: time=last_month VÀ cat=nap_tien.|
|[Moni] Lấy data TỔNG (1 triệu) ghép vào text "nạp điện thoại". (Lỗi Silent Failure)|[Moni] Trả đúng con số (ví dụ 100k) tiền nạp điện thoại thực tế của tháng 5. (Happy Path)|

### a. Workflow AS-IS (Lỗi Rớt Tham Số & Silent Failure)
```
+---------------------------------------------------+
| USER: "Tổng tiền nạp điện thoại tháng này?"       |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| CONTEXT MEMORY (Lượt 1)                           |
| - Intent: Xem chi tiêu                            |
| - Parameters: {cat: "Nạp điện thoại", time: "Nay"}|
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| DATABASE TOOL                                     |
| Query đúng ➔ Trả về: 0đ                           |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| USER (Correction): "À không, tháng trước cơ"      |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| CONTEXT MEMORY (Lượt 2) - ⚠️ ĐIỂM GÃY             |
| - Intent: Xem chi tiêu                            |
| - Update Parameters: {time: "Tháng trước"}        |
| ❌ LỖI: Làm rớt mất parameter {cat} cũ            |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| DATABASE TOOL                                     |
| Query sai: {cat: NULL, time: "Tháng trước"}       |
| ➔ Trả về: TỔNG CHI TIÊU THÁNG (1.035.099đ)        |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| LLM / TEXT GENERATOR                              |
| Nhắm mắt ghép số TỔNG vào template "nạp đt"       |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| OUTPUT 🔴 (SILENT FAILURE)                        |
| "Tiền nạp đt của bạn tháng trước là 1.035.099đ"   |
+---------------------------------------------------+
```

### b. Workflow TO-BE (Strict Context Merging)
```
+---------------------------------------------------+
| USER: "Tổng tiền nạp điện thoại tháng này?"       |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| CONTEXT MEMORY (Lượt 1)                           |
| - Intent: Xem chi tiêu                            |
| - Parameters: {cat: "Nạp điện thoại", time: "Nay"}|
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| DATABASE TOOL                                     |
| Query đúng ➔ Trả về: 0đ                           |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| USER (Correction): "À không, tháng trước cơ"      |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| STRICT CONTEXT MANAGER (Lượt 2) - 🟢 ĐÃ SỬA       |
| - Kế thừa (Carry-over): {cat: "Nạp điện thoại"}   |
| - Ghi đè (Overwrite): {time: "Tháng trước"}       |
| ➔ Final Params: {cat: "Nạp đt", time: "Tháng 5"}  |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| DATABASE TOOL                                     |
| Query đúng: {cat: "Nạp đt", time: "Tháng 5"}      |
| ➔ Trả về: ĐÚNG SỐ TIỀN (Ví dụ: 100.000đ)          |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| DATA VALIDATION LAYER                             |
| Cross-check (Kiểm tra chéo) dữ liệu DB và Intent  |
+---------------------------------------------------+
                         |
                         v
+---------------------------------------------------+
| OUTPUT 🟢 (HAPPY PATH)                            |
| "Tiền nạp đt của bạn tháng trước là 100.000đ"     |
+---------------------------------------------------+
```