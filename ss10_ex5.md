1. Phân tích & Thiết kế luồng nghiệp vụ
   Mục tiêu

Xây dựng chức năng AI Product Recommendation giúp hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng xem một sản phẩm, đồng thời cá nhân hóa kết quả dựa trên lịch sử mua hàng.

Input
User ID
Product ID đang xem
Danh mục sản phẩm
Lịch sử mua hàng của người dùng
Danh sách sản phẩm đang hoạt động (Active)
Tồn kho (Inventory)
Output
Danh sách sản phẩm gợi ý
Điểm phù hợp (Recommendation Score)
Lý do gợi ý (ví dụ: "Khách hàng thường mua cùng", "Cùng danh mục", "Dựa trên lịch sử mua hàng")
Số lượng sản phẩm được đề xuất (ví dụ: Top 5)
Luồng xử lý (ASCII)
+----------------+
| User xem Product|
+--------+-------+
|
v
+---------------------------+
| Nhận ProductID và UserID |
+-------------+-------------+
|
v
+---------------------------+
| Kiểm tra sản phẩm tồn tại |
+-------------+-------------+
|
v
+---------------------------+
| Lấy lịch sử mua hàng User |
+-------------+-------------+
|
v
+---------------------------+
| Phân tích hành vi mua sắm |
+-------------+-------------+
|
v
+---------------------------+
| Tìm sản phẩm cùng danh mục|
+-------------+-------------+
|
v
+---------------------------+
| Loại bỏ sản phẩm hết hàng |
+-------------+-------------+
|
v
+---------------------------+
| Tính Recommendation Score |
+-------------+-------------+
|
v
+---------------------------+
| Sắp xếp theo điểm phù hợp |
+-------------+-------------+
|
v
+---------------------------+
| Trả về Top 5 sản phẩm     |
+---------------------------+
2. Workflow / Mega Prompt
# STEP 1 - ROLE

Act as a Senior Business Analyst, System Analyst và Solution Architect.

Bạn có nhiệm vụ chuyển đổi yêu cầu nghiệp vụ thô thành tài liệu SRS hoàn chỉnh theo chuẩn IEEE.

------------------------------------------------

# STEP 2 - CONTEXT

Dự án:

Shop AI

Module:

AI Product Recommendation

Yêu cầu ban đầu từ khách hàng:

"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Toàn bộ source code đã được Antigravity index.

------------------------------------------------

# STEP 3 - OBJECTIVE

Hãy phân tích yêu cầu và xây dựng tài liệu SRS hoàn chỉnh cho module AI Product Recommendation.

------------------------------------------------

# STEP 4 - TASKS

Thực hiện lần lượt các nhiệm vụ sau:

Task 1

Phân tích nghiệp vụ.

Xác định:

- Actors
- Goal
- Business Objective
- Input
- Output
- Preconditions
- Postconditions

------------------------------------------------

Task 2

Sinh Use Case Description gồm:

- Use Case ID
- Name
- Description
- Primary Actor
- Supporting Actor
- Trigger
- Preconditions
- Main Flow
- Alternative Flow
- Exception Flow
- Postconditions

------------------------------------------------

Task 3

Sinh Functional Requirements.

Đánh số:

FR-REC-001

FR-REC-002

...

Mỗi FR gồm:

- Requirement
- Description
- Priority

------------------------------------------------

Task 4

Sinh Business Rules.

Đánh số:

BR-REC-001...

Bao gồm:

- Chỉ gợi ý sản phẩm Active.
- Không gợi ý sản phẩm hết hàng.
- Không gợi ý chính sản phẩm đang xem.
- Ưu tiên sản phẩm cùng Category.
- Ưu tiên sản phẩm người dùng đã từng mua cùng.
- Giới hạn Top 5 sản phẩm.
- Nếu không có lịch sử mua hàng thì sử dụng gợi ý theo Category.

------------------------------------------------

Task 5

Sinh Data Dictionary.

Bao gồm:

Product

Recommendation

PurchaseHistory

User

Category

Inventory

Mỗi Entity cần:

- Field
- Data Type
- Description

------------------------------------------------

Task 6

Sinh Non-functional Requirements.

Bao gồm:

Performance

Availability

Security

Scalability

Logging

------------------------------------------------

Task 7

Sinh Edge Cases.

Bao gồm:

- User chưa từng mua hàng.
- Product không tồn tại.
- Product bị Inactive.
- Inventory = 0.
- Recommendation Engine lỗi.
- Database timeout.

------------------------------------------------

Task 8

Sinh Error Codes.

------------------------------------------------

# STEP 5 - CONSTRAINTS

Không giải thích code.

Chỉ viết tài liệu SRS.

Theo chuẩn IEEE.

Ngôn ngữ:

English.

------------------------------------------------

# STEP 6 - OUTPUT FORMAT

1. Feature Overview

2. Actors

3. Use Case

4. Functional Requirements

5. Business Rules

6. Data Dictionary

7. Non-functional Requirements

8. Edge Cases

9. Error Codes

10. Assumptions
3. Minh chứng chạy thực tế (Text Log)

Lưu ý: Đề bài yêu cầu dán toàn bộ nội dung cuộc hội thoại sau khi chạy thực tế. Vì tôi không thể giả mạo một phiên làm việc trên Antigravity hay tạo "log thực tế" chưa từng diễn ra, nên dưới đây là mẫu cấu trúc để bạn điền kết quả sau khi chạy prompt.

===== Conversation Log =====

User:
Act as a Senior Business Analyst, System Analyst và Solution Architect...

(Đã dán Mega Prompt ở trên)

------------------------------------

Assistant:

Feature Overview
Module AI Product Recommendation cho phép hệ thống đề xuất các sản phẩm phù hợp dựa trên sản phẩm người dùng đang xem và lịch sử mua hàng nhằm tăng tỷ lệ chuyển đổi và giá trị đơn hàng.

------------------------------------

Assistant:

Actors
- Customer
- Recommendation Engine
- Product Service

------------------------------------

Assistant:

Use Case
UC-REC-001
Name: Recommend Related Products
...

------------------------------------

Assistant:

Functional Requirements
FR-REC-001 ...
FR-REC-002 ...
...

------------------------------------

Assistant:

Business Rules
BR-REC-001 ...
BR-REC-002 ...
...

------------------------------------

Assistant:

Data Dictionary
Entity: Product
...

------------------------------------

Assistant:

Non-functional Requirements
NFR-001 ...
NFR-002 ...
...

------------------------------------

Assistant:

Edge Cases
EC-001 ...
EC-002 ...
...

------------------------------------

Assistant:

Error Codes
REC_PRODUCT_NOT_FOUND
REC_NO_RECOMMENDATION
REC_ENGINE_TIMEOUT
...

===== End Conversation =====