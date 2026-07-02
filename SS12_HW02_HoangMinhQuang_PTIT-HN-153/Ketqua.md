# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SOFTWARE REQUIREMENTS SPECIFICATION - SRS)
## TÍNH NĂNG: MỞ TÀI KHOẢN NGÂN HÀNG TRỰC TUYẾN QUA eKYC (ZERO MANUAL OPERATION)
**Dự án:** Số hóa quy trình mở thẻ trực tuyến - ABC Bank  
**Tiêu chuẩn tài liệu:** IEEE Std 830-1998  
**Phiên bản:** v1.0  
**Ngày lập:** 02/07/2026  
**Tác giả:** Senior Business Analyst & Software Architect (FinTech Division)  

---

## PHẦN 1: INTRODUCTION (GIỚI THIỆU)

### 1.1. Purpose (Mục đích)
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này xác định các yêu cầu kỹ thuật, chức năng và phi chức năng cho hệ thống tự động hóa hoàn toàn quy trình mở tài khoản và cấp thẻ trực tuyến thông qua công nghệ eKYC tại ngân hàng số ABC Bank. 
Tài liệu này đóng vai trò là căn cứ thiết kế hệ thống cho các Software Architect, tài liệu lập trình cho các Developer, và là cơ sở xây dựng kịch bản kiểm thử (Test Case) cho bộ phận Quality Assurance (QA).

### 1.2. Scope (Phạm vi hệ thống)
Hệ thống eKYC của ABC Bank bao gồm các ứng dụng và dịch vụ sau:
*   **Phạm vi thực hiện:**
    *   Cung cấp giao diện trực quan trên thiết bị di động (iOS/Android) để thu thập thông tin đăng ký cơ bản, hình chụp CCCD và quét khuôn mặt (Liveness Check).
    *   Tích hợp dịch vụ OCR tự động trích xuất thông tin từ CCCD và đối chiếu dữ liệu sinh trắc học (Face Matching).
    *   Kết nối thời gian thực với hệ thống Core Banking để cấp CIF, số tài khoản thanh toán và phát hành thẻ ảo ngay lập tức.
    *   Kiểm tra tự động danh sách đen AML/PEP/Blacklist nội bộ để phát hiện gian lận.
    *   Đạt trạng thái **Zero manual operation**: Tự động đưa ra quyết định phê duyệt hoặc từ chối dựa trên thuật toán và các chỉ số tin cậy mà không cần nhân viên kiểm soát phê duyệt thủ công.
*   **Phạm vi loại trừ (Out of Scope):**
    *   Hệ thống không xử lý việc in và chuyển phát thẻ vật lý (đây là quy trình hậu cần chạy sau thông qua đối tác vận chuyển).
    *   Không giải quyết luồng duyệt thủ công (Hồ sơ không đạt các tiêu chí tự động của eKYC sẽ bị từ chối thẳng và chuyển hướng khách hàng ra quầy).

### 1.3. Definitions, Acronyms and Abbreviations (Thuật ngữ và chữ viết tắt)

| Thuật ngữ / Viết tắt | Tên đầy đủ | Giải thích định nghĩa nghiệp vụ & kỹ thuật |
| :--- | :--- | :--- |
| **eKYC** | Electronic Know Your Customer | Quy trình định danh và xác thực khách hàng bằng phương thức điện tử trực tuyến, không cần gặp mặt trực tiếp. |
| **OCR** | Optical Character Recognition | Công nghệ nhận dạng ký tự quang học, dùng để chuyển đổi hình ảnh chữ viết (trên CCCD) thành văn bản số. |
| **Liveness Check** | Liveness Detection Check | Công nghệ xác thực thực thể sống, ngăn chặn việc giả mạo bằng ảnh chụp tĩnh, video phát lại hoặc mặt nạ silicon. |
| **Core Banking** | Core Banking System | Hệ thống phần mềm ngân hàng lõi quản lý thông tin khách hàng, tài khoản thanh toán, số dư và các giao dịch tài chính. |
| **CIF** | Customer Information File | Tệp thông tin khách hàng, chứa mã định danh duy nhất của mỗi khách hàng trong hệ thống Core Banking. |
| **PII** | Personally Identifiable Information | Thông tin định danh cá nhân (như họ tên, số CCCD, ngày sinh, số điện thoại) cần bảo vệ nghiêm ngặt theo quy định. |
| **AML / PEP** | Anti-Money Laundering / Politically Exposed Persons | Danh sách phòng chống rửa tiền và Danh sách những người có ảnh hưởng chính trị cần được giám sát đặc biệt. |
| **TPS** | Transactions Per Second | Số lượng giao dịch được hệ thống xử lý thành công trong một giây. |
| **FAR / FRR** | False Acceptance Rate / False Rejection Rate | Tỷ lệ chấp nhận sai (nhận nhầm người) và Tỷ lệ từ chối sai (từ chối nhầm người thật) của công nghệ sinh trắc học. |

