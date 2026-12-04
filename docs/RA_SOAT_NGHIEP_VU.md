# Rà soát nghiệp vụ giới thiệu du lịch và đặt tour

Ngày rà soát: 04/12/2026.

## 1. Kết luận và phạm vi kiểm tra

Nghiệp vụ trong README đủ nền tảng để tiếp tục xây dựng đề tài. Giữ hai nhóm chức năng: giới thiệu điểm đến, địa điểm, bài viết; và kinh doanh tour theo lịch khởi hành. Không cần đổi sang đề tài nail.

Đã đọc các phần 1–85 của README, đối chiếu mô hình dữ liệu với SQL gốc và đọc các luồng đặt tour, thanh toán, hủy, hoàn tiền, tài khoản, phân quyền, nội dung và báo cáo trong backend. Đây là rà soát tài liệu và mã nguồn tĩnh; chưa kiểm thử API với MySQL hoặc nghiệm thu chức năng thực tế.

Phải phân biệt ba mức: nghiệp vụ mô tả hợp lý, chính sách cụ thể đã chọn, và chức năng đã được triển khai đúng. Hiện tại mức thứ nhất đạt; hai mức còn lại cần hoàn thiện theo nội dung dưới đây.

## 2. Những phần đúng và cần giữ

| Nội dung | Nhận xét |
|---|---|
| Khách vãng lai, khách hàng, nhân viên, quản trị viên | Phù hợp. Khách vãng lai là người chưa xác thực, không cần một role trong bảng roles. |
| Destination → Attraction / Article → Tour liên quan | Đáp ứng phần giới thiệu du lịch, có giá trị ngoài việc bán tour. |
| Tour → Departure | Đúng: một sản phẩm có nhiều lần tổ chức, giá và sức chứa theo từng lần. |
| Booking → BookingPassenger | Đúng: người đặt không bắt buộc là người tham gia. |
| Booking → Payment / Refund | Đúng: hỗ trợ nhiều lần thanh toán và hoàn tiền. |
| Trạng thái booking và thanh toán riêng | Đúng: xác nhận đặt tour và mức thanh toán là hai thông tin khác nhau. |
| Lưu giá tại lúc đặt | Đúng; phải lưu cả giá từng loại khách và chính sách đã áp dụng. |
| Giữ chỗ, khóa dữ liệu và transaction | Đúng về yêu cầu; phải áp dụng xuyên suốt đặt, xác nhận, hết hạn và hủy. |
| Đánh giá sau khi hoàn thành | Đúng; mỗi booking có tối đa một đánh giá, chỉ chủ booking được đánh giá. |
| Phân quyền tại backend và lưu lịch sử | Đúng; thao tác nhạy cảm phải có người thực hiện, thời gian, trước/sau. |

## 3. Quy tắc cần làm rõ trước khi lập trình luồng đặt tour

Các lựa chọn dưới đây là **đề xuất triển khai**, chưa phải chính sách đã được chủ tiệm/doanh nghiệp hoặc người dùng xác nhận. Các giá trị phải cấu hình được, hiển thị cho khách trước khi đặt và lưu bản chụp vào booking. Không xem các ví dụ trong README là quy định chung của ngành du lịch.

### 3.1. Hành khách và sức chứa

- Đề xuất dùng nhóm tuổi minh họa sẵn trong README: người lớn từ 12 tuổi, trẻ em từ 5 đến dưới 12 tuổi, em bé dưới 5 tuổi. Tuổi được tính theo ngày sinh và ngày khởi hành, không lấy năm khởi hành trừ năm sinh.
- Bản đầu giữ quy tắc đã viết ở mục 18: mọi hành khách, kể cả em bé, đều chiếm một đơn vị sức chứa của tour. Đây là sức chứa vận hành của tour, không phải mô hình ghế máy bay hay phòng khách sạn.
- Số lượng phải là số nguyên hữu hạn, không âm, có ít nhất một người lớn. Danh sách hành khách phải đủ số lượng và đúng từng nhóm tuổi; ngày sinh không được ở tương lai.
- Họ tên và ngày sinh là dữ liệu bắt buộc để phân nhóm tuổi. CCCD/hộ chiếu chỉ bắt buộc theo yêu cầu cụ thể của sản phẩm; không yêu cầu mọi em bé có CCCD.
- Nếu cần mô hình em bé không chiếm ghế, phải tách số hành khách và số chỗ trước khi đổi công thức, không chỉ sửa giao diện.

