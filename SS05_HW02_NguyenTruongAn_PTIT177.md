# BÁO CÁO TỐI ƯU PROMPT: KIẾN TRÚC NOTIFICATION SERVICE KHỐI LƯỢNG LỚN (1M USERS)

## 1. Nội dung Prompt sau khi tối ưu (Ứng dụng Multiple Options, Trade-offs & Phân tích Giả định)

Dưới đây là đoạn prompt đã được thiết kế lại toàn diện, áp dụng cấu trúc 5 thành phần phối hợp với các kỹ thuật nâng cao để ép AI tư duy ở cấp độ Kỹ sư Kiến trúc phần mềm (Software Architect) trước khi viết code:

```text
Vai trò: Bạn là một Principal Software Architect chuyên trách hệ thống phân tán (Distributed Systems) và có kinh nghiệm thực chiến xử lý High-Throughput / High-Availability.

Bối cảnh & Bài toán: Tôi đang xây dựng một Notification Service trong hệ sinh thái Spring Boot để xử lý gửi thông báo chiến dịch khuyến mãi (gồm cả Email và SMS) cho khoảng 1 triệu người dùng. Nếu xử lý đồng bộ (Synchronous), hệ thống chắc chắn gặp tình trạng nghẽn cổ chai (I/O Bottleneck) và gây Timeout API Gateway. Hệ thống bắt buộc phải chuyển dịch sang mô hình xử lý bất đồng bộ (Asynchronous Processing).

Nhiệm vụ & Quy trình thực hiện:
Đừng viết mã nguồn ngay lập tức. Hãy thực hiện thiết kế kiến trúc thông qua 3 bước sau:

1. Multiple Options (Đề xuất giải pháp): Đề xuất ít nhất 3 phương án kiến trúc khác nhau để giải quyết bài toán xử lý bất đồng bộ trên (Ví dụ: Cơ chế nội tại của Framework, Message Queue, Event Streaming...).

2. Trade-offs Analysis (Phân tích đánh giá): Thiết lập một bảng so sánh chi tiết giữa 3 phương án trên. Các tiêu chí so sánh bắt buộc bao gồm: Độ phức tạp triển khai (Complexity), Khả năng mở rộng (Scalability), Tính toàn vẹn/Đảm bảo phân phối tin nhắn (Message Delivery Guarantees - At-least-once, Exactly-once), Khả năng chịu lỗi (Fault Tolerance) và Khả năng kiểm soát lưu lượng (Throttling/Rate Limiting).

3. Phân tích Giả định (What-if Scenario & Risk Assessment): Hãy đưa ra phân tích và giải pháp xử lý cho các kịch bản rủi ro thực tế sau:
   - Kịch bản 1: What-if hệ thống đối tác thứ ba (SMTP Server hoặc SMS Gateway) bị sập đột ngột trong lúc đang gửi dồn dập cho 1 triệu khách hàng? Cơ chế Retry và Dead Letter Queue (DLQ) sẽ hoạt động thế nào?
   - Kịch bản 2: What-if lượng traffic tăng đột biến gấp 5 lần dự kiến (Spike Traffic)? Làm thế nào để cấu hình cơ chế Backpressure / Rate Limiting nhằm bảo vệ hệ thống không bị tràn bộ nhớ (Out Of Memory - OOM)?

Đầu ra yêu cầu: Hãy trình bày báo cáo kiến trúc hệ thống rõ ràng bằng Markdown, kèm theo bảng so sánh và mô tả giải pháp kỹ thuật cụ thể.
```

---

## 2. Kết quả phân tích kiến trúc từ Prompt tối ưu

Dựa trên các yêu cầu nghiêm ngặt của Prompt tối ưu, dưới đây là bảng phân tích giải pháp kiến trúc toàn diện cho hệ thống Notification Service chịu tải 1 triệu người dùng.

### Bảng so sánh Trade-offs giữa các giải pháp kiến trúc

| Tiêu chí | Phương án 1: Spring `@Async` + ThreadPoolTaskExecutor | Phương án 2: Message Queue (RabbitMQ / ActiveMQ) | Phương án 3: Event Streaming (Apache Kafka) |
| :--- | :--- | :--- | :--- |
| **Bản chất kiến trúc** | Xử lý bất đồng bộ trong bộ nhớ (In-memory Async) | Chuyển phát tin nhắn dựa trên Broker (Broker-based Messaging) | Nhật ký phân tán hướng sự kiện (Distributed Commit Log) |
| **Độ phức tạp** | Rất thấp (Cấu hình code chỉ vài dòng annotation) | Trung bình (Cần setup, quản lý cụ thể một Message Broker bên ngoài) | Cao (Cần vận hành cluster Zookeeper/KRaft, hiểu cơ chế partition) |
| **Scalability (Mở rộng)** | Kém (Phụ thuộc hoàn toàn vào tài nguyên CPU/RAM phần cứng của 1 node instance) | Tốt (Có thể scale-out số lượng Consumer instances để tiêu thụ queue nhanh hơn) | Rất cao (Scale-out mạnh mẽ nhờ phân vùng Partition, đáp ứng hàng triệu sự kiện/giây) |
| **Tính toàn vẹn dữ liệu** | Rất nguy hiểm (Nếu ứng dụng crash hoặc restart, toàn bộ message đang đợi trong BlockingQueue sẽ mất sạch) | Cao (Hỗ trợ Message Persistence ghi xuống đĩa, cơ chế ACK/NACK bảo vệ tin nhắn) | Tuyệt đối (Dữ liệu lưu trữ bền vững trên đĩa theo thời gian dài, có thể Replay lại sự kiện nếu cần) |
| **Fault Tolerance (Chịu lỗi)** | Không có (Phải tự viết code lưu database thủ công nếu muốn khôi phục khi lỗi) | Rất tốt (Hỗ trợ Dead Letter Exchange - DLX để cô lập các tin nhắn lỗi tự động) | Xuất sắc (Cơ chế nhân bản Replication Factor giúp hệ thống chạy tốt dù một vài Node Broker bị sập) |
| **Kiểm soát lưu lượng** | Khó khăn (Dễ bị tràn bộ nhớ Queue nội tại dẫn đến lỗi Out Of Memory nếu cấu hình Max Pool không khéo) | Rất tốt (Consumer chủ động kéo `basicQos / prefetchCount` để kiểm soát tốc độ) | Hoàn hảo (Cơ chế Pull-based Consumer giúp hệ thống tự điều chỉnh tốc độ theo năng lực của mình) |