---

## PHẦN 2: OVERALL DESCRIPTION (MÔ TẢ TỔNG QUAN)

### 2.1. Product Perspective (Góc nhìn sản phẩm)
Hệ thống eKYC được thiết kế theo kiến trúc Microservices hướng dịch vụ, tích hợp chặt chẽ trong hệ sinh thái Ngân hàng số của ABC Bank. Sơ đồ tương tác kiến trúc hệ thống như sau:

*   **Mobile App (Frontend):** Ứng dụng gốc (Native App) chạy trên Android/iOS để bắt hình ảnh, quay video và tương tác với người dùng.
*   **Digital Banking API Gateway (Middleware):** Cổng trung gian chịu trách nhiệm điều phối luồng dữ liệu, xác thực API, ghi nhật ký (logging) và cân bằng tải.
*   **eKYC Engine Microservice:** Chứa các thuật toán xử lý OCR, Liveness Check và Face Match.
*   **Fraud & Compliance Module:** Vi dịch vụ liên kết với các danh sách đen nội bộ và hệ thống AML/PEP quốc tế.
*   **Core Banking Connector:** Adapter kết nối trực tiếp với hệ thống Core Banking để thực hiện các nghiệp vụ tạo CIF, mở tài khoản và tạo thẻ.

```
[Mobile App] <--> [API Gateway] <--> [eKYC Engine Service (OCR/Face Match)]
                                <--> [Fraud & Compliance Service (AML/PEP)]
                                <--> [Core Banking Connector System]
```

### 2.2. User Classes and Characteristics (Phân loại người dùng)
Hệ thống chủ yếu phục vụ hai nhóm đối tượng chính:

*   **Khách hàng cá nhân (End Users):** Người dùng đại chúng có nhu cầu mở thẻ ngân hàng. Đặc điểm: Mong muốn quy trình nhanh chóng, giao diện đơn giản, dễ thao tác, phản hồi kết quả tức thì.
*   **Quản trị viên Hệ thống (System Administrators / DevOps):** Đội ngũ vận hành kỹ thuật của ngân hàng. Đặc điểm: Giám sát trạng thái hoạt động của hệ thống (Uptime, TPS, API Latency), điều chỉnh các ngưỡng quyết định tự động (Thresholds) và phân tích log lỗi khi xảy ra sự cố kỹ thuật.

### 2.3. Constraints (Các ràng buộc hệ thống)
*   **Ràng buộc pháp lý:**
    *   Tuân thủ nghiêm ngặt **Thông tư 16/2020/TT-NHNN** của Ngân hàng Nhà nước Việt Nam về việc hướng dẫn mở tài khoản thanh toán bằng phương thức điện tử (eKYC).
    *   Tuân thủ **Nghị định 13/2023/NĐ-CP** về Bảo vệ dữ liệu cá nhân, đảm bảo thu thập dữ liệu sinh trắc học phải được sự đồng ý của khách hàng và dữ liệu không được rò rỉ.
    *   Tuân thủ **Luật An ninh mạng 2018**, lưu trữ dữ liệu người dùng Việt Nam trên máy chủ đặt tại Việt Nam.
