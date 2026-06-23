# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ

## Prompt học tập kiến thức kỹ thuật nâng cao

```text
Bạn là một System Architect kiêm Senior Java Developer có nhiều kinh nghiệm về Spring Boot và Spring WebFlux.

Bối cảnh:

Tôi đang xây dựng hệ thống thương mại điện tử. Sau khi đơn hàng được đặt thành công, hệ thống cần đồng bộ dữ liệu sang API của đơn vị vận chuyển (Giao Hàng Nhanh hoặc Viettel Post). Để không làm chậm luồng xử lý của người dùng, tôi muốn sử dụng WebClient để gọi API theo cơ chế bất đồng bộ (Asynchronous/Non-blocking).

Yêu cầu:

Đừng viết code ngay.

### 1. Level-based Explanation

Giải thích cơ chế hoạt động của WebClient theo 2 cấp độ:

- Cấp độ 1: dành cho người mới bắt đầu, sử dụng ví dụ đời thực như đặt món ăn tại nhà hàng.
- Cấp độ 2: dành cho Senior Developer, giải thích bằng các khái niệm Event Loop, Reactive Streams, Publisher, Subscriber, Mono và Flux.

### 2. Comparative Analysis

Lập bảng so sánh giữa RestTemplate và WebClient theo các tiêu chí:

- Cơ chế hoạt động
- Blocking / Non-blocking
- Thread sử dụng
- Mức tiêu thụ RAM
- Khả năng mở rộng
- Khả năng xử lý đồng thời 10.000 request
- Trường hợp nên sử dụng

### 3. Practical Examples

Viết class DeliveryIntegrationService bằng Spring Boot sử dụng WebClient để gửi POST request tới API vận chuyển.

Yêu cầu kỹ thuật:

- Sử dụng WebClient.
- Connection Timeout = 5 giây.
- Retry tối đa 3 lần nếu Timeout hoặc lỗi mạng.
- Sau khi Retry vẫn thất bại thì ném ngoại lệ.
- Ghi log bằng @Slf4j.
- Code theo Java 17 và Spring Boot Best Practices.
```

---

# Minh chứng chạy thực tế

## AI Response

````text
AI:

1. Giải thích đa cấp độ

Cấp độ 1 (Người mới)

WebClient giống như việc gọi món tại nhà hàng.

Bạn gọi món rồi tiếp tục nói chuyện với bạn bè thay vì đứng chờ đầu bếp nấu xong.

Khi món ăn hoàn thành, nhân viên sẽ mang đến.

Đó chính là cơ chế Non-blocking.

--------------------------------------------

Cấp độ 2 (Senior Developer)

WebClient hoạt động dựa trên Spring WebFlux.

Request được xử lý theo Event Loop.

Reactive Streams giúp truyền dữ liệu bất đồng bộ.

Mono biểu diễn 0 hoặc 1 kết quả.

Flux biểu diễn nhiều kết quả.

Nhờ đó số lượng Thread được sử dụng rất ít nhưng vẫn có thể phục vụ hàng nghìn request đồng thời.

--------------------------------------------

2. So sánh

| Tiêu chí | RestTemplate | WebClient |
|----------|--------------|-----------|
| Cơ chế | Blocking | Non-blocking |
| Thread | 1 Thread/Request | Event Loop |
| RAM | Cao | Thấp |
| 10.000 Request | Khó mở rộng | Hỗ trợ rất tốt |
| Reactive | Không | Có |
| Khả năng mở rộng | Trung bình | Rất cao |

Kết luận:

Đối với hệ thống có lượng truy cập lớn hoặc cần gọi API bất đồng bộ, WebClient là lựa chọn phù hợp hơn RestTemplate.

--------------------------------------------

3. DeliveryIntegrationService

```java
@Service
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder builder) {

        this.webClient = builder
                .baseUrl("https://api.shipping.com")
                .clientConnector(
                        new ReactorClientHttpConnector(
                                HttpClient.create()
                                        .responseTimeout(Duration.ofSeconds(5))
                        ))
                .build();
    }

    public Mono<Void> sendOrder(Order order) {

        return webClient.post()
                .uri("/orders")
                .bodyValue(order)
                .retrieve()
                .bodyToMono(Void.class)
                .retry(3)
                .doOnSuccess(v ->
                        log.info("Order sent successfully."))
                .doOnError(e ->
                        log.error("Delivery API failed.", e));
    }
}
```
````

## Mã nguồn Java

```java
@Service
@Slf4j
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder builder) {

        this.webClient = builder
                .baseUrl("https://api.shipping.com")
                .clientConnector(
                        new ReactorClientHttpConnector(
                                HttpClient.create()
                                        .responseTimeout(Duration.ofSeconds(5))
                        ))
                .build();
    }

    public Mono<Void> sendOrder(Order order) {

        return webClient.post()
                .uri("/orders")
                .bodyValue(order)
                .retrieve()
                .bodyToMono(Void.class)
                .retry(3)
                .doOnSuccess(v ->
                        log.info("Order synchronized successfully."))
                .doOnError(e ->
                        log.error("Delivery API error.", e));
    }
}
```
