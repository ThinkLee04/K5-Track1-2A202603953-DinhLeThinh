# Teardown · Notion (Notion AI)

Họ tên: Đinh Lê Thịnh · Mã học viên: 2A202603953 · Vì sao chọn sản phẩm này: Mình đã dùng thử Notion vài lần để ghi chú học tập và quản lý các dự án cá nhân nhỏ, nên muốn kiểm chứng xem một công cụ workspace đứng trên model thuê ngoài như Notion AI có thực sự xây được lớp bọc (moat) dày hay sẽ bị thu hẹp khi các hãng model như OpenAI và Anthropic tiến thẳng vào kho tri thức cá nhân và doanh nghiệp.

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| --- | --- | --- | --- | --- |
| 11/2022 (GA 02/2023) | Ra mắt Notion AI (alpha waitlist → phát hành rộng rãi dạng add-on $10/tháng) | Làn sóng AI tạo sinh bùng nổ ngay cùng thời điểm ChatGPT ra mắt; danh sách chờ Notion AI vượt 1 triệu người chỉ trong 5 tuần | Đưa AI vào trực tiếp không gian tài liệu nơi người dùng đã viết sẵn, biến Notion từ công cụ ghi chú thụ động thành không gian viết và biên tập có AI hỗ trợ | [Blog ra mắt (11/2022)](https://www.notion.com/blog/introducing-notion-ai) · [Release GA (02/2023)](https://www.notion.com/releases/2023-02-22) |
| 11/2023 | Ra mắt Q&A by Notion AI (Notion 2.35) | Một năm sau khi tính năng viết lại câu trở nên phổ biến và dễ bị các chatbot miễn phí thay thế; người dùng có kho trang lớn cần tìm thông tin nhanh | Dịch chuyển giá trị từ hỗ trợ soạn thảo sang truy vấn có trích dẫn trực tiếp trên toàn bộ workspace nội bộ — bước đầu khai thác lớp dữ liệu riêng của khách hàng | [Notion 2.35 Release (14/11/2023)](https://www.notion.com/releases/2023-11-14) |
| 05/2025 | Bỏ gói add-on AI lẻ ($10/tháng), gom toàn bộ Notion AI vào gói Business ($20/seat/tháng) kèm AI Meeting Notes & Enterprise Search (Notion 2.51) | ChatGPT, Claude và Google Workspace tích hợp sâu vào công việc; bán lẻ AI cho từng cá nhân khó cạnh tranh trực diện về giá với hãng model nền | Đổi hẳn mô hình thu tiền và nhóm khách trọng tâm từ cá nhân sang đội nhóm/doanh nghiệp (Free/Plus chỉ còn bản dùng thử giới hạn), đồng thời mở rộng sang tìm kiếm liên ứng dụng (Slack, Google Drive, GitHub, Jira) và ghi chú họp không cần bot | [Notion 2.51 Release (13/05/2025)](https://www.notion.com/releases/2025-05-13) · [Notion Pricing](https://www.notion.com/pricing) |
| 09/2025 | Ra mắt Notion 3.0 với Notion Agents (tiến tới Custom Agents và kiến trúc đa model) | Ngành AI chuyển dịch từ chatbot hỏi–đáp sang agent tự thực thi nhiều bước; OpenAI và Anthropic đều đẩy mạnh kết nối dữ liệu doanh nghiệp | Chuyển Notion AI từ trợ lý trả lời câu hỏi sang “đồng đội số” tự chạy quy trình đa bước (tạo đề xuất, cập nhật database, tổng hợp tài liệu), gắn chặt AI với cấu trúc vận hành của tổ chức | [Notion 3.0 Release (18/09/2025)](https://www.notion.so/releases/2025-09-18) · [Blog Notion 3.0](https://www.notion.com/blog/introducing-notion-3-0) |

## §2. JTBD và bốn lực

- **Nhóm người dùng cụ thể:** Sinh viên và người làm việc cá nhân quản lý ghi chú học tập, tài liệu tham khảo và dự án nhỏ trên Notion.
- **JTBD chính:** “Khi cần ôn tập, viết báo cáo hoặc tổng hợp tiến độ từ hàng chục trang ghi chú bài học và bảng việc dự án nhỏ đã tích luỹ trong nhiều tuần, tôi muốn tra cứu đúng ngữ cảnh cũ, rút ý chính và dàn ý ngay tại chỗ, để hoàn thành công việc nhanh mà không phải mở nhiều ứng dụng hay copy-paste qua lại.”
- **Cách cũ người dùng từng làm:** Lưu tài liệu rời rạc trên Google Docs, file Word/PDF hoặc ghi chú điện thoại; khi cần thì tự tìm thủ công (`Ctrl+F`) qua từng thư mục hoặc copy từng đoạn dán sang ChatGPT/Claude để tóm tắt rồi dán ngược lại.

| Lực | Phân tích cụ thể cho sinh viên / người dùng cá nhân trên Notion |
| --- | --- |
| **Đẩy** | Tài liệu học tập và ghi chú dự án phân mảnh giữa nhiều file/app; thao tác copy-paste qua lại với chatbot ngoài tốn công và làm mất ngữ cảnh liên kết giữa các trang, bảng tiến độ. |
| **Kéo** | AI nằm ngay trong không gian ghi chú sẵn có; có thể hỏi đáp (Q&A), tóm tắt và viết nháp ngay trên các trang đã lưu mà không phải chuyển cửa sổ hay tải lại file; có bản dùng thử tích hợp sẵn. |
| **Thói quen** | Quen mở ChatGPT/Claude ở tab riêng cho đủ mọi tác vụ (code, viết, học tập, tìm kiếm) hoặc quen tổ chức tài liệu trên Google Docs/Drive vốn đã miễn phí. |
| **Nỗi lo** | Rào cản chi phí lớn sau mốc 05/2025: gói Free/Plus chỉ cho dùng thử giới hạn (~20 lượt), muốn dùng đầy đủ Notion AI phải nâng lên gói Business ($20/tháng trả năm hoặc $24/tháng trả lẻ, xem [Notion Pricing](https://www.notion.com/pricing)), khiến nhiều người dùng cá nhân trên [Reddit r/Notion](https://www.reddit.com/r/Notion/) và [G2](https://www.g2.com/products/notion/reviews) nhận xét là đắt so với mua ChatGPT Plus/Claude Pro; ngoài ra có lo ngại AI kéo nhầm ngữ cảnh khi kho ghi chú lộn xộn hoặc trang nhiều database bị chậm. |

- **Lực mạnh nhất:** Với nhóm sinh viên và người làm việc cá nhân, **lực Nỗi lo (rào cản giá gói Business $20/tháng) kết hợp với Thói quen dùng chatbot nền riêng lẻ** là mạnh nhất. Lý do: ở quy mô cá nhân, lợi ích tiết kiệm vài thao tác copy-paste chưa đủ lớn để biện minh cho mức giá ngang một gói ChatGPT Plus/Claude Pro đa năng hơn — điều này giải thích trực tiếp vì sao Notion phải chuyển trọng tâm thương mại hoá AI sang đội nhóm/doanh nghiệp và lớp quy trình ở §3.

## §3. Wrapper hay moat

### Bậc 1 · Bóc lớp & Bậc 2 · Thử “model ngày mai”

| Lớp | Có? & Bằng chứng | Thử “model ngày mai” (Nhãn & lý do) |
| --- | --- | --- |
| **Model nền** | **Không tự làm (đi thuê đa model):** Dùng các model từ OpenAI, Anthropic, Google kèm bộ chọn/định tuyến model ([Notion AI](https://www.notion.so/product/ai), [Notion AI Security Practices](https://www.notion.so/help/notion-ai-security-practices)). | *Hạ tầng đầu vào (không phải moat riêng):* Bản thân model nền là thứ các hãng model sở hữu và nâng cấp liên tục. |
| **Giao diện và prompt** | **Có:** Viết/chỉnh sửa trực tiếp trên trang, thanh chat bên cạnh, AI blocks, bộ chọn model ([Notion AI](https://www.notion.so/product/ai)). | **Bù model yếu (giá trị loại một):** Model nền hiện đã tự viết lại, tóm tắt, tạo dàn ý ngay trong ô chat hoặc giao diện soạn thảo riêng (như ChatGPT Canvas). |
| **Quy trình** | **Có:** Kết hợp tài liệu + cơ sở dữ liệu quan hệ + AI Meeting Notes tự tách đầu việc + Notion 3.0 Agents/Custom Agents chạy chuỗi thao tác đa bước trên bảng việc ([Notion 2.51](https://www.notion.com/releases/2025-05-13), [Notion 3.0](https://www.notion.so/releases/2025-09-18)). | **Bền (giá trị loại hai):** Model nền sinh được chữ nhưng không tự quản lý trạng thái dự án, quan hệ giữa các bảng việc và luồng phối hợp nhiều người. |
| **Tích hợp vào việc hằng ngày** | **Có:** Bản thân Notion là không gian làm việc mở hằng ngày cho ghi chú, wiki, theo dõi tiến độ, cộng thêm AI Connectors/Enterprise Search nối Slack, Google Drive, GitHub, Jira ([Notion 2.51](https://www.notion.com/releases/2025-05-13)). | **Bền (giá trị loại hai):** AI đứng sẵn tại điểm phát sinh công việc, giảm ma sát chuyển ngữ cảnh so với mở công cụ rời. |
| **Dữ liệu riêng của khách** | **Có:** Kho ghi chú, wiki, lịch sử dự án, liên kết database và **hệ thống phân quyền xem** theo từng thành viên — AI chỉ truy cập được trang người dùng có quyền xem ([Notion AI Security Practices](https://www.notion.so/help/notion-ai-security-practices)). | **Bền (giá trị loại hai):** Model nền không tự sở hữu cấu trúc dữ liệu nội bộ có liên kết chéo và cây phân quyền này. |
| **Cách đánh giá chất lượng** | **Yếu / Chưa có chuyên môn ngành dọc:** Notion phục vụ ngang nhiều ngành, không có đội ngũ chuyên gia ngành dọc kiểu luật sư ở Harvey chấm điểm đầu ra; đánh giá chủ yếu dựa trên tiêu chí năng suất chung và phản hồi người dùng (*giả định* dựa trên định vị sản phẩm đa năng của Notion). | **Bù model yếu / chưa tạo moat:** Khi model nền mạnh lên, chất lượng viết/tóm tắt chung sẽ hội tụ, Notion không có lợi thế chấm điểm chuyên môn sâu ở lớp này. |
| **Kênh và lòng tin** | **Có:** Vượt **100 triệu người dùng** từ 09/2024 ([100 Million of You](https://www.notion.so/blog/100-million-of-you)), hệ sinh thái template lan toả tự nhiên từ sinh viên/cá nhân vào doanh nghiệp; đạt **SOC 2 Type II**, **ISO 27001**, mặc định không dùng dữ liệu khách để train model và có Zero Data Retention cho Enterprise ([Notion AI Security Practices](https://www.notion.so/help/notion-ai-security-practices)). | **Bền (giá trị loại hai):** Niềm tin tuân thủ doanh nghiệp và kênh phân phối từ 100 triệu người dùng không tự mất đi khi model nền mạnh lên. |
| **Phụ thuộc model** | **Thấp tới trung bình:** Kiến trúc đa model cho phép gọi và định tuyến giữa OpenAI, Anthropic, Google ([Notion AI](https://www.notion.so/product/ai)). | *Điểm cộng phòng thủ:* Giảm rủi ro bị khoá vào một nhà cung cấp model duy nhất, nhưng tự nó không tạo moat nếu thiếu các lớp bền phía trên. |

- **Nối với Bước 2:**
  - *Lớp giúp làm JTBD tốt hơn:* **Tích hợp vào việc hằng ngày** và **Dữ liệu riêng của khách** (cho phép sinh viên/cá nhân hỏi đáp và tổng hợp ngay trên kho ghi chú sẵn có mà không phải copy-paste).
  - *Lớp tạo lực giữ mạnh nhất:* **Dữ liệu riêng + cấu trúc database** tích luỹ qua nhiều tháng (chi phí chuyển đổi cao khi phải dọn toàn bộ ghi chú, liên kết và quy trình sang nơi khác), và ở quy mô đội nhóm là sự ghép nối giữa **Dữ liệu + phân quyền** với **Quy trình Agents**.

### Bậc 3 · Thử “chép trong 6 tháng”

1. **Để chép các lớp bền cần gì:** Đối thủ hoặc hãng model không chỉ cần model mạnh mà phải mất nhiều năm xây dựng mô hình dữ liệu block/database linh hoạt, cây phân quyền chi tiết cấp trang/tổ chức, chứng nhận bảo mật doanh nghiệp và kênh phân phối hàng chục triệu người dùng đang mở app mỗi ngày.
2. **Các hãng model đã bước vào mảng này chưa?** Đã có nước đi trực diện từ cả hai hãng model lớn:
   - **OpenAI:** Ra mắt **Canvas** ngày 03/10/2024 để soạn thảo/chỉnh sửa tài liệu trực tiếp ([Introducing Canvas](https://openai.com/index/introducing-canvas/)) và **Company Knowledge** ngày 23/10/2025 kết nối dữ liệu nội bộ từ Slack, Google Drive, SharePoint vào ChatGPT ([Work smarter with your company knowledge](https://openai.com/index/work-smarter-with-your-company-knowledge-in-chatgpt/)).
   - **Anthropic:** Ra mắt **Claude Projects** ngày 25/06/2024 ([Collaborate with Claude on Projects](https://www.anthropic.com/news/projects)), chuẩn mở **Model Context Protocol (MCP)** ngày 25/11/2024 ([Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)) và **Claude Integrations** ngày 01/05/2025 ([Claude Integrations](https://www.anthropic.com/news/integrations)). Đáng chú ý, chính Notion cũng mở **Notion MCP Server** ([developers.notion.com/docs/notion-mcp](https://developers.notion.com/docs/notion-mcp)) cho phép ChatGPT/Claude đọc và ghi vào workspace Notion — đây là khe hở đáng theo dõi nhất đối với moat của Notion AI.
3. **Mức độ ghép khớp giữa các lớp:** Chép từng mảnh rời (một khung soạn thảo kiểu Canvas hay một connector tìm kiếm) có thể làm trong 6 tháng, nhưng lợi thế của Notion nằm ở **chuỗi ghép khớp**: *Kênh phân phối từ cá nhân/sinh viên (>100 triệu user)* → tạo *chỗ đứng làm việc hằng ngày* → tích luỹ *dữ liệu riêng + phân quyền* → làm nhiên liệu cho *quy trình database và Custom Agents* chạy trực tiếp trên dữ liệu đó.

### Bậc 4 · Kết luận độ dày lớp bọc

- **Độ dày:** **Dày**
- **Kết luận:** “Lớp bọc của Notion AI **dày**, vì dù lớp giao diện viết lách là bù model yếu và chưa có lợi thế đánh giá chuyên môn theo ngành dọc, Notion sở hữu 4 lớp giá trị loại hai ghép khớp chặt với nhau: dữ liệu riêng kèm phân quyền, quy trình trên cơ sở dữ liệu và Agents, chỗ đứng làm việc hằng ngày, cùng kênh phân phối hơn 100 triệu người dùng và lòng tin bảo mật doanh nghiệp. Kết luận này sai nếu các hãng model như OpenAI hay Anthropic thông qua chuẩn mở (MCP, Company Knowledge) có thể đọc–ghi trực tiếp và chạy quy trình đa bước trên dữ liệu Notion với mức phân quyền tương đương mà người dùng không cần trả tiền cho Notion AI (đẩy Notion xuống vai trò kho lưu trữ thụ động, mất biên lợi nhuận AI).”

## §4. Dự đoán

1. **Dự đoán 1 · Đẩy mạnh Custom Agents thu phí theo credit cho quy trình vận hành nhóm, tiếp tục bỏ qua cuộc đua giảm giá AI viết lách cá nhân**
   - **Dựa trên lớp ở §3:** Đầu tư sâu vào lớp bền **Quy trình** và **Tích hợp vào việc hằng ngày**, chấp nhận buông lớp **Giao diện và prompt** (bù model yếu).
   - **Lập luận:** Trỏ về nước đi **05/2025** (bỏ add-on $10/tháng, gom AI vào gói Business $20/seat) và **09/2025** (Notion 3.0 Agents) ở §1, kết hợp với **lực Nỗi lo về giá** ở §2 (sinh viên/cá nhân khó trả $20/tháng chỉ để tóm tắt ghi chú). *Giả định:* doanh thu tăng trưởng biên của Notion AI trong 6–12 tháng tới sẽ đến từ các đội nhóm sẵn sàng trả thêm credit cho agent tự động hoá onboarding, cập nhật sprint và tổng hợp cuộc họp, thay vì cạnh tranh gói $20/tháng với ChatGPT Plus ở phân khúc cá nhân.

2. **Dự đoán 2 · Củng cố lớp “bộ nhớ có cấu trúc & phân quyền” và siết quản trị/phân tầng cổng kết nối MCP**
   - **Dựa trên lớp ở §3:** Bảo vệ lớp bền **Dữ liệu riêng của khách (kèm phân quyền)** và **Kênh & lòng tin**.
   - **Lập luận:** Trỏ về áp lực từ **Company Knowledge** của OpenAI (10/2025) và **MCP / Claude Integrations** của Anthropic (11/2024 – 05/2025) ở §3, cùng **lực Thói quen dùng chatbot nền riêng lẻ** ở §2. *Giả định:* để tránh kịch bản người dùng chỉ trả gói Free/Plus lấy chỗ chứa dữ liệu rồi dùng Claude hoặc ChatGPT làm bộ não chính qua MCP, Notion sẽ tăng cường các tính năng quản trị quyền truy cập AI (governance, audit logs) ở gói Business/Enterprise và có thể giới hạn tốc độ hoặc gắn quyền ghi/tự động hoá nâng cao qua MCP với các gói trả phí cao hơn.

## §5. AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| --- | --- | --- |
| Chọn sản phẩm (Notion) và xác nhận trải nghiệm thực tế | Đinh Lê Thịnh |  |
| Tìm kiếm và tổng hợp mốc Timeline (§1), giá/bảo mật và nước đi hãng model (§3) | AI | AI trích dẫn các trang blog/release chính thức của Notion, OpenAI, Anthropic; Tự mở kiểm tra trực tiếp từng URL trước khi commit và push lên GitHub. |
| Chốt nhóm người dùng cụ thể cho JTBD (§2: sinh viên / cá nhân quản lý ghi chú & dự án nhỏ) | Đinh Lê Thịnh | |
| Đề xuất khung 8 lớp (§3) và quyết định nhãn/độ dày lớp bọc | AI gợi ý khung, tự chốt phán đoán | Tự chọn kết luận độ dày là **Dày**, kiểm tra lại để không đánh nhãn “bền” cho mọi lớp (giữ *Giao diện và prompt* là bù model yếu, *Cách đánh giá chất lượng* là điểm yếu chưa thành moat) và kiểm tra vế “sai nếu”. |
| Chọn 2 hướng dự đoán 6–12 tháng tới (§4) | Tự chọn hướng, AI triển khai lập luận | Tự rà soát để mỗi dự đoán trỏ rõ về một lớp bền ở §3 và một nước đi/lực ở §1–§2, ghi rõ phần nào là giả định. |
| Biên tập và trình bày `memo.md` theo khung nộp bài | AI | Đọc duyệt toàn bộ file `memo.md` trước khi commit và nộp link repo GitHub. |