*   **Ràng buộc công nghệ bảo mật:**
    *   Dữ liệu truyền tải giữa Mobile App và Backend bắt buộc sử dụng giao thức **HTTPS/TLS 1.3** và cơ chế **SSL Pinning** chống nghe lén dữ liệu (Man-in-the-middle attack).
    *   Ảnh chân dung, ảnh CCCD và thông tin PII khi lưu trữ trong cơ sở dữ liệu phải được mã hóa bằng thuật toán **AES-256** với khóa mã hóa được quản lý bởi thiết bị bảo mật phần cứng HSM (Hardware Security Module).
    *   Hệ thống đạt chuẩn an toàn bảo mật dữ liệu thẻ quốc tế **PCI-DSS Level 1**.

---

## PHẦN 3: SPECIFIC FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG CHI TIẾT)

### 3.1. Module 1: Đăng ký tài khoản & OTP (Sign-up & OTP Module)
*   **Mô tả:** Tiếp nhận thông tin khởi tạo của khách hàng và thực hiện xác thực kênh liên lạc (Số điện thoại) để ngăn chặn spam tài khoản ảo.
*   **Luồng xử lý chi tiết:**
    *   **REQ-F-1.1:** Hệ thống hiển thị giao diện yêu cầu người dùng nhập các trường thông tin: Số điện thoại (Bắt buộc), Địa chỉ Email (Bắt buộc).
    *   **REQ-F-1.2:** Hệ thống kiểm tra định dạng số điện thoại (đầu số nhà mạng Việt Nam hợp lệ, đủ 10 chữ số) và định dạng email.
    *   **REQ-F-1.3:** Hệ thống tự động kiểm tra xem Số điện thoại và Email này đã tồn tại trên cơ sở dữ liệu của ABC Bank hay chưa. Nếu đã tồn tại, hiển thị thông báo lỗi: *"Số điện thoại hoặc Email đã được đăng ký sử dụng dịch vụ tại ABC Bank."*
    *   **REQ-F-1.4:** Hệ thống phát sinh mã OTP ngẫu nhiên gồm 6 chữ số, lưu trữ mã OTP trong bộ nhớ đệm (Redis) với thời gian hết hạn (TTL) là 180 giây.
    *   **REQ-F-1.5:** Hệ thống gọi API SMS Gateway để gửi mã OTP đến số điện thoại đăng ký trong vòng tối đa 5 giây.
    *   **REQ-F-1.6:** Hệ thống cung cấp màn hình nhập OTP. Khách hàng nhập mã OTP và nhấn "Xác nhận".
        *   Nếu OTP nhập trùng khớp và chưa hết hạn: Chuyển sang Module 2.
        *   Nếu OTP nhập sai quá 3 lần liên tiếp: Khóa tính năng gửi OTP tới số điện thoại này trong vòng 15 phút.
        *   Nếu quá 180 giây khách hàng chưa xác nhận: Mã OTP cũ hết hiệu lực, hệ thống hiển thị nút "Gửi lại OTP".

### 3.2. Module 2: Upload & Đọc CCCD - OCR (Document Upload & OCR Module)
*   **Mô tả:** Chụp ảnh hai mặt CCCD, kiểm tra tính hợp lệ vật lý của ảnh chụp và trích xuất dữ liệu văn bản.
*   **Luồng xử lý chi tiết:**
    *   **REQ-F-2.1:** Hệ thống yêu cầu quyền truy cập Camera trên thiết bị di động. Hiển thị khung căn chỉnh (Overlay) tương ứng với tỷ lệ thẻ CCCD tiêu chuẩn.
    *   **REQ-F-2.2:** Hệ thống tự động quét và chụp hình ảnh mặt trước và mặt sau CCCD khi phát hiện giấy tờ nằm trọn trong khung hình và không rung lắc (Auto-capture).
    *   **REQ-F-2.3:** Kiểm tra chất lượng ảnh (Image Quality Validation): Hệ thống phân tích cục bộ trên App để phát hiện nếu ảnh chụp bị mờ (Out of focus Check), bị lóa sáng (Glare Check), bị mất góc (Boundary Check), hoặc là ảnh chụp màn hình/bản photo (Document Spoofing Check). Nếu vi phạm, yêu cầu khách hàng chụp lại ngay.
    *   **REQ-F-2.4:** Hệ thống mã hóa và tải ảnh lên máy chủ eKYC Engine để thực hiện OCR.
    *   **REQ-F-2.5:** Phân hệ OCR tiến hành trích xuất các trường dữ liệu: Số CCCD, Họ và tên, Ngày sinh, Giới tính, Quê quán, Địa chỉ thường trú, Ngày cấp, Ngày hết hạn.
    *   **REQ-F-2.6:** Hệ thống trả về dữ liệu văn bản và hiển thị lên màn hình xác nhận thông tin cho khách hàng.
        *   Các trường thông tin cốt lõi (Số CCCD, Họ tên, Ngày sinh) bị khóa chỉnh sửa (Read-only).
        *   Các trường thông tin khác (địa chỉ, ngày cấp...) cho phép khách hàng chỉnh sửa nếu OCR đọc sai.
        *   Khách hàng nhấn nút "Xác nhận thông tin" để chuyển sang bước tiếp theo.

### 3.3. Module 3: Xác thực khuôn mặt (Biometric Face Verification Module)
*   **Mô tả:** Kiểm tra thực thể sống để đảm bảo khách hàng đang trực tiếp thực hiện giao dịch và đối chiếu khuôn mặt với ảnh trên CCCD.
*   **Luồng xử lý chi tiết:**
    *   **REQ-F-3.1:** Hệ thống yêu cầu quyền truy cập Camera trước và hiển thị khung hình oval để định vị khuôn mặt của khách hàng.
    *   **REQ-F-3.2:** Hệ thống kích hoạt thuật toán **Active Liveness Check**: Yêu cầu khách hàng thực hiện ngẫu nhiên 3 hành động trong danh sách (Ví dụ: Quay đầu sang trái, Quay đầu sang phải, Nhìn thẳng và mỉm cười, Nháy mắt).
    *   **REQ-F-3.3:** Phân hệ Liveness Check thu thập luồng video (Video Stream) và tính toán điểm số thực thể sống (Liveness Score). Ngưỡng đạt yêu cầu: **Liveness Score > 98%**.
    *   **REQ-F-3.4:** Phân hệ Face Matching thực hiện trích xuất các điểm đặc trưng hình học khuôn mặt từ video chụp trực tiếp và so sánh với ảnh chân dung trên thẻ CCCD (đã trích xuất ở Module 2).
    *   **REQ-F-3.5:** Hệ thống trả về chỉ số tương đồng khuôn mặt (Face Similarity Score) dưới dạng phần trăm (0 - 100%). Ngưỡng đạt yêu cầu: **Similarity Score >= 90%**.

### 3.4. Module 4: Kích hoạt tài khoản tự động "Zero manual operation" (Automated Activation Module)
*   **Mô tả:** Đối chiếu quy tắc nghiệp vụ cuối cùng, thực hiện tra cứu rủi ro tự động, khởi tạo tài khoản trên Core Banking và kích hoạt thẻ ảo cho khách hàng ngay lập tức.
*   **Luồng xử lý chi tiết:**
    *   **REQ-F-4.1 (Kiểm tra điều kiện phê duyệt tự động):** Hệ thống tổng hợp kết quả của các khâu kiểm tra và thực hiện so khớp với Bộ ma trận quyết định tự động:
        *   Nếu (Liveness Score > 98%) AND (Similarity Score >= 90%) AND (Điểm tin cậy OCR từng trường > 95%) AND (CCCD còn hạn sử dụng) -> Chuyển sang bước REQ-F-4.2.
        *   Nếu không thỏa mãn bất kỳ điều kiện nào -> Chuyển sang bước REQ-F-4.6 (Từ chối tự động).
    *   **REQ-F-4.2 (Đối chiếu danh sách đen - Fraud & AML Check):** Hệ thống tự động gọi API kiểm tra thông tin định danh (Số CCCD, Họ tên, Số điện thoại) với CSDL Blacklist nội bộ và các danh sách trừng phạt AML/PEP.
        *   Nếu kết quả kiểm tra trùng khớp (Match found) -> Chuyển sang REQ-F-4.6 (Từ chối do rủi ro pháp lý).
        *   Nếu kết quả kiểm tra không trùng khớp (No match) -> Chuyển sang bước REQ-F-4.3.
    *   **REQ-F-4.3 (Khởi tạo thông tin trên Core Banking):** Hệ thống gọi API Core Banking để:
        *   Tạo hồ sơ thông tin khách hàng (mã CIF mới).
        *   Mở tài khoản thanh toán mặc định theo mã CIF vừa tạo.
    *   **REQ-F-4.4 (Kích hoạt thẻ ảo):** Sau khi có số tài khoản, hệ thống tự động phát hành thẻ ảo gắn liền với tài khoản đó, khởi tạo thông tin thẻ (Số thẻ 16 chữ số, Ngày hết hạn, CVV) trong trạng thái hoạt động trực tuyến.
    *   **REQ-F-4.5 (Thông báo thành công):** Hệ thống lưu trạng thái hồ sơ là "Thành công - Mở tài khoản tự động". Gửi thông báo đẩy (Push) trên ứng dụng, gửi SMS chứa số tài khoản mới, và gửi Email chứa thông tin chào mừng kèm tài liệu hướng dẫn sử dụng thẻ ảo.
    *   **REQ-F-4.6 (Quy trình từ chối tự động):**
        *   Cập nhật trạng thái hồ sơ đăng ký là "Từ chối tự động".
        *   Lưu trữ chi tiết nguyên nhân từ chối vào Cơ sở dữ liệu để phục vụ kiểm toán và báo cáo vận hành.
        *   Hiển thị thông báo rõ ràng cho khách hàng trên màn hình Mobile App về lý do từ chối (Ví dụ: *"Ảnh giấy tờ bị lóa sáng"* hoặc *"Định dạng khuôn mặt không trùng khớp với ảnh trên giấy tờ"*), hướng dẫn cách thực hiện lại hoặc hướng dẫn ra quầy giao dịch nếu hệ thống phát hiện rủi ro cao.

---

## PHẦN 4: NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

### 4.1. Security Requirements (Yêu cầu Bảo mật)
*   **REQ-NF-1.1:** Dữ liệu hình ảnh CCCD và video khuôn mặt của khách hàng chỉ được lưu giữ trên bộ nhớ đệm (RAM) trong quá trình xử lý eKYC. Khi quy trình kết thúc (thành công hoặc thất bại), các hình ảnh/video gốc phải được lưu trữ trong thư mục mã hóa tách biệt của máy chủ lưu trữ (Storage Server) có cấu hình tường lửa lớp trong, cấm truy cập trực tiếp từ Internet.
*   **REQ-NF-1.2:** Sử dụng kỹ thuật mã hóa dữ liệu nghỉ (Encryption-at-Rest) áp dụng thuật toán **AES-256** cho toàn bộ bảng chứa dữ liệu cá nhân (Họ tên, Số CCCD, Địa chỉ, Số điện thoại) trong Database.
*   **REQ-NF-1.3:** Tích hợp kiểm tra bảo mật API thông qua cơ chế ký số tin nhắn (Message Signature) sử dụng thuật toán **HMAC-SHA256** để đảm bảo tính toàn vẹn của dữ liệu truyền đi từ ứng dụng di động, chống giả mạo thông tin kết quả eKYC.

### 4.2. Performance Requirements (Yêu cầu Hiệu năng)
*   **REQ-NF-2.1 (Thời gian phản hồi API):**
    *   Thời gian phản hồi (Latency) của API nhận dạng OCR giấy tờ không được vượt quá **1.5 giây** cho mỗi mặt CCCD.
    *   Thời gian xử lý API so khớp khuôn mặt và Liveness Check không được vượt quá **2.5 giây**.
    *   Thời gian gọi API Core Banking để tạo CIF, số tài khoản thanh toán và tạo thẻ ảo không vượt quá **3.0 giây**.