---

## 3. Phân tích chi tiết giải pháp ứng phó với các Giả định rủi ro (What-if Scenarios)

### Kịch bản 1: Nhà mạng (SMS Gateway) hoặc Mail Server đối tác bị sập giữa chừng khi đang gửi dồn dập
* **Rủi ro:** Gây mất mát thông báo của khách hàng, hoặc vòng lặp lỗi kéo sập luôn luồng xử lý nội tại nếu không cô lập.
* **Giải pháp kiến trúc xử lý (Áp dụng với Phương án 2/Phương án 3):**
  1. **Cơ chế Retry với Exponential Backoff:** Khi Consumer gọi sang API của đối tác và nhận về mã lỗi HTTP 5xx (Gateway Error) hoặc Timeout, Consumer sẽ gửi tín hiệu `NACK` (Negative Acknowledgment). Message Broker sẽ không xóa tin nhắn mà giữ lại, tiến hành đưa vào hàng đợi chờ và thử lại sau các khoảng thời gian tăng dần (ví dụ: 2s, 4s, 8s, 16s...) để tránh dồn ép hệ thống đối tác khi họ vừa hồi phục.
  2. **Áp dụng Circuit Breaker (Vách cách ly):** Sử dụng thư viện như *Resilience4j*. Nếu tỷ lệ gọi lỗi sang đối tác vượt quá 50% trong vòng 1 phút, Circuit Breaker sẽ chuyển sang trạng thái **OPEN** (Ngắt mạch). Lúc này, mọi message mới đến sẽ bị từ chối gọi ra ngoài ngay lập tức để bảo vệ tài nguyên luồng của hệ thống.
  3. **Dead Letter Queue (DLQ):** Nếu một tin nhắn đã retry vượt quá số lần quy định (ví dụ: tối đa 5 lần) mà vẫn thất bại, hệ thống sẽ tự động chuyển tin nhắn đó sang một Queue đặc biệt gọi là **DLQ (Hàng đợi tin nhắn chết)**. Tại đây, một service giám sát sẽ cảnh báo (Telegram/Slack) cho kỹ sư hệ thống kiểm tra thủ công, hoặc lưu xuống Database để xử lý hậu kỳ (gửi bù) khi đối tác hoạt động trở lại.

### Kịch bản 2: Chiến dịch đột xuất làm Traffic tăng vọt gấp 5 lần (Spike Traffic) dẫn đến nguy cơ OOM (Tràn bộ nhớ)
* **Rủi ro:** Nếu dùng `@Async` của Spring, lượng Task tạo mới nạp vào `LinkedBlockingQueue` mặc định (vốn là vô hạn) vượt quá dung lượng RAM hiện tại, JVM sẽ crash lập tức vì lỗi `java.lang.OutOfMemoryError: Java heap space`.
* **Giải pháp kiến trúc xử lý (Cơ chế Backpressure & Rate Limiting):**
  1. **Nguyên lý Pull-based Model (Mô hình kéo):** Bắt buộc chuyển sang Phương án 2 hoặc 3. Hệ thống sinh sự kiện (Publisher/Producer) chỉ làm một nhiệm vụ duy nhất là đẩy thật nhanh 1 triệu hoặc 5 triệu bản ghi sự kiện vào Broker/Kafka rồi kết thúc request giải phóng API cho người dùng. Khối lượng tin nhắn khổng lồ này nằm an toàn ở bộ nhớ đĩa của Broker chứ không nằm ở RAM của ứng dụng Spring Boot. Các Consumer sẽ chủ động kéo (Pull) tin nhắn về xử lý theo tốc độ mà nó có thể chịu đựng.
  2. **Cấu hình Bounded Queue & Rejection Policy (Nếu vẫn dùng `@Async` nội bộ bắt buộc):** Phải giới hạn nghiêm ngặt kích thước của Queue chứa Task thông qua `setQueueCapacity(10000)`. Khi vượt quá 10,000 tin nhắn đang chờ, ta phải cấu hình `RejectedExecutionHandler` sử dụng chiến lược `ThreadPoolExecutor.CallerRunsPolicy()`. Chiến lược này ép luồng chính (Main Thread đang gọi API) phải tự đi xử lý tác vụ gửi mail thay vì phân tách luồng mới. Việc này sẽ làm chậm tốc độ nhận request tại API Gateway một cách tự nhiên, tạo ra cơ chế kiểm soát ngược (Backpressure) giúp bảo vệ RAM hệ thống.
  3. **Rate Limiting tích hợp:** Cấu hình tốc độ gửi tối đa (Ví dụ: tối đa 200 SMS/giây) dựa trên giới hạn băng thông mà nhà mạng cấp thông qua cấu hình Bucket4j hoặc Redis Rate Limiter tại Consumer, đảm bảo tuân thủ cam kết chất lượng dịch vụ (SLA) với đối tác thứ ba.
