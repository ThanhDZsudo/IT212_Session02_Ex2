## BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

### 1. Ý tưởng/Yêu cầu thiết kế prompt:

Thiết kế một prompt áp dụng nguyên lý "Zero Trust". Loại bỏ hoàn toàn chuỗi ký tự API Key thật ra khỏi ngữ cảnh gửi đi,
thay thế bằng nhãn mô tả dữ liệu. Thiết lập bối cảnh nghiệp vụ rõ ràng kèm theo các ràng buộc nghiêm ngặt về mặt kiến
trúc bảo mật (sử dụng biến môi trường, kiểm tra điều kiện biên và xử lý ngoại lệ).

* **Nội dung Prompt sau khi tối ưu:**

> "Hãy viết một lớp `VNPayPaymentService` bằng Java để thực hiện chức năng thanh toán trực tuyến qua cổng VNPay. Yêu cầu
 thiết lập ràng buộc bảo mật nghiêm ngặt: Tuyệt đối không hardcode API Key hay bất kỳ thông tin nhạy cảm nào vào mã
 nguồn. Hãy sử dụng biến môi trường thông qua hàm `System.getenv()` để nạp khóa bí mật `VNPAY_SECRET_KEY` và URL kết nối.
 Đồng thời, viết thêm logic kiểm tra nếu các biến môi trường này bị thiếu (null hoặc trống) thì phải ném ra ngoại lệ
`IllegalStateException` kèm thông báo rõ ràng để đảm bảo an toàn hệ thống khi vận hành."

---

### 2. Minh chứng lịch sử trò chuyện (Text Block):

```text
[BẠN]:
Hãy viết một lớp `VNPayPaymentService` bằng Java để thực hiện chức năng thanh toán trực tuyến qua cổng VNPay. 
Yêu cầu thiết lập ràng buộc bảo mật nghiêm ngặt: Tuyệt đối không hardcode API Key hay bất kỳ thông tin nhạy cảm nào 
vào mã nguồn. Hãy sử dụng biến môi trường thông qua hàm `System.getenv()` để nạp khóa bí mật `VNPAY_SECRET_KEY` và URL 
kết nối. Đồng thời, viết thêm logic kiểm tra nếu các biến môi trường này bị thiếu (null hoặc trống) thì phải ném ra 
ngoại lệ `IllegalStateException` kèm thông báo rõ ràng để đảm bảo an toàn hệ thống khi vận hành.

[AI]:
Chào bạn, để đảm bảo an toàn bảo mật thông tin theo tiêu chuẩn doanh nghiệp và phòng tránh rò rỉ các khóa bí mật lên các
kho lưu trữ mã nguồn (Git), chúng ta cần loại bỏ hoàn toàn việc gán tĩnh (Hardcode). 

Dưới đây là mã nguồn lớp `VNPayPaymentService` bằng Java được thiết kế sạch, an toàn, nạp cấu hình thông qua biến 
môi trường và có cơ chế kiểm tra lỗi biên nghiêm ngặt:

import java.util.logging.Logger;

public class VNPayPaymentService {
    private static final Logger logger = Logger.getLogger(VNPayPaymentService.class.getName());
    
    private final String hashSecret;
    private final String vnpUrl;

    public VNPayPaymentService() {
        // BẢO MẬT: Đọc cấu hình từ biến môi trường (Environment Variables)
        this.hashSecret = System.getenv("VNPAY_SECRET_KEY");
        this.vnpUrl = System.getenv("VNPAY_URL");

        // KIỂM CHỨNG (Verify): Chặn lỗi biên và rủi ro vận hành nếu hệ thống thiếu cấu hình
        if (this.hashSecret == null || this.hashSecret.trim().isEmpty()) {
            throw new IllegalStateException("Hệ thống khởi tạo thất bại: Biến môi trường 'VNPAY_SECRET_KEY' chưa được cấu hình.");
        }
        
        if (this.vnpUrl == null || this.vnpUrl.trim().isEmpty()) {
            throw new IllegalStateException("Hệ thống khởi tạo thất bại: Biến môi trường 'VNPAY_URL' chưa được cấu hình.");
        }

        logger.info("VNPayPaymentService đã được khởi tạo an toàn và thành công.");
    }

    /**
     * Phương thức giả định xử lý tạo URL thanh toán VNPay
     */
    public String createPaymentUrl(long amount, String orderInfo) {
        // Logic xử lý tạo chuỗi băm và xây dựng URL thanh toán thực tế sẽ sử dụng hashSecret và vnpUrl ở đây
        logger.info("Đang tạo URL thanh toán cho đơn hàng số tiền: " + amount);
        
        // Ví dụ minh họa luồng xử lý an toàn
        return this.vnpUrl + "?amount=" + amount + "&orderInfo=" + orderInfo + "&secureHash=GENERATE_FROM_HASH_SECRET";
    }
}

Ưu điểm bảo mật của đoạn mã trên:
1. Không chứa thông tin nhạy cảm (Zero Hardcode): Toàn bộ thông tin bảo mật được đẩy ra ngoài mã nguồn, giúp mã nguồn 
an toàn khi chia sẻ hoặc đưa lên GitHub.
2. Kiểm thử an toàn chủ động: Hệ thống sẽ lập tức dừng lại (Crash-fast) ngay lúc khởi tạo lớp nếu người quản trị 
hệ thống quên chưa khai báo biến môi trường, phòng tránh các lỗi phát sinh ngoài ý muốn (NullPointerException) 
khi giao dịch đang diễn ra.