*   **REQ-NF-2.2 (Khả năng chịu tải):** Hệ thống phải duy trì hiệu năng xử lý ổn định với mức tải tối thiểu là **200 giao dịch mở tài khoản hoàn tất thành công trong một giây (200 TPS)**, và có khả năng chịu tải đỉnh (Peak Load) lên đến **1,000 TPS** trong các chiến dịch marketing mà không gây treo hệ thống hay mất mát dữ liệu.

### 4.3. Availability Requirements (Yêu cầu Độ sẵn sàng)
*   **REQ-NF-3.1:** Hệ thống eKYC phải hoạt động liên tục với chỉ số sẵn sàng tối thiểu **99.99%** (tổng thời gian ngừng hoạt động ngoài kế hoạch không quá 52.5 phút mỗi năm).
*   **REQ-NF-3.2:** Khôi phục sau sự cố: Thời gian phục hồi hệ thống tối đa (**RTO - Recovery Time Objective**) khi xảy ra lỗi thảm họa phần cứng là dưới **15 phút**. Chỉ số mất mát dữ liệu tối đa cho phép (**RPO - Recovery Point Objective**) là **0 giây** (không chấp nhận mất mát bất kỳ bản ghi đăng ký tài khoản nào nhờ cơ chế sao lưu dữ liệu thời gian thực Active-Active).

---

## PHẦN 5: VISUAL DIAGRAM (SƠ ĐỒ UML USE CASE)

Sơ đồ Use Case dưới đây thể hiện các mối quan hệ tương tác giữa Khách hàng (Customer), các phân hệ nghiệp vụ thuộc hệ thống eKYC của ABC Bank và các hệ thống liên kết bên thứ ba / nội bộ ngân hàng:

### 5.1. Hình ảnh Sơ đồ Use Case (Rendered Image)