### 3.2. Lịch khởi hành và giá

- Giá trên tour là giá tham khảo; giá trong departure được chọn là giá dùng để lập booking. Giá “từ” trên danh sách nên lấy từ các departure còn nhận khách, kèm điều kiện rõ ràng.
- Phải có mốc đóng đặt chỗ và thời điểm khởi hành rõ ràng. Schema hiện chỉ có DATE nên chưa kiểm tra được giờ đóng đăng ký; khi bổ sung dùng UTC để lưu thời điểm, hiển thị theo Asia/Ho_Chi_Minh.
- `FULL` nghĩa là hết sức chứa, không đồng nghĩa đạt số khách tối thiểu. Đạt số khách tối thiểu được tính từ số chỗ đã xác nhận.
- Không cho giảm capacity xuống dưới số chỗ đã giữ hợp lệ cộng số chỗ đã xác nhận. Không sửa trực tiếp hai bộ đếm bằng form quản trị.
- Khi đã có booking, đổi ngày khởi hành phải qua quy trình thông báo và xử lý booking bị ảnh hưởng. Lưu ngày khởi hành gốc hoặc lịch sử thay đổi để kiểm tra chính sách tuổi/hủy đã áp dụng.
- Phụ phí phải do backend tra theo dịch vụ/chính sách hợp lệ. Khách gửi lựa chọn dịch vụ, không được tự quyết định số tiền phụ phí.
- Lưu giá từng nhóm khách, danh sách phụ phí, số tiền giảm, tổng tiền, nhóm tuổi, tỷ lệ cọc và chính sách hủy tại lúc đặt. Nếu giá thay đổi trước khi tạo booking, trả báo giá mới để khách xác nhận lại.
- VND được tính theo số đồng nguyên. Booking có tổng tiền bằng 0 sau giảm giá được xác nhận trực tiếp trong transaction tạo booking, không tạo giao dịch 0 đồng giả làm thanh toán.

### 3.3. Giữ chỗ và đặt cọc

- Đề xuất bản đầu giữ chỗ 15 phút; mức cọc tối thiểu 30% tổng tiền sau giảm giá, làm tròn lên số đồng. Hai thông số này được lấy từ cấu hình và chụp vào booking.
- Trong bản đầu chỉ tạo yêu cầu thanh toán cho đủ mức cọc tối thiểu hoặc toàn bộ số tiền còn lại. Không cho nhập khoản nhỏ hơn mức cọc đầu tiên; nhờ vậy tránh trường hợp đã thu tiền một phần nhưng booking vẫn hết hạn vì chưa đủ cọc.
- Khi đủ cọc hợp lệ và giữ chỗ vẫn còn hiệu lực, chuyển đúng số chỗ của booking từ đang giữ sang đã xác nhận một lần. Thanh toán nốt không cộng thêm chỗ.
- Deadline thanh toán phần còn lại cần cấu hình, đề xuất trước khởi hành 24 giờ. Khi đã sát deadline, yêu cầu thanh toán đủ ngay từ đầu; chỉ nhận đặt khi chưa tới mốc đóng đăng ký.
- Quá hạn thanh toán phần còn lại: đưa vào danh sách cần nhân viên xử lý, thông báo khách; không tự tịch thu tiền hoặc xóa booking.
- Có tác vụ hết hạn định kỳ và bước kiểm tra hết hạn ngay trong luồng ghi dữ liệu. Khi hết giữ chỗ mà chưa có giao dịch thành công, đánh dấu EXPIRED và trả chỗ đúng một lần.
- Callback thanh toán đến sau khi chỗ đã hết hạn không được tự xác nhận hoặc lấy chỗ của booking khác. Ghi nhận giao dịch thực tế, đưa vào đối soát và tạo xử lý hoàn tiền phù hợp.
- Các luồng tranh chấp cùng khóa dữ liệu theo một thứ tự nhất quán và kiểm tra lại trạng thái trong transaction. Không chỉ kiểm tra ở giao diện.

### 3.4. Thanh toán và hoàn tiền

- Bản đầu có thể dùng chuyển khoản được nhân viên đối soát; tích hợp cổng online dùng môi trường thử nghiệm khi có cấu hình. Không hiển thị đã thanh toán khi khách chỉ nhấn nút xác nhận chuyển khoản.
- Khách chỉ được tạo yêu cầu thanh toán ở trạng thái PENDING. SUCCESS chỉ đến từ đối soát được phân quyền hoặc callback đã được xác minh phía máy chủ.
- Gắn khóa chống xử lý lặp cho yêu cầu thanh toán/hoàn tiền; đặt unique cho mã giao dịch phía nhà cung cấp khi có. Mã ngẫu nhiên mới mỗi lần gửi không ngăn được một yêu cầu bị xử lý nhiều lần.
- Giao dịch SUCCESS không được đổi tùy ý thành FAILED; sai lệch cần giao dịch điều chỉnh hoặc hoàn tiền có lịch sử. Lỗi của một lần thanh toán không làm mất khoản đã thu từ lần trước.
- Chỉ chủ booking được xem giao dịch của mình; nhân viên và quản trị viên xem trong phạm vi nghiệp vụ được cấp.
- Khi nhận callback phải kiểm tra chữ ký, mã đơn, số tiền, loại tiền, trạng thái giao dịch và booking liên quan. Redirect về ứng dụng chỉ phục vụ hiển thị và tải lại kết quả từ backend.
- Khoản thực thu hợp lệ đến sau khi booking kết thúc hoặc vượt số tiền phải thu cần được đối soát; không được bỏ qua tiền thực nhận hay xác nhận vượt chỗ.
- Phí hủy phải xác định rõ tính trên tổng booking hay số đã trả. Đề xuất bản đầu tính trên tổng booking theo bảng phí cấu hình, hiển thị trước khi khách xác nhận hủy.
- `tiền hoàn được duyệt = max(0, tổng tiền đã thu thành công - phí hủy)`. Tổng các khoản hoàn thành công không vượt khoản được duyệt và không vượt tiền đã thu.
- Khi duyệt thêm khoản hoàn, phải trừ cả các khoản đang chờ/đang xử lý để tránh hai nhân viên cùng hoàn một số tiền. Payment được liên kết phải thuộc đúng booking và đã thu thành công.
- `paid_amount` lưu tổng thực thu lịch sử, không bị trừ mất khi hoàn. Tiền đã hoàn là tổng Refund SUCCESS. Không sinh khoản phải thu mới cho booking đã hủy.
- Doanh nghiệp hủy chuyến: đề xuất hoàn toàn bộ tiền đã thu còn chưa hoàn, không áp phí hủy của khách; áp dụng cả booking có thanh toán đến muộn sau hủy.

### 3.5. Hủy, khuyến mãi và thống kê

- Tách yêu cầu hủy thành dữ liệu riêng với PENDING/APPROVED/REJECTED, có thời điểm yêu cầu, phí được báo, xác nhận của khách và người duyệt. Gửi yêu cầu không có nghĩa booking đã hủy.
- Dùng thời điểm yêu cầu hợp lệ để tính khoảng cách tới khởi hành; lưu báo giá hủy. Việc nhân viên xử lý chậm không tự tăng phí đã báo cho khách.
- Khi yêu cầu hủy đang chờ, tạm chặn thanh toán mới; callback cho giao dịch đã tạo trước đó vẫn được ghi nhận và đối soát. Chỗ vẫn giữ theo trạng thái booking; booking chưa trả tiền vẫn có thể hết hạn theo deadline và yêu cầu được đóng cùng lý do.
- Duyệt hủy, trả đúng loại chỗ và tạo hồ sơ hoàn tiền trong cùng transaction. Booking chưa thanh toán có thể hủy trực tiếp; không tạo Refund 0 đồng.
- Mỗi booking dùng tối đa một voucher trong bản đầu. Đề xuất giữ lượt voucher khi giữ chỗ, tiêu thụ khi xác nhận, giải phóng khi hết hạn/hủy trước xác nhận. Booking đã xác nhận rồi hủy không tự phục hồi lượt.
- Khóa quota voucher theo cả tổng lượt và người dùng để không dùng vượt khi đặt đồng thời. Xem trước giảm giá không tiêu thụ lượt.
- Báo cáo bản đầu dùng tiền thực thu theo `paid_at`, tiền hoàn theo `processed_at`, và thu ròng = thực thu - thực hoàn trong kỳ. Ghi nhãn rõ trên dashboard; không trình bày là báo cáo kế toán đã nghiệm thu.
- Tổng hợp thanh toán, booking và departure riêng trước khi ghép báo cáo để tránh nhân bản số khách/sức chứa khi một booking có nhiều payments.

### 3.6. Tài khoản, nội dung và dữ liệu

- Đề xuất bắt buộc email để hỗ trợ khôi phục mật khẩu; cho đăng nhập bằng email hoặc số điện thoại đã đăng ký. Chuẩn hóa email/số điện thoại trước kiểm tra trùng.
- Quên mật khẩu cần token có hạn, chỉ dùng một lần, lưu dạng băm và luồng đặt mật khẩu mới. Không trả token cho người gọi API công khai thay cho việc gửi email.
- Tài khoản bị khóa hoặc bị thay đổi quyền phải được chặn ở các yêu cầu sau, không đợi JWT cũ tự hết hạn. Đổi/khôi phục mật khẩu cần thu hồi phiên theo cơ chế đã chọn.
- Các API chi tiết công khai cũng phải kiểm tra trạng thái hiển thị của nội dung, không chỉ API danh sách. Tour nháp và điểm đến ẩn không được xem bằng cách đoán ID.
- Bản đầu chỉ ẩn/ngừng kinh doanh dữ liệu đã xuất bản hoặc phát sinh nghiệp vụ; xóa vật lý chỉ dành cho dữ liệu nháp chưa có liên kết.
- Chỉ thu thập CCCD/hộ chiếu khi sản phẩm cần; không trả dữ liệu định danh trong API công khai hoặc log. Chức năng hỗ trợ nếu giữ lại phải kiểm tra booking thuộc người gửi.
- Mỗi thông báo thuộc một người dùng. Push là kênh gửi, không thay thế bản ghi thông báo; từ chối quyền push không được làm hỏng luồng đặt tour.

## 4. Luồng trạng thái cần triển khai

| Đối tượng | Chuyển trạng thái chính | Điều kiện |
|---|---|---|
| Booking | PENDING → DEPOSIT_PENDING | Tạo yêu cầu thanh toán, chỗ còn được giữ. |
| Booking | PENDING / DEPOSIT_PENDING → CONFIRMED | Đủ cọc hợp lệ, còn giữ chỗ; hoặc booking 0 đồng hợp lệ. |
| Booking | PENDING / DEPOSIT_PENDING → EXPIRED | Hết hạn giữ chỗ, chưa có thực thu thành công. |
| Booking | PENDING / DEPOSIT_PENDING / CONFIRMED → CANCELLED | Hủy hợp lệ; đã trả tiền thì cần quy trình duyệt. |
| Booking | CONFIRMED → IN_PROGRESS → COMPLETED | Chuyến thực sự khởi hành/kết thúc, đáp ứng điều kiện thanh toán. |
| Yêu cầu hủy | PENDING → APPROVED / REJECTED | Nhân viên duyệt theo chính sách đã lưu; không cập nhật booking tùy ý. |
| Payment | PENDING → SUCCESS / FAILED | Đối soát hoặc nhà cung cấp xác minh; SUCCESS là kết quả cuối. |
| Refund | PENDING → PROCESSING → SUCCESS / FAILED | Có ngân sách hoàn còn lại; thử lại dùng cùng hồ sơ, tránh hoàn lặp. |

Đề xuất giảm trùng lặp: PENDING là chờ chọn cách thanh toán, DEPOSIT_PENDING là đã tạo yêu cầu thanh toán nhưng chưa đủ cọc; cả hai cùng deadline giữ chỗ. EXPIRED/CANCELLED/COMPLETED không được mở lại bằng nút đổi trạng thái tổng quát. Callback tiền đến muộn được xử lý đối soát riêng.

Trạng thái tổng hợp thanh toán được suy ra từ các giao dịch: UNPAID khi chưa có tiền; PARTIAL khi đã thu nhưng dưới mức cọc (chỉ tình huống ngoại lệ/đối soát); DEPOSITED khi đủ cọc nhưng chưa đủ tổng; PAID khi đủ tổng. REFUNDED_PARTIAL/FULL dựa trên tổng hoàn thành công so với tiền đã thu. PENDING/FAILED của một lần giao dịch không ghi đè số tiền lịch sử.

## 5. Khoảng cách giữa tài liệu và mã nguồn hiện có

Các nhận xét dưới đây là kết quả đọc mã, chưa phải lỗi đã tái hiện bằng kiểm thử runtime.

| Ưu tiên | Vị trí | Hiện trạng và việc cần sửa |
|---|---|---|
| P0 | `backend/src/routes/payments.js`, POST `/` | Yêu cầu đã đăng nhập có thể ghi Payment SUCCESS ngay; cần tách tạo yêu cầu và xác minh thanh toán. |
| P0 | `backend/src/routes/payments.js`, GET `/booking/:bookingId` | Chưa kiểm tra chủ booking/quyền nhân viên khi đọc giao dịch. |
| P0 | `backend/src/routes/bookings.js`, POST `/` | Số khách âm/lẻ chưa bị chặn đầy đủ, passengers có thể thiếu; surcharge nhận trực tiếp từ khách. |
| P0 | `backend/src/routes/bookings.js`, POST `/:id/cancel` | Gửi yêu cầu đã đổi CANCELLED, cập nhật chỗ không có transaction và suy loại chỗ từ bộ đếm chung; có thể trả sai hoặc lặp. |
| P0 | `backend/src/routes/admin.js`, PATCH `/bookings/:id/status` | Cho đổi trạng thái trực tiếp, không kiểm tra chuyển trạng thái/tiền/chỗ. |
| P0 | `backend/src/routes/admin.js`, `/refunds` | Chỉ so từng khoản hoàn với paid_amount, chưa chặn tổng nhiều khoản hoàn vượt tiền được phép, chưa khóa đồng thời. |
| P0 | `backend/src/routes/bookings.js`, `payments.js`, `index.js` | Có hold_expires_at nhưng chưa thấy tác vụ giải phóng giữ chỗ trong src hoặc chặn thanh toán theo deadline giữ chỗ. |
| P1 | `backend/src/routes/admin.js`, PATCH `/payments/:id/verify` | Có thể đổi SUCCESS thành FAILED nhưng code không tính lại tổng đã thu và số chỗ; cần trạng thái cuối và điều chỉnh có lịch sử. |
| P1 | `backend/src/routes/bookings.js`, validatePromotion | Kiểm tra quota rồi tăng used_count không khóa voucher; hai departure khác nhau có thể cùng vượt quota. |
| P1 | `backend/src/routes/auth.js`, `/forgot` | Mới trả token demo, chưa lưu/xác minh token hay đặt lại mật khẩu. Đăng ký chấp nhận thiếu email trong khi SQL NOT NULL. |
| P1 | `backend/src/middleware/auth.js` | JWT không kiểm tra trạng thái/quyền tài khoản hiện tại nên khóa tài khoản chưa vô hiệu hóa phiên cũ. |
| P1 | `backend/src/routes/tours.js`, `meta.js` | Một số API chi tiết chưa lọc tour nháp/điểm đến ẩn; tìm kiếm và lọc chưa phủ hết các tiêu chí README. |
| P1 | `backend/src/routes/admin.js`, quản lý departure | Cập nhật sức chứa/ngày/status chưa kiểm tra booking hiện hữu hoặc xử lý hủy toàn chuyến. |
| P1 | `backend/src/routes/admin.js`, `/reports/tours` | Join nhiều payments có thể nhân bản số khách/sức chứa; cần tổng hợp riêng. |
| P1 | `backend/src/routes/support.js` | Có dữ liệu hỗ trợ ngoài mô hình README nhưng chưa kiểm tra quyền sở hữu booking được liên kết. |

## 6. Bổ sung mô hình dữ liệu khi sửa backend

- Booking: README thiếu ba trường giá snapshot dù SQL đã có; đã bổ sung `adult_price`, `child_price`, `infant_price` vào mục 58. Cần thêm snapshot chính sách, deadline cọc/thanh toán và tổng tiền hoàn hoặc truy vấn từ sổ giao dịch.
- CancellationRequest: bảng yêu cầu hủy và báo giá hủy, không dùng `note` thay cho trạng thái/phí/người duyệt.
- Payment/Refund: khóa chống lặp, mã nhà cung cấp duy nhất khi có, liên kết và lịch sử đối soát.
- PromotionUsage: trạng thái giữ/tiêu thụ/giải phóng và liên kết booking duy nhất phù hợp. Các quota được kiểm tra bằng transaction.
- Departure: giờ khởi hành và deadline đóng đặt chỗ; bản ghi giữ chỗ hoặc cơ chế theo dõi nguồn chỗ của từng booking để trả đúng.
- Auth: bảng token khôi phục mật khẩu/phiên và cơ chế thu hồi; không lưu OTP/token thô.
- Bổ sung CHECK cho giá/số lượng/sức chứa hợp lệ; FK cho các liên kết còn thiếu như booking.promotion_id và refunds.processed_by. Không thay schema bằng cách chạy lại CREATE TABLE IF NOT EXISTS trên DB cũ; cần migration.
- Chọn một schema chuẩn sau khi so sánh `backend/sql/schema.sql` với SQL gốc; quản lý thay đổi bằng migration. Không import cả hai bộ seed vào dữ liệu đang vận hành.

## 7. Phạm vi xây dựng lại đề xuất cho 12 tuần

Mục tiêu là một luồng hoàn chỉnh có thể demo và kiểm thử, sau đó bổ sung các nhóm còn lại. Danh sách 32 chức năng “cốt lõi” trong README quá rộng để coi tất cả là bắt buộc cho bản đầu của một người.

| Giai đoạn | Sản phẩm |
|---|---|
| Tuần 1–2 | Chốt quy tắc, use case, luồng trạng thái, schema/migration và bản phác thảo màn hình. |
| Tuần 3–4 | Đăng nhập/đăng ký, thành phần UI dùng chung, khám phá điểm đến, danh sách và chi tiết tour. |
| Tuần 5–6 | Báo giá, hành khách, giữ chỗ, tạo booking; kiểm thử tranh chấp số chỗ và voucher. |
| Tuần 7–8 | Đối soát thanh toán, xác nhận booking, hủy/hoàn tiền; màn hình vận hành tương ứng. |
| Tuần 9–10 | Yêu thích, đánh giá, hồ sơ, thông báo; bản đồ hoặc tính năng thiết bị phù hợp nếu làm mobile. |
| Tuần 11–12 | Kiểm thử toàn luồng, sửa lỗi, đóng gói Android nếu làm mobile, tài liệu và demo/báo cáo. |

Đề xuất mobile cho khách hàng; quản trị và nhân viên dùng giao diện web. Repo hiện là React web, chưa có ứng dụng React Native/Flutter; việc làm responsive không tự biến website thành ứng dụng mobile. Lựa chọn framework mobile cần thống nhất trước khi tạo dự án mobile mới.

Thanh toán online sandbox, push từ xa, đăng nhập xã hội, chatbot/AI, hóa đơn PDF và gợi ý cá nhân hóa làm sau khi luồng chính ổn định. Khôi phục mật khẩu cần hoàn thành trước nghiệm thu nếu vẫn nằm trong phạm vi bàn giao; không coi endpoint demo là chức năng hoàn thành.

## 8. Danh sách màn hình để bắt đầu thiết kế