![Sơ đồ Use Case Diagram](https://mermaid.ink/img/eyJjb2RlIjoiZmxvd2NoYXJ0IFRCXG4gICAgc3ViZ3JhcGggQWN0b3JzIFtUYWMgbmgibiBo4buHIHRo4buRbmddXG4gICAgICAgIEN1c3RvbWVyW1wi85+UpCBLaMOhY2ggaMOgbmdcIl1cbiAgICAgICAgZUtZQ0VuZ2luZVtcIvCfkqQgZUtZQyBFbmdpbmUgKE9DUiAmIEJpb21ldHJpY3MpXCJdXG4gICAgICAgIEZyYXVkU3lzdGVtW1wi85+aOSBGcmF1ZCAmIENvbXBsaW5jZSBTeXN0ZW1cIl1cbiAgICAgICAgQ29yZUJhbmtpbmdbXCLwn4e4IENvcmUgQmFua2luZyBTeXN0ZW1cIl1cbiAgICAgICAgTm90aVN5c3RlbVtcIvCfk6UgTm90aWZpY2F0aW9uIFN5c3RlbSAoU01TL0VtYWlsKVwiXVxuICAgIGVuZFxuXG4gICAgc3ViZ3JhcGggU3lzdGVtQm91bmRhcnkgW1wiSOG7hyB0aOG7kW5nIG3hu58gdMOgaSBraG/huqNuIHRy4buxYyB0dXnhur9uIGVLWUMgKEFCQyBCYW5rKVwiXVxuICAgICAgICBVQzAxKFtcIlVDMDE6IMSQxINuZyBrw70gdGjDtG5nIHRpbiBjxqEgYuG6o25cIl0pXG4gICAgICAgIFVDMDIoW1wiVUMwMjogQ2jhu6VwICYgVHLDrWNoIHh14bqldCB0aMO0bmcgdGluIENDQ0RcIl0pXG4gICAgICAgIFVDMDMoW1wiVUMwMzogWMOhYyB0aOG7sWMgc2luaCB0cuG6rWMgaOG7j2NcIl0pXG4gICAgICAgIFVDMDQoW1wiVUMwNDogS2nhu4NtIHRyYSBwaMOybmcgY2jhu5FuZyBnaWFuIGzhuq1uXCJdKVxuICAgICAgICBVQzA1KFtcIlVDMDU6IFBow6ogZHV54buZdCBt4bufIHRo4bq7IHThu7EgxJHhu5luZ1wiXSlcbiAgICAgICAgVUMwNihbXCJVQzA2OiBU4bqhbyBDSUYgJiBD4bqlcCB0aOG6uyDhuqFvXCJdKVxuICAgICAgICBVQzA3KFtcIlVDMDc6IE5o4bqtbiB0aMO0bmcgdG8gbmcgJiBLw6ljaCBob+G6oXQgdGjhuq1cIl0pXG4gICAgZW5kXG5cbiAgICBDdXN0b21lciAtLT4gVUMwMVxuICAgIEN1c3RvbWVyIC0tPiBVQzAyXG4gICAgQ3VzdG9tZXIgLS0+IFVDMDNcbiAgICBDdXN0b21lciAtLT4gVUMwN1xuXG4gICAgVUMwMiAtLT4gZUtZQ0VuZ2luZVxuICAgIFVDMDMgLS0+IGVLWUNFbmdpbmVcblxuICAgIFVDMDQgLS0+IEZyYXVkU3lzdGVtXG5cbiAgICBVQzA1IC0tPiBlS1lDRW5naW5lXG4gICAgVUMwNSAtLT4gRnJhdWRTeXN0ZW1cblxuICAgIFVDMDYgLS0+IENvcmVCYW5raW5nXG5cbiAgICBVQzA3IC0tPiBOb3RpU3lzdGVtXG5cbiAgICBVQzA1IC0uLT58aW5jbHVkZXwgVUMwNFxuICAgIFVDMDUgLS4tPnxpbmNsdWRlfCBVQzA2XG4gICAgVUMwNiAtLT58aW5jbHVkZXwgVUMwNyIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0In19)

> 💡 *Mẹo: Nếu hình ảnh trên không tải được do kết nối internet, bạn có thể xem trực tiếp bằng cách sao chép đoạn mã nguồn bên dưới và dán vào công cụ [Mermaid Live Editor](https://mermaid.live).*

### 5.2. Mã nguồn Sơ đồ (Mermaid Source Code)

```mermaid
flowchart TB
    %% Định nghĩa các Actor ở phía ngoài
    subgraph Actors [Tác nhân hệ thống]
        Customer["👤 Khách hàng"]
        eKYCEngine["🤖 eKYC Engine (OCR & Biometrics)"]
        FraudSystem["🛡️ Fraud & Compliance System"]
        CoreBanking["🏦 Core Banking System"]
        NotiSystem["📨 Notification System (SMS/Email)"]
    end

    %% Định nghĩa ranh giới hệ thống
    subgraph SystemBoundary ["Hệ thống mở tài khoản trực tuyến eKYC (ABC Bank)"]
        UC01(["UC01: Đăng ký thông tin cơ bản"])
        UC02(["UC02: Chụp & Trích xuất thông tin CCCD"])
        UC03(["UC03: Xác thực sinh trắc học"])
        UC04(["UC04: Kiểm tra phòng chống gian lận"])
        UC05(["UC05: Phê duyệt mở thẻ tự động"])
        UC06(["UC06: Tạo CIF & Cấp thẻ ảo"])
        UC07(["UC07: Nhận thông báo & Kích hoạt thẻ"])
    end

    %% Các tương tác của Khách hàng
    Customer --> UC01
    Customer --> UC02
    Customer --> UC03
    Customer --> UC07

    %% Các kết nối đến Hệ thống eKYC Engine
    UC02 --> eKYCEngine
    UC03 --> eKYCEngine

    %% Các kết nối đến Hệ thống Fraud & Compliance
    UC04 --> FraudSystem

    %% Các kết nối phục vụ phê duyệt tự động
    UC05 --> eKYCEngine
    UC05 --> FraudSystem

    %% Các kết nối đến Core Banking
    UC06 --> CoreBanking

    %% Các kết nối đến Notification System
    UC07 --> NotiSystem

    %% Các mối quan hệ logic giữa các Use Cases
    UC05 -.->|include| UC04
    UC05 -.->|include| UC06
    UC06 -.->|include| UC07
```

---
*(Hết tài liệu)*