| Nhóm | Màn hình | Nghiệp vụ phải thể hiện |
|---|---|---|
| Khách vãng lai | Trang chủ, điểm đến, địa điểm, cẩm nang | Nội dung đã xuất bản, tour liên quan, trạng thái rỗng/lỗi/tải. |
| Khách hàng | Danh sách tour, tìm kiếm/lọc, chi tiết | Giá tham khảo và giá theo lịch, thời hạn nhận khách, số chỗ, lịch trình, chính sách. |
| Khách hàng | Nhập khách và liên hệ, xem lại báo giá | Đúng số hành khách, tuổi tại ngày đi, phụ phí, voucher, tiền cọc, chính sách đã chọn. |
| Khách hàng | Thanh toán, chi tiết booking | Đồng hồ giữ chỗ, tiền đã thu/còn lại, trạng thái giao dịch từ server, đối soát khi cần. |
| Khách hàng | Chuyến đi của tôi, yêu cầu hủy, hoàn tiền | Phí và tiền hoàn dự kiến trước xác nhận, trạng thái yêu cầu, lịch sử hoàn thực tế. |
| Khách hàng | Đăng nhập/đăng ký, khôi phục mật khẩu, hồ sơ, yêu thích, thông báo, đánh giá | Quyền truy cập dữ liệu cá nhân và điều kiện đánh giá. |
| Nhân viên | Booking, giao dịch, yêu cầu hủy/hoàn, lịch khởi hành | Hành động theo trạng thái; tránh ô chọn đổi trạng thái tự do. |
| Quản trị viên | Tour/nội dung/lịch khởi hành, người dùng, khuyến mãi, báo cáo | Kiểm tra dữ liệu liên quan, khóa quyền, thu/hoàn/ròng rõ ràng. |

## 9. Kịch bản nghiệm thu nghiệp vụ trọng yếu

1. Hai khách đồng thời đặt hai chỗ cuối: chỉ một booking giữ được, không âm số chỗ.
2. Gửi lại cùng yêu cầu đặt/thanh toán: không tạo thêm đơn, giao dịch hoặc cộng chỗ hai lần.
3. Đúng lúc hết giữ chỗ có callback: chỉ một kết quả sở hữu chỗ hợp lệ; tiền đến muộn có hồ sơ đối soát.
4. Đủ cọc thì xác nhận; trả nốt không tăng chỗ; không cho nhận tour chưa đáp ứng điều kiện thanh toán.
5. Khách không thể tự khai SUCCESS hoặc đọc giao dịch/booking của người khác.
6. Số khách âm, lẻ, không hữu hạn; sai ngày sinh; thiếu hành khách; sai nhóm tuổi đều bị từ chối.
7. Đổi giá tour hoặc chính sách sau đặt không làm thay đổi booking cũ; đổi giá trước đặt phải báo lại khách.
8. Hủy booking chưa trả tiền, đã cọc và đã trả đủ: trả đúng loại chỗ đúng một lần; yêu cầu chờ duyệt chưa trả chỗ.
9. Hai nhân viên đồng thời hoàn tiền hoặc thử lại cùng khoản: tổng hoàn không vượt mức được duyệt/thực thu.
10. Hai khách dùng lượt voucher cuối: không vượt quota; hết hạn giữ chỗ trả lại lượt đã giữ.
11. Một booking có nhiều payments: thống kê số khách/sức chứa không bị nhân lên, thu/hoàn đúng kỳ.
12. Khóa tài khoản/ngừng quyền nhân viên: JWT còn hạn cũng không tiếp tục truy cập quyền cũ.
13. Tour nháp/điểm đến ẩn không lộ qua API chi tiết; chỉ chủ booking hoàn thành mới được đánh giá một lần.
14. Doanh nghiệp hủy lịch: dừng nhận khách, thông báo người liên quan, xử lý các booking và hoàn tiền còn lại.
15. Đóng/mở lại app: phiên được xử lý đúng, booking tải lại từ server; hết giờ trên thiết bị không tự quyết định trạng thái đơn.

## 10. Trạng thái sau bước rà soát

Đã giữ lại nghiệp vụ gốc, sửa thiếu trường snapshot trong mô hình tài liệu và lập danh sách quy tắc/màn hình/kịch bản nghiệm thu để triển khai. Chưa thay backend, SQL, giao diện hoặc xóa mã nguồn cũ trong bước này. Các thay đổi backend có sẵn trong working tree được giữ nguyên.

Bước xây dựng đầu tiên: thống nhất nền tảng giao diện, bổ sung migration và các dịch vụ nghiệp vụ dùng chung cho booking/payment/cancellation, rồi triển khai màn hình khám phá → chi tiết → đặt tour theo các quy tắc trên. Không đánh dấu toàn bộ dự án là hoàn thành chỉ vì các màn hình đã hiển thị.
