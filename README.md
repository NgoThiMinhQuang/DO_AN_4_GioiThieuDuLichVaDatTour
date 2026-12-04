# HỆ THỐNG GIỚI THIỆU DU LỊCH VÀ ĐẶT TOUR

> Rà soát ngày 04/12/2026: nền tảng nghiệp vụ được giữ lại. Xem [kết quả rà soát và quy tắc đề xuất cho bản xây dựng lại](docs/RA_SOAT_NGHIEP_VU.md) trước khi triển khai. Các mức tuổi, đặt cọc và hoàn tiền minh họa bên dưới chưa phải chính sách doanh nghiệp đã được xác nhận; mã nguồn hiện tại cũng chưa đáp ứng toàn bộ tài liệu.

## 1. Tổng quan hệ thống

Hệ thống giới thiệu du lịch và đặt tour là một nền tảng hỗ trợ người dùng tìm hiểu thông tin về các điểm đến, địa danh, văn hóa, ẩm thực, kinh nghiệm du lịch; đồng thời cho phép người dùng tìm kiếm, lựa chọn và đặt các tour phù hợp.

Hệ thống phục vụ hai mục tiêu chính:

* Cung cấp thông tin giới thiệu du lịch.
* Hỗ trợ quy trình đặt tour và quản lý hoạt động kinh doanh tour.

Về mặt nghiệp vụ, hệ thống được chia thành các nhóm chính:

1. Quản lý người dùng.
2. Quản lý điểm đến du lịch.
3. Quản lý địa điểm tham quan.
4. Quản lý bài viết và cẩm nang du lịch.
5. Quản lý danh mục tour.
6. Quản lý tour.
7. Quản lý lịch trình tour.
8. Quản lý lịch khởi hành.
9. Tìm kiếm và lọc tour.
10. Đặt tour.
11. Quản lý hành khách.
12. Tính giá.
13. Khuyến mãi.
14. Thanh toán.
15. Quản lý booking.
16. Hủy tour và hoàn tiền.
17. Đánh giá tour.
18. Tour yêu thích.
19. Thông báo.
20. Báo cáo và thống kê.

---

# 2. Đối tượng sử dụng hệ thống

Hệ thống gồm bốn nhóm người dùng chính:

* Khách vãng lai.
* Khách hàng.
* Nhân viên.
* Quản trị viên.

---

## 2.1. Khách vãng lai

Khách vãng lai là người chưa đăng nhập vào hệ thống.

Khách vãng lai có thể:

* Xem trang chủ.
* Xem danh sách điểm đến.
* Xem chi tiết điểm đến.
* Xem các địa điểm tham quan.
* Xem bài viết du lịch.
* Xem cẩm nang du lịch.
* Xem danh sách tour.
* Tìm kiếm tour.
* Lọc tour.
* Xem chi tiết tour.
* Xem lịch trình tour.
* Xem lịch khởi hành.
* Xem giá tour.
* Xem số chỗ còn lại.
* Xem đánh giá.
* Đăng ký tài khoản.
* Đăng nhập.

---

## 2.2. Khách hàng

Khách hàng là người đã đăng nhập vào hệ thống.

Khách hàng có thể:

* Thực hiện toàn bộ chức năng của khách vãng lai.
* Cập nhật hồ sơ cá nhân.
* Đổi mật khẩu.
* Quản lý tour yêu thích.
* Đặt tour.
* Chọn lịch khởi hành.
* Chọn số lượng hành khách.
* Nhập thông tin người đặt.
* Nhập thông tin hành khách.
* Áp dụng mã giảm giá.
* Chọn phương thức thanh toán.
* Thanh toán.
* Xem lịch sử booking.
* Xem chi tiết booking.
* Theo dõi trạng thái booking.
* Theo dõi trạng thái thanh toán.
* Gửi yêu cầu hủy booking.
* Theo dõi hoàn tiền.
* Đánh giá tour sau khi hoàn thành.
* Nhận thông báo.

---

## 2.3. Nhân viên

Nhân viên thực hiện các nghiệp vụ vận hành.

Nhân viên có thể:

* Xem danh sách booking.
* Tìm kiếm booking.
* Xem chi tiết booking.
* Xác nhận booking.
* Kiểm tra thông tin khách hàng.
* Kiểm tra danh sách hành khách.
* Xác nhận thanh toán.
* Ghi nhận thanh toán.
* Theo dõi lịch khởi hành.
* Xử lý yêu cầu hủy tour.
* Xử lý hoàn tiền.
* Cập nhật trạng thái booking.
* Hỗ trợ khách hàng.
* Thêm ghi chú nghiệp vụ.

---

## 2.4. Quản trị viên

Quản trị viên có quyền quản lý toàn bộ hệ thống.

Quản trị viên có thể:

* Quản lý tài khoản.
* Quản lý vai trò.
* Quản lý khách hàng.
* Quản lý nhân viên.
* Quản lý điểm đến.
* Quản lý địa điểm tham quan.
* Quản lý bài viết du lịch.
* Quản lý danh mục bài viết.
* Quản lý danh mục tour.
* Quản lý tour.
* Quản lý ảnh tour.
* Quản lý lịch trình.
* Quản lý lịch khởi hành.
* Quản lý booking.
* Quản lý thanh toán.
* Quản lý hoàn tiền.
* Quản lý mã giảm giá.
* Quản lý đánh giá.
* Quản lý thông báo.
* Xem báo cáo.
* Xem thống kê.
* Xem doanh thu.

---

# PHẦN I. NGHIỆP VỤ GIỚI THIỆU DU LỊCH

# 3. Quản lý điểm đến du lịch

Điểm đến là một tỉnh, thành phố hoặc khu vực du lịch mà hệ thống muốn giới thiệu tới người dùng.

Ví dụ:

* Hà Nội.
* Đà Nẵng.
* Hội An.
* Nha Trang.
* Đà Lạt.
* Phú Quốc.
* Sa Pa.
* Hạ Long.

Thông tin của một điểm đến gồm:

* Mã điểm đến.
* Tên điểm đến.
* Tỉnh/thành phố.
* Khu vực.
* Mô tả tổng quan.
* Đặc điểm nổi bật.
* Khí hậu.
* Thời điểm thích hợp để du lịch.
* Hình ảnh đại diện.
* Album hình ảnh.
* Trạng thái hiển thị.
* Ngày tạo.
* Ngày cập nhật.

Quản trị viên có thể:

* Thêm điểm đến.
* Xem danh sách điểm đến.
* Xem chi tiết điểm đến.
* Cập nhật điểm đến.
* Ẩn điểm đến.
* Hiển thị lại điểm đến.

Điểm đến đã được liên kết với tour, bài viết hoặc địa điểm tham quan không nên bị xóa vật lý khỏi cơ sở dữ liệu.

---

# 4. Quản lý địa điểm tham quan

Một điểm đến có thể có nhiều địa điểm tham quan.

Ví dụ:

Điểm đến:

```text
Đà Nẵng
```

Các địa điểm tham quan:

```text
Bà Nà Hills
Ngũ Hành Sơn
Bán đảo Sơn Trà
Biển Mỹ Khê
Cầu Rồng
```

Thông tin địa điểm tham quan gồm:

* Mã địa điểm.
* Tên địa điểm.
* Điểm đến.
* Địa chỉ.
* Mô tả.
* Hình ảnh.
* Album ảnh.
* Giờ mở cửa.
* Giá vé tham khảo.
* Thời gian tham quan đề xuất.
* Tọa độ hoặc vị trí bản đồ.
* Trạng thái hiển thị.
* Ngày tạo.
* Ngày cập nhật.

Quản trị viên có thể:

* Thêm địa điểm.
* Cập nhật địa điểm.
* Xem chi tiết.
* Ẩn địa điểm.
* Hiển thị lại địa điểm.

---

# 5. Quản lý bài viết du lịch

Hệ thống cung cấp các bài viết nhằm giới thiệu kiến thức và kinh nghiệm du lịch cho người dùng.

Các loại bài viết có thể gồm:

* Kinh nghiệm du lịch.
* Cẩm nang du lịch.
* Ẩm thực.
* Văn hóa.
* Điểm đến nổi bật.
* Tin tức du lịch.
* Khuyến mãi.
* Hướng dẫn du lịch.

Thông tin bài viết gồm:

* Mã bài viết.
* Tiêu đề.
* Đường dẫn thân thiện.
* Ảnh đại diện.
* Nội dung.
* Danh mục bài viết.
* Điểm đến liên quan.
* Tác giả.
* Ngày tạo.
* Ngày xuất bản.
* Ngày cập nhật.
* Trạng thái.

Trạng thái bài viết có thể gồm:

* Nháp.
* Đã xuất bản.
* Đã ẩn.

Quản trị viên có thể:

* Tạo bài viết.
* Chỉnh sửa bài viết.
* Lưu nháp.
* Xuất bản.
* Ẩn bài viết.
* Xem danh sách bài viết.

---

# 6. Hiển thị thông tin du lịch cho người dùng

Khi người dùng truy cập chi tiết một điểm đến, hệ thống có thể hiển thị:

* Tên điểm đến.
* Mô tả tổng quan.
* Hình ảnh.
* Album ảnh.
* Đặc điểm nổi bật.
* Khí hậu.
* Thời điểm nên đi.
* Địa điểm tham quan nổi bật.
* Văn hóa địa phương.
* Ẩm thực đặc trưng.
* Kinh nghiệm du lịch.
* Bài viết liên quan.
* Tour liên quan.

Ví dụ:

Người dùng truy cập:

```text
Du lịch Đà Nẵng
```

Hệ thống có thể hiển thị:

* Giới thiệu Đà Nẵng.
* Bà Nà Hills.
* Biển Mỹ Khê.
* Ngũ Hành Sơn.
* Bán đảo Sơn Trà.
* Mì Quảng.
* Các bài viết kinh nghiệm du lịch Đà Nẵng.
* Các tour Đà Nẵng đang mở bán.

---

# 7. Liên kết điểm đến với tour

Một tour có thể đi qua một hoặc nhiều điểm đến.

Một điểm đến có thể được sử dụng trong nhiều tour.

Ví dụ:

```text
Tour: Hà Nội - Đà Nẵng - Hội An
```

Tour liên quan tới:

```text
Đà Nẵng
Hội An
```

Quan hệ giữa tour và điểm đến là quan hệ nhiều-nhiều.

```text
Tour N --- N Destination
```

Khi người dùng xem một điểm đến, hệ thống có thể gợi ý các tour liên quan.

Khi người dùng xem một tour, hệ thống cũng có thể hiển thị thông tin về các điểm đến mà tour sẽ đi qua.

---

# PHẦN II. NGHIỆP VỤ QUẢN LÝ TOUR

# 8. Quản lý danh mục tour

Tour có thể được phân loại theo các danh mục.

Ví dụ:

* Tour trong nước.
* Tour nước ngoài.
* Tour biển.
* Tour nghỉ dưỡng.
* Tour khám phá.
* Tour sinh thái.
* Tour văn hóa.
* Tour gia đình.
* Tour cao cấp.
* Tour cuối tuần.

Thông tin danh mục gồm:

* Mã danh mục.
* Tên danh mục.
* Mô tả.
* Trạng thái.
* Ngày tạo.
* Ngày cập nhật.

---

# 9. Quản lý tour

Tour là sản phẩm du lịch mà doanh nghiệp cung cấp cho khách hàng.

Thông tin tour gồm:

* Mã tour.
* Tên tour.
* Danh mục tour.
* Điểm khởi hành.
* Các điểm đến.
* Thời lượng.
* Số ngày.
* Số đêm.
* Phương tiện di chuyển.
* Hình ảnh đại diện.
* Album ảnh.
* Mô tả.
* Giá tham khảo.
* Giá người lớn.
* Giá trẻ em.
* Giá em bé.
* Dịch vụ bao gồm.
* Dịch vụ không bao gồm.
* Chính sách tour.
* Chính sách hủy.
* Điều kiện đặt tour.
* Số khách tối thiểu.
* Trạng thái.
* Ngày tạo.
* Ngày cập nhật.

Trạng thái tour có thể gồm:

* Nháp.
* Đang mở bán.
* Tạm ngừng.
* Ngừng kinh doanh.

Quản trị viên có thể:

* Thêm tour.
* Cập nhật tour.
* Xem chi tiết tour.
* Quản lý ảnh tour.
* Quản lý lịch trình.
* Quản lý lịch khởi hành.
* Mở bán tour.
* Tạm ngừng tour.
* Ngừng kinh doanh tour.

Tour đã có booking không nên bị xóa vật lý.

---

# 10. Quản lý lịch trình tour

Một tour có thể kéo dài nhiều ngày.

Ví dụ:

```text
Tour Đà Nẵng - Hội An 3 ngày 2 đêm
```

Lịch trình:

```text
Ngày 1: Đà Nẵng - Sơn Trà
Ngày 2: Bà Nà Hills - Hội An
Ngày 3: Đà Nẵng - trở về
```

Thông tin mỗi ngày trong lịch trình gồm:

* Ngày thứ mấy.
* Tiêu đề.
* Mô tả.
* Thời gian.
* Địa điểm tham quan.
* Hoạt động.
* Ăn uống.
* Khách sạn.
* Phương tiện.
* Ghi chú.

Một tour có thể có nhiều nội dung lịch trình.

```text
Tour 1 --- N TourItinerary
```

---

# 11. Quản lý lịch khởi hành

Tour và lịch khởi hành là hai khái niệm khác nhau.

```text
Tour = sản phẩm du lịch
```

```text
Departure = một lần tổ chức cụ thể của tour
```

Ví dụ:

Tour:

```text
Đà Nẵng - Hội An 3 ngày 2 đêm
```

Các lịch khởi hành:

```text
01/10/2026
08/10/2026
15/10/2026
22/10/2026
```

Thông tin lịch khởi hành gồm:

* Mã lịch khởi hành.
* Tour.
* Ngày khởi hành.
* Ngày kết thúc.
* Sức chứa tối đa.
* Số chỗ đang giữ.
* Số chỗ đã xác nhận.
* Giá người lớn áp dụng.
* Giá trẻ em áp dụng.
* Giá em bé áp dụng.
* Số khách tối thiểu.
* Trạng thái.

Trạng thái lịch khởi hành:

* Chưa mở bán.
* Đang nhận khách.
* Sắp đầy.
* Đã đủ khách.
* Đã đóng đăng ký.
* Đang diễn ra.
* Đã hoàn thành.
* Đã hủy.

Quan hệ:

```text
Tour 1 --- N Departure
```

---

# 12. Tính số chỗ còn lại

Công thức:

```text
Số chỗ còn lại
=
Sức chứa tối đa
- Số chỗ đã xác nhận
- Số chỗ đang giữ hợp lệ
```

Ví dụ:

```text
Sức chứa tối đa: 30
Đã xác nhận: 24
Đang giữ: 2
```

Số chỗ còn lại:

```text
30 - 24 - 2 = 4
```

Khách hàng chỉ được phép đặt số lượng nhỏ hơn hoặc bằng số chỗ còn lại.

---

# PHẦN III. NGHIỆP VỤ TÌM KIẾM VÀ XEM TOUR

# 13. Tìm kiếm tour

Người dùng có thể tìm kiếm tour theo:

* Tên tour.
* Điểm đến.
* Địa điểm tham quan.
* Từ khóa.
* Điểm khởi hành.

Ví dụ:

```text
Đà Nẵng
```

Hệ thống trả về các tour liên quan đến Đà Nẵng.

---

# 14. Lọc tour

Người dùng có thể lọc theo:

* Điểm khởi hành.
* Điểm đến.
* Ngày khởi hành.
* Khoảng giá.
* Danh mục.
* Số ngày.
* Phương tiện.
* Trạng thái khuyến mãi.

Người dùng có thể sắp xếp theo:

* Giá tăng dần.
* Giá giảm dần.
* Tour mới nhất.
* Tour được đặt nhiều.
* Tour được đánh giá cao.

---

# 15. Xem chi tiết tour

Trang chi tiết tour hiển thị:

* Tên tour.
* Mã tour.
* Hình ảnh.
* Album ảnh.
* Điểm khởi hành.
* Điểm đến.
* Thời lượng.
* Phương tiện.
* Lịch trình.
* Giá.
* Lịch khởi hành.
* Số chỗ còn lại.
* Dịch vụ bao gồm.
* Dịch vụ không bao gồm.
* Chính sách tour.
* Chính sách hủy.
* Điều kiện đặt tour.
* Đánh giá khách hàng.
* Các tour liên quan.

---

# PHẦN IV. NGHIỆP VỤ ĐẶT TOUR

# 16. Quy trình đặt tour tổng quát

Quy trình:

```text
Tìm tour
→ Xem tour
→ Chọn lịch khởi hành
→ Chọn số lượng khách
→ Nhập thông tin người đặt
→ Nhập thông tin hành khách
→ Kiểm tra số chỗ
→ Tính giá
→ Áp dụng mã giảm giá
→ Xác nhận thông tin
→ Tạo booking
→ Thanh toán
→ Xác nhận booking
→ Gửi thông báo
```

---

# 17. Chọn lịch khởi hành

Khách hàng chọn lịch khởi hành mong muốn.

Hệ thống phải kiểm tra:

* Lịch có tồn tại hay không.
* Tour có đang mở bán không.
* Lịch có đang nhận khách không.
* Ngày khởi hành có còn trong tương lai không.
* Số chỗ còn lại có đủ không.

Nếu không thỏa mãn thì hệ thống không cho phép tiếp tục đặt tour.

---

# 18. Chọn số lượng khách

Khách hàng nhập:

* Số người lớn.
* Số trẻ em.
* Số em bé.

Công thức:

```text
Tổng số khách
=
Số người lớn
+ Số trẻ em
+ Số em bé
```

Tổng số khách không được vượt số chỗ còn lại.

---

# 19. Thông tin người đặt tour

Người đặt cung cấp:

* Họ tên.
* Email.
* Số điện thoại.
* Địa chỉ.
* Ghi chú.

Người đặt tour là người đại diện để doanh nghiệp liên hệ.

Người đặt không bắt buộc phải trực tiếp tham gia tour.

---

# 20. Quản lý thông tin hành khách

Mỗi hành khách có thể gồm:

* Họ tên.
* Ngày sinh.
* Giới tính.
* Loại hành khách.
* CCCD.
* Hộ chiếu.
* Quốc tịch.
* Ghi chú.

Loại hành khách:

* Người lớn.
* Trẻ em.
* Em bé.

Việc xác định loại hành khách nên dựa trên tuổi của hành khách tại ngày khởi hành.

Ví dụ doanh nghiệp có thể cấu hình:

```text
Người lớn: từ 12 tuổi
Trẻ em: từ 5 đến dưới 12 tuổi
Em bé: dưới 5 tuổi
```

Quy định cụ thể phụ thuộc chính sách doanh nghiệp.

---

# 21. Nghiệp vụ tính giá booking

Ví dụ giá:

```text
Người lớn: 5.000.000 VNĐ
Trẻ em: 3.500.000 VNĐ
Em bé: 1.000.000 VNĐ
```

Khách đặt:

```text
2 người lớn
1 trẻ em
```

Tổng:

```text
2 × 5.000.000
+ 1 × 3.500.000
= 13.500.000 VNĐ
```

Công thức:

```text
Tạm tính
=
Tiền người lớn
+ Tiền trẻ em
+ Tiền em bé
+ Phụ phí
```

Sau đó:

```text
Tổng thanh toán
=
Tạm tính
- Tiền giảm giá
```

Các khoản phụ phí có thể gồm:

* Phụ phí phòng đơn.
* Phụ phí ngày lễ.
* Phụ phí dịch vụ.
* Phụ phí phát sinh khác.

---

# 22. Lưu giá tại thời điểm đặt

Đây là một nghiệp vụ rất quan trọng.

Ví dụ:

Khách đặt tour với giá:

```text
5.000.000 VNĐ
```

Sau đó quản trị viên thay đổi giá tour thành:

```text
5.500.000 VNĐ
```

Booking đã tạo trước đó vẫn phải giữ mức giá:

```text
5.000.000 VNĐ
```

Do đó hệ thống phải lưu snapshot giá tại thời điểm booking.

Không được sử dụng giá hiện tại của tour để tính lại các booking trong quá khứ.

---

# 23. Tạo booking

Khi khách hàng xác nhận đặt tour, hệ thống tạo một booking.

Thông tin booking gồm:

* Mã booking.
* Khách hàng.
* Tour.
* Lịch khởi hành.
* Ngày đặt.
* Người liên hệ.
* Số người lớn.
* Số trẻ em.
* Số em bé.
* Danh sách hành khách.
* Giá người lớn tại thời điểm đặt.
* Giá trẻ em tại thời điểm đặt.
* Giá em bé tại thời điểm đặt.
* Tạm tính.
* Phụ phí.
* Tiền giảm.
* Tổng tiền.
* Số tiền đã thanh toán.
* Số tiền còn lại.
* Trạng thái booking.
* Trạng thái thanh toán.
* Ghi chú.

Ví dụ mã booking:

```text
BK202610150001
```

Mã booking phải duy nhất.

---

# 24. Trạng thái booking

Trạng thái booking có thể gồm:

* Chờ xác nhận.
* Chờ đặt cọc.
* Đã xác nhận.
* Đang thực hiện.
* Hoàn thành.
* Đã hủy.
* Hết hạn.

Không nên dùng chung trạng thái booking với trạng thái thanh toán.

Ví dụ:

```text
Booking status: Đã xác nhận
Payment status: Đã đặt cọc
```

Hai trạng thái này hoàn toàn có thể tồn tại đồng thời.

---

# 25. Trạng thái thanh toán

Trạng thái thanh toán có thể gồm:

* Chưa thanh toán.
* Chờ thanh toán.
* Đã đặt cọc.
* Thanh toán một phần.
* Đã thanh toán đầy đủ.
* Thanh toán thất bại.
* Đã hoàn tiền một phần.
* Đã hoàn tiền toàn bộ.

---

# PHẦN V. NGHIỆP VỤ GIỮ CHỖ

# 26. Giữ chỗ tạm thời

Khi khách đang thực hiện thanh toán online, hệ thống nên giữ chỗ tạm thời.

Ví dụ:

```text
Khách đặt: 3 chỗ
Thời gian giữ: 15 phút
```

Trong khoảng thời gian giữ:

* 3 chỗ được tính là đang giữ.
* Người khác không thể đặt những chỗ đó.

Nếu khách thanh toán thành công:

```text
Chỗ đang giữ → Chỗ đã xác nhận
```

Nếu hết thời gian mà chưa thanh toán:

```text
Booking → Hết hạn
```

```text
Chỗ đang giữ → Được trả lại
```

Cơ chế này giúp tránh bán vượt số lượng.

---

# PHẦN VI. NGHIỆP VỤ KHUYẾN MÃI

# 27. Quản lý mã giảm giá

Thông tin mã giảm giá gồm:

* Mã khuyến mãi.
* Tên chương trình.
* Mô tả.
* Loại giảm giá.
* Giá trị giảm.
* Giá trị đơn tối thiểu.
* Mức giảm tối đa.
* Ngày bắt đầu.
* Ngày kết thúc.
* Tổng số lượt sử dụng.
* Số lượt đã sử dụng.
* Số lượt tối đa trên mỗi khách.
* Tour áp dụng.
* Trạng thái.

---

# 28. Loại giảm giá

Có thể có hai loại chính.

### Giảm theo phần trăm

Ví dụ:

```text
10%
```

Đơn hàng:

```text
5.000.000 VNĐ
```

Tiền giảm:

```text
500.000 VNĐ
```

### Giảm tiền cố định

Ví dụ:

```text
Giảm 500.000 VNĐ
```

---

# 29. Kiểm tra mã giảm giá

Khi khách nhập mã giảm giá, hệ thống phải kiểm tra:

* Mã có tồn tại không.
* Mã có đang hoạt động không.
* Đã đến ngày bắt đầu chưa.
* Đã hết hạn chưa.
* Còn lượt sử dụng không.
* Khách đã vượt số lần sử dụng chưa.
* Tour có được áp dụng mã này không.
* Giá trị booking có đạt mức tối thiểu không.

Nếu không hợp lệ, hệ thống phải trả về lý do cụ thể.

---

# PHẦN VII. NGHIỆP VỤ THANH TOÁN

# 30. Phương thức thanh toán

Hệ thống có thể hỗ trợ:

* Tiền mặt.
* Chuyển khoản ngân hàng.
* Thanh toán online.
* Ví điện tử.

Nếu triển khai đồ án có thể tích hợp:

* VNPay.
* MoMo.

---

# 31. Quản lý giao dịch thanh toán

Mỗi giao dịch thanh toán cần lưu:

* Mã giao dịch.
* Booking.
* Số tiền.
* Phương thức thanh toán.
* Thời gian thanh toán.
* Mã giao dịch từ cổng thanh toán.
* Nội dung.
* Trạng thái giao dịch.

Một booking có thể có nhiều giao dịch.

Ví dụ booking có tổng tiền:

```text
10.000.000 VNĐ
```

Lần 1:

```text
Đặt cọc: 3.000.000 VNĐ
```

Lần 2:

```text
Thanh toán còn lại: 7.000.000 VNĐ
```

Quan hệ:

```text
Booking 1 --- N Payment
```

---

# 32. Nghiệp vụ đặt cọc

Doanh nghiệp có thể yêu cầu khách đặt cọc.

Ví dụ:

```text
Tổng booking: 10.000.000 VNĐ
Tỷ lệ đặt cọc: 30%
```

Tiền cọc:

```text
10.000.000 × 30%
= 3.000.000 VNĐ
```

Sau khi cọc:

```text
Đã thanh toán: 3.000.000 VNĐ
Còn lại: 7.000.000 VNĐ
```

Booking chỉ được xác nhận khi khách đạt mức thanh toán tối thiểu theo chính sách.

---

# 33. Quy trình thanh toán online

Quy trình:

```text
1. Khách chọn thanh toán online
2. Backend tạo giao dịch
3. Backend tạo yêu cầu thanh toán
4. Khách được chuyển tới cổng thanh toán
5. Khách thực hiện thanh toán
6. Cổng thanh toán trả kết quả
7. Backend xác minh chữ ký
8. Backend kiểm tra mã giao dịch
9. Backend kiểm tra số tiền
10. Backend cập nhật Payment
11. Backend cập nhật Booking
12. Backend cập nhật số chỗ nếu cần
13. Hệ thống gửi thông báo
```

Không được dựa hoàn toàn vào dữ liệu trả về từ frontend để xác nhận thanh toán.

Backend phải xác minh kết quả với cổng thanh toán.

---

# PHẦN VIII. NGHIỆP VỤ HỦY TOUR VÀ HOÀN TIỀN

# 34. Khách yêu cầu hủy booking

Khách hàng có thể yêu cầu hủy booking khi thỏa mãn điều kiện.

Hệ thống kiểm tra:

* Booking có tồn tại không.
* Booking có thuộc khách hàng không.
* Booking có đang ở trạng thái cho phép hủy không.
* Tour đã khởi hành chưa.
* Booking đã hoàn thành chưa.
* Chính sách hủy còn cho phép không.

---

# 35. Chính sách hủy

Ví dụ:

```text
Hủy trước 15 ngày: hoàn 90%
Hủy trước 7-14 ngày: hoàn 70%
Hủy trước 3-6 ngày: hoàn 50%
Hủy dưới 3 ngày: không hoàn
```

Các tỷ lệ trên chỉ là ví dụ.

Trong hệ thống thực tế nên cho phép cấu hình chính sách.

Không nên hard-code nếu muốn hệ thống có khả năng mở rộng.

---

# 36. Tính tiền hoàn

Công thức:

```text
Số tiền hoàn
=
Số tiền khách đã thanh toán
- Phí hủy
```

Ví dụ:

```text
Đã thanh toán: 10.000.000 VNĐ
Phí hủy: 30%
```

Phí hủy:

```text
3.000.000 VNĐ
```

Tiền hoàn:

```text
7.000.000 VNĐ
```

Số tiền hoàn không được lớn hơn số tiền khách thực tế đã thanh toán.

---

# 37. Xử lý yêu cầu hủy

Quy trình:

```text
Khách gửi yêu cầu hủy
→ Hệ thống kiểm tra điều kiện
→ Hệ thống tính phí hủy
→ Hệ thống tính tiền hoàn
→ Khách xác nhận
→ Nhân viên tiếp nhận
→ Nhân viên duyệt
→ Booking chuyển trạng thái đã hủy
→ Số chỗ được trả lại
→ Tạo yêu cầu hoàn tiền
→ Hoàn tiền
→ Gửi thông báo
```

---

# 38. Quản lý hoàn tiền

Thông tin hoàn tiền gồm:

* Mã hoàn tiền.
* Booking.
* Payment liên quan.
* Số tiền hoàn.
* Lý do.
* Người xử lý.
* Thời gian.
* Phương thức hoàn tiền.
* Trạng thái.

Trạng thái có thể gồm:

* Chờ xử lý.
* Đang xử lý.
* Hoàn tiền thành công.
* Hoàn tiền thất bại.

Quan hệ:

```text
Booking 1 --- N Refund
```

---

# 39. Doanh nghiệp hủy lịch khởi hành

Doanh nghiệp có thể hủy lịch khởi hành vì:

* Không đủ khách tối thiểu.
* Thiên tai.
* Thời tiết.
* Sự cố phương tiện.
* Sự cố dịch vụ.
* Lý do bất khả kháng.

Khi hủy lịch:

* Không được xóa lịch khởi hành.
* Cập nhật trạng thái lịch thành đã hủy.
* Xác định toàn bộ booking liên quan.
* Thông báo khách.
* Cập nhật booking.
* Xử lý hoàn tiền nếu khách đã thanh toán.

---

# PHẦN IX. NGHIỆP VỤ ĐÁNH GIÁ

# 40. Đánh giá tour

Khách hàng có thể đánh giá tour sau khi hoàn thành.

Thông tin đánh giá gồm:

* Khách hàng.
* Tour.
* Booking.
* Số sao.
* Nội dung.
* Ngày đánh giá.
* Trạng thái.

Điều kiện:

* Khách đã đặt tour.
* Booking phải thuộc khách.
* Booking đã hoàn thành.
* Booking chưa đánh giá trước đó.

Số sao:

```text
1 đến 5
```

Quản trị viên có thể:

* Xem đánh giá.
* Ẩn đánh giá vi phạm.

Quản trị viên không nên được phép sửa nội dung đánh giá của khách.

---

# PHẦN X. TOUR YÊU THÍCH

# 41. Quản lý tour yêu thích

Khách hàng có thể:

* Thêm tour vào yêu thích.
* Xóa tour khỏi yêu thích.
* Xem danh sách yêu thích.

Quy tắc:

Một khách hàng không được lưu cùng một tour nhiều lần.

Có thể đặt unique constraint:

```text
user_id + tour_id
```

---

# PHẦN XI. QUẢN LÝ TÀI KHOẢN

# 42. Đăng ký

Thông tin đăng ký gồm:

* Họ tên.
* Email.
* Số điện thoại.
* Mật khẩu.
* Xác nhận mật khẩu.

Email hoặc số điện thoại dùng để đăng nhập phải duy nhất.

---

# 43. Đăng nhập

Người dùng nhập:

* Email hoặc số điện thoại.
* Mật khẩu.

Nếu hợp lệ:

* Hệ thống xác thực.
* Tạo session hoặc token.
* Xác định quyền người dùng.

---

# 44. Đăng xuất

Người dùng có thể đăng xuất.

Hệ thống phải:

* Xóa session hoặc refresh token phù hợp.
* Không cho token hết hiệu lực tiếp tục truy cập nếu hệ thống áp dụng cơ chế thu hồi.

---

# 45. Quên mật khẩu

Quy trình:

```text
Nhập email
→ Hệ thống tạo OTP/token
→ Gửi email
→ Người dùng xác minh
→ Nhập mật khẩu mới
→ Cập nhật mật khẩu
```

OTP hoặc token cần có thời hạn.

---

# 46. Quản lý hồ sơ cá nhân

Khách hàng có thể cập nhật:

* Họ tên.
* Ngày sinh.
* Giới tính.
* Số điện thoại.
* Địa chỉ.
* Ảnh đại diện.

Không được tùy ý thay đổi các thông tin hệ thống như:

* Vai trò.
* Trạng thái tài khoản.
* Quyền.

---

# 47. Đổi mật khẩu

Quy trình:

```text
Nhập mật khẩu hiện tại
→ Nhập mật khẩu mới
→ Xác nhận mật khẩu mới
→ Hệ thống kiểm tra
→ Hash mật khẩu
→ Cập nhật
```

---

# PHẦN XII. PHÂN QUYỀN

# 48. Vai trò hệ thống

Có thể sử dụng mô hình RBAC.

Các role:

```text
CUSTOMER
STAFF
ADMIN
```

## CUSTOMER

Được phép:

* Quản lý hồ sơ.
* Đặt tour.
* Thanh toán.
* Xem booking.
* Hủy booking.
* Đánh giá.
* Quản lý yêu thích.

## STAFF

Được phép:

* Xem booking.
* Xác nhận booking.
* Xử lý thanh toán.
* Xử lý hủy.
* Xử lý hoàn tiền.
* Theo dõi lịch khởi hành.

## ADMIN

Có quyền:

* Quản lý toàn bộ dữ liệu.
* Quản lý tài khoản.
* Quản lý tour.
* Quản lý nội dung.
* Quản lý khuyến mãi.
* Xem thống kê.

Việc phân quyền phải được kiểm tra tại backend.

Không được chỉ ẩn nút ở frontend.

---

# PHẦN XIII. QUẢN LÝ BOOKING DÀNH CHO NHÂN VIÊN

# 49. Tìm kiếm booking

Nhân viên có thể tìm kiếm theo:

* Mã booking.
* Tên khách.
* Email.
* Số điện thoại.
* Tour.
* Lịch khởi hành.
* Ngày đặt.
* Trạng thái booking.
* Trạng thái thanh toán.

---

# 50. Xem chi tiết booking

Nhân viên có thể xem:

* Thông tin khách.
* Thông tin tour.
* Lịch khởi hành.
* Danh sách hành khách.
* Chi tiết giá.
* Khuyến mãi.
* Lịch sử thanh toán.
* Lịch sử hoàn tiền.
* Trạng thái booking.
* Ghi chú.

---

# 51. Xử lý booking

Nhân viên có thể:

* Xác nhận booking.
* Ghi nhận thanh toán.
* Kiểm tra danh sách hành khách.
* Thêm ghi chú.
* Xử lý hủy.
* Xử lý hoàn tiền.
* Cập nhật trạng thái.

Các thay đổi quan trọng nên lưu lịch sử.

---

# PHẦN XIV. THÔNG BÁO

# 52. Nghiệp vụ thông báo

Hệ thống có thể gửi thông báo khi:

* Đặt tour thành công.
* Booking được xác nhận.
* Thanh toán thành công.
* Thanh toán thất bại.
* Booking sắp hết thời gian giữ chỗ.
* Sắp đến ngày khởi hành.
* Lịch khởi hành thay đổi.
* Booking bị hủy.
* Lịch khởi hành bị hủy.
* Hoàn tiền thành công.

Kênh thông báo:

* Thông báo trong website.
* Email.
* SMS nếu có.
* Push notification nếu triển khai mobile.

---

# PHẦN XV. BÁO CÁO VÀ THỐNG KÊ

# 53. Dashboard tổng quan

Quản trị viên có thể xem:

* Tổng số tour.
* Tổng số lịch khởi hành.
* Tổng số khách hàng.
* Tổng số booking.
* Booking mới.
* Booking đã xác nhận.
* Booking đã hủy.
* Tổng doanh thu.
* Tổng tiền hoàn.
* Tour sắp khởi hành.

---

# 54. Thống kê doanh thu

Có thể thống kê theo:

* Ngày.
* Tuần.
* Tháng.
* Quý.
* Năm.
* Khoảng thời gian.

Có thể thống kê:

* Tổng tiền thu.
* Tổng tiền hoàn.
* Doanh thu ròng.
* Doanh thu theo tour.
* Doanh thu theo lịch khởi hành.

Cần quy định rõ trong đồ án:

```text
Doanh thu được ghi nhận tại thời điểm thanh toán
```

hoặc:

```text
Doanh thu được ghi nhận khi tour hoàn thành
```

Không nên để định nghĩa doanh thu mơ hồ.

---

# 55. Thống kê tour

Có thể thống kê:

* Tour được đặt nhiều.
* Tour ít được đặt.
* Tổng số khách mỗi tour.
* Doanh thu theo tour.
* Số booking theo tour.
* Tỷ lệ lấp đầy.

Công thức:

```text
Tỷ lệ lấp đầy
=
Số khách đã xác nhận
/
Sức chứa tối đa
× 100%
```

---

# 56. Thống kê khách hàng

Có thể thống kê:

* Tổng khách hàng.
* Khách hàng mới.
* Khách hàng quay lại.
* Tổng số booking theo khách.
* Tổng chi tiêu theo khách.

---

# PHẦN XVI. QUY TẮC NGHIỆP VỤ

# 57. Business Rules

* **BR01:** Một điểm đến có thể có nhiều địa điểm tham quan.
* **BR02:** Một địa điểm tham quan thuộc một điểm đến chính.
* **BR03:** Một điểm đến có thể liên kết với nhiều tour.
* **BR04:** Một tour có thể liên kết với nhiều điểm đến.
* **BR05:** Một tour có nhiều lịch trình.
* **BR06:** Một tour có nhiều lịch khởi hành.
* **BR07:** Một lịch khởi hành chỉ thuộc một tour.
* **BR08:** Một khách hàng có thể có nhiều booking.
* **BR09:** Một booking chỉ thuộc một lịch khởi hành.
* **BR10:** Một booking có thể có nhiều hành khách.
* **BR11:** Một booking có thể có nhiều giao dịch thanh toán.
* **BR12:** Một booking có thể phát sinh nhiều giao dịch hoàn tiền.
* **BR13:** Không được đặt lịch đã đóng.
* **BR14:** Không được đặt lịch đã hủy.
* **BR15:** Không được đặt lịch đã qua ngày khởi hành.
* **BR16:** Tổng số khách không được vượt số chỗ còn lại.
* **BR17:** Mã booking phải duy nhất.
* **BR18:** Mã giao dịch thanh toán phải duy nhất.
* **BR19:** Giá booking phải được lưu tại thời điểm đặt.
* **BR20:** Việc thay đổi giá tour không được ảnh hưởng booking cũ.
* **BR21:** Booking đã hủy không được tiếp tục thanh toán.
* **BR22:** Booking hoàn thành không được khách tự hủy.
* **BR23:** Số tiền hoàn không được lớn hơn số tiền đã thanh toán.
* **BR24:** Khách chỉ được đánh giá booking đã hoàn thành.
* **BR25:** Điểm đánh giá phải từ 1 đến 5.
* **BR26:** Mỗi booking chỉ được đánh giá một lần.
* **BR27:** Khuyến mãi hết hạn không được sử dụng.
* **BR28:** Khuyến mãi chưa đến ngày bắt đầu không được sử dụng.
* **BR29:** Khuyến mãi không được sử dụng vượt giới hạn.
* **BR30:** Khách không được sử dụng voucher vượt số lần cho phép.
* **BR31:** Tour đã có booking không nên xóa vật lý.
* **BR32:** Departure đã có booking không nên xóa vật lý.
* **BR33:** Destination đã được sử dụng không nên xóa vật lý.
* **BR34:** Mật khẩu phải được hash.
* **BR35:** Backend không được tin giá gửi từ frontend.
* **BR36:** Backend phải tự tính lại giá trước khi tạo booking.
* **BR37:** Backend phải kiểm tra số chỗ trước khi xác nhận booking.
* **BR38:** Backend phải kiểm tra lại số chỗ khi xử lý thanh toán nếu cần.
* **BR39:** Giao dịch thanh toán thành công không được xử lý hai lần.
* **BR40:** Hoàn tiền không được xử lý trùng.
* **BR41:** Việc đặt chỗ phải sử dụng transaction hoặc cơ chế khóa phù hợp.
* **BR42:** Việc cập nhật số chỗ phải đảm bảo tính đồng thời.
* **BR43:** Quyền truy cập phải được kiểm tra tại backend.
* **BR44:** CUSTOMER không được truy cập chức năng STAFF hoặc ADMIN.
* **BR45:** STAFF không được thực hiện các quyền chỉ dành cho ADMIN nếu chưa được cấp.
* **BR46:** Một tour không được xuất hiện trùng trong danh sách yêu thích của cùng một khách.
* **BR47:** Booking hết thời gian giữ chỗ mà chưa thanh toán phải được giải phóng chỗ.
* **BR48:** Thanh toán thất bại không được làm tăng số tiền đã thanh toán.
* **BR49:** Chỉ giao dịch thanh toán hợp lệ mới được tính vào tổng tiền đã thanh toán.
* **BR50:** Chỉ các booking hợp lệ mới được tính vào số chỗ đã xác nhận.
* **BR51:** Số lượng hành khách phải là số nguyên hữu hạn, không âm; danh sách hành khách phải khớp tổng số lượng và từng nhóm tuổi theo ngày khởi hành.
* **BR52:** Mỗi booking phải lưu giá từng loại hành khách, chi tiết phụ phí, mức giảm và phiên bản chính sách áp dụng tại thời điểm đặt.
* **BR53:** Backend phải tự xác định phụ phí từ lựa chọn dịch vụ và cấu hình hợp lệ; không nhận số tiền phụ phí do khách tự quyết định.
* **BR54:** Tạo yêu cầu thanh toán không đồng nghĩa đã thu tiền; chỉ đối soát được phân quyền hoặc kết quả nhà cung cấp được backend xác minh mới ghi nhận thành công.
* **BR55:** Khách hàng chỉ được đọc giao dịch thanh toán, hoàn tiền và dữ liệu cá nhân thuộc booking của mình.
* **BR56:** Yêu cầu gửi lại phải có cơ chế chống xử lý lặp; mã giao dịch ngẫu nhiên mới không thay thế khóa chống lặp của một yêu cầu.
* **BR57:** Tiền thực nhận sau khi booking hết hạn hoặc bị hủy phải được ghi nhận để đối soát; không tự xác nhận lại booking hoặc chiếm chỗ đã cấp cho khách khác.
* **BR58:** Gửi yêu cầu hủy chưa làm booking đã thanh toán chuyển thành đã hủy; phải có hồ sơ yêu cầu, báo giá phí hủy, xác nhận và kết quả duyệt.
* **BR59:** Tổng tiền hoàn thành công và tiền đã giữ cho các khoản hoàn đang xử lý không được vượt số tiền được duyệt hoàn hoặc số thực thu chưa hoàn.
* **BR60:** Khi xác nhận, hết hạn hoặc hủy booking, chỉ chuyển/trả đúng số chỗ thuộc booking đó và thực hiện đúng một lần trong transaction.
* **BR61:** Không giảm sức chứa lịch khởi hành xuống dưới tổng số chỗ đã xác nhận và số chỗ đang giữ hợp lệ.
* **BR62:** Hạn mức voucher phải được kiểm tra đồng thời theo tổng lượt và từng khách hàng; xem trước mã giảm giá không tiêu thụ lượt.
* **BR63:** API chi tiết công khai phải kiểm tra trạng thái xuất bản/hiển thị, tương tự API danh sách; không làm lộ nội dung nháp hoặc ẩn qua ID.
* **BR64:** Khóa tài khoản hoặc thay đổi quyền phải có hiệu lực với các yêu cầu tiếp theo, kể cả khi token đã cấp chưa hết hạn.
* **BR65:** Báo cáo phải nêu rõ kỳ và cách ghi nhận tiền thu/hoàn; tổng hợp dữ liệu tránh nhân bản hành khách hoặc sức chứa khi booking có nhiều giao dịch.

---

# PHẦN XVII. MÔ HÌNH DỮ LIỆU ĐỀ XUẤT

# 58. Các thực thể chính

## `User`

Quản lý tài khoản người dùng.

Thông tin gợi ý:

```text
id
full_name
email
phone
password_hash
date_of_birth
gender
address
avatar
role_id
status
created_at
updated_at
```

---

## `Role`

Quản lý vai trò.

```text
id
name
description
```

Ví dụ:

```text
CUSTOMER
STAFF
ADMIN
```

---

## `Destination`

Quản lý điểm đến.

```text
id
name
province
region
description
climate
best_time_to_visit
thumbnail
status
created_at
updated_at
```

---

## `Attraction`

Quản lý địa điểm tham quan.

```text
id
destination_id
name
address
description
opening_hours
ticket_price
recommended_duration
latitude
longitude
thumbnail
status
created_at
updated_at
```

---

## `ArticleCategory`

Danh mục bài viết.

```text
id
name
description
status
```

---

## `Article`

Bài viết du lịch.

```text
id
category_id
destination_id
author_id
title
slug
thumbnail
content
status
published_at
created_at
updated_at
```

---

## `TourCategory`

Danh mục tour.

```text
id
name
description
status
created_at
updated_at
```

---

## `Tour`

Thông tin tour.

```text
id
category_id
code
name
departure_location
duration_days
duration_nights
transport
description
adult_price
child_price
infant_price
included_services
excluded_services
policy
cancellation_policy
minimum_guests
thumbnail
status
created_at
updated_at
```

---

## `TourDestination`

Bảng trung gian giữa Tour và Destination.

```text
id
tour_id
destination_id
sort_order
```

---

## `TourImage`

Quản lý ảnh tour.

```text
id
tour_id
image_url
sort_order
is_thumbnail
```

---

## `TourItinerary`

Quản lý lịch trình.

```text
id
tour_id
day_number
title
description
meals
accommodation
note
sort_order
```

---

## `Departure`

Quản lý lịch khởi hành.

```text
id
tour_id
departure_date
return_date
capacity
held_seats
confirmed_seats
adult_price
child_price
infant_price
minimum_guests
status
created_at
updated_at
```

---

## `Booking`

Đơn đặt tour.

```text
id
booking_code
user_id
departure_id
contact_name
contact_email
contact_phone
contact_address
adult_count
child_count
infant_count
adult_price
child_price
infant_price
subtotal
surcharge
discount_amount
total_amount
paid_amount
remaining_amount
booking_status
payment_status
promotion_id
note
hold_expires_at
created_at
updated_at
```

---

## `BookingPassenger`

Danh sách hành khách.

```text
id
booking_id
full_name
date_of_birth
gender
passenger_type
identity_number
passport_number
nationality
note
```

---

## `Payment`

Giao dịch thanh toán.

```text
id
booking_id
transaction_code
provider_transaction_id
amount
payment_method
status
paid_at
content
created_at
updated_at
```

---

## `Promotion`

Khuyến mãi.

```text
id
code
name
description
discount_type
discount_value
minimum_order_value
maximum_discount
start_date
end_date
usage_limit
used_count
limit_per_user
status
created_at
updated_at
```

---

## `PromotionUsage`

Lịch sử sử dụng voucher.

```text
id
promotion_id
user_id
booking_id
used_at
```

---

## `Review`

Đánh giá.

```text
id
user_id
tour_id
booking_id
rating
content
status
created_at
updated_at
```

---

## `Favorite`

Tour yêu thích.

```text
id
user_id
tour_id
created_at
```

---

## `Refund`

Hoàn tiền.

```text
id
booking_id
payment_id
refund_code
amount
reason
status
processed_by
processed_at
created_at
updated_at
```

---

## `Notification`

Thông báo.

```text
id
user_id
title
content
type
is_read
created_at
```

---

## `AuditLog`

Lịch sử thao tác quản trị.

```text
id
user_id
action
entity_type
entity_id
old_value
new_value
created_at
```

---

# PHẦN XVIII. QUAN HỆ DỮ LIỆU

# 59. Các quan hệ chính

```text
Role 1 --- N User

Destination 1 --- N Attraction

Destination 1 --- N Article

TourCategory 1 --- N Tour

Tour N --- N Destination
thông qua TourDestination

Tour 1 --- N TourImage

Tour 1 --- N TourItinerary

Tour 1 --- N Departure

User 1 --- N Booking

Departure 1 --- N Booking

Booking 1 --- N BookingPassenger

Booking 1 --- N Payment

Booking 1 --- N Refund

Promotion 1 --- N PromotionUsage

User 1 --- N PromotionUsage

User N --- N Tour
thông qua Favorite

Tour 1 --- N Review

User 1 --- N Review

Booking 1 --- 0..1 Review

User 1 --- N Notification

User 1 --- N AuditLog
```

---

# PHẦN XIX. LUỒNG NGHIỆP VỤ TỔNG THỂ

# 60. Luồng giới thiệu du lịch

```text
Admin tạo điểm đến
→ Admin thêm địa điểm tham quan
→ Admin tạo bài viết
→ Admin liên kết tour với điểm đến
→ Admin xuất bản
→ Người dùng xem điểm đến
→ Người dùng xem địa điểm
→ Người dùng xem bài viết
→ Người dùng xem tour liên quan
```

---

# 61. Luồng tạo và mở bán tour

```text
Admin tạo danh mục tour
→ Admin tạo tour
→ Admin liên kết điểm đến
→ Admin thêm hình ảnh
→ Admin tạo lịch trình
→ Admin tạo lịch khởi hành
→ Admin thiết lập giá
→ Admin thiết lập số chỗ
→ Admin mở bán
```

---

# 62. Luồng đặt tour

```text
Khách tìm kiếm tour
→ Xem chi tiết
→ Chọn lịch khởi hành
→ Chọn số lượng khách
→ Nhập thông tin người đặt
→ Nhập thông tin hành khách
→ Backend kiểm tra số chỗ
→ Backend tính giá
→ Áp dụng khuyến mãi
→ Backend tính lại tổng tiền
→ Khách xác nhận
→ Tạo booking
→ Giữ chỗ
→ Khách thanh toán
→ Xác nhận thanh toán
→ Xác nhận booking
→ Cập nhật số chỗ
→ Gửi thông báo
```

---

# 63. Luồng thanh toán

```text
Khách chọn phương thức thanh toán
→ Hệ thống tạo Payment
→ Gửi yêu cầu tới cổng thanh toán
→ Khách thanh toán
→ Cổng thanh toán callback
→ Backend xác minh
→ Payment thành công
→ Cập nhật paid_amount
→ Cập nhật payment_status
→ Cập nhật booking_status nếu đủ điều kiện
→ Gửi thông báo
```

---

# 64. Luồng hủy booking

```text
Khách chọn booking
→ Gửi yêu cầu hủy
→ Backend kiểm tra điều kiện
→ Xác định phí hủy
→ Tính tiền hoàn
→ Khách xác nhận
→ Nhân viên xử lý
→ Booking chuyển đã hủy
→ Trả lại số chỗ
→ Tạo Refund
→ Hoàn tiền
→ Gửi thông báo
```

---

# 65. Luồng hoàn thành tour

```text
Đến ngày khởi hành
→ Departure chuyển đang diễn ra
→ Tour kết thúc
→ Departure chuyển hoàn thành
→ Booking hợp lệ chuyển hoàn thành
→ Khách được phép đánh giá
```

---

# PHẦN XX. YÊU CẦU PHI CHỨC NĂNG

# 66. Bảo mật

Hệ thống cần:

* Hash mật khẩu.
* Không lưu mật khẩu plaintext.
* Xác thực người dùng.
* Phân quyền.
* Kiểm tra quyền tại backend.
* Validate dữ liệu đầu vào.
* Chống SQL Injection.
* Chống XSS.
* Chống CSRF nếu cần.
* Bảo vệ API.
* Không tin dữ liệu giá từ frontend.
* Không tin số tiền thanh toán do frontend gửi.
* Không lưu thông tin thẻ ngân hàng nhạy cảm.
* Xác minh callback thanh toán.
* Hạn chế brute force đăng nhập.
* Quản lý token an toàn.

---

# 67. Hiệu năng

Hệ thống nên:

* Phân trang danh sách.
* Tối ưu query.
* Tránh N+1 query.
* Index trường thường tìm kiếm.
* Tối ưu hình ảnh.
* Có lazy loading ảnh.
* Cache dữ liệu phù hợp nếu cần.

Các trường nên cân nhắc index:

```text
booking_code
tour_code
email
phone
departure_date
booking_status
payment_status
transaction_code
promotion_code
```

---

# 68. Toàn vẹn dữ liệu

Hệ thống phải tránh:

* Bán vượt số chỗ.
* Thanh toán trùng.
* Hoàn tiền trùng.
* Dùng voucher vượt giới hạn.
* Giá booking bị thay đổi khi giá tour thay đổi.
* Booking không có departure hợp lệ.
* Payment không thuộc booking.
* Review không có booking hoàn thành.

---

# 69. Transaction

Các nghiệp vụ quan trọng cần sử dụng transaction.

Ví dụ:

```text
Tạo booking
+ Giữ chỗ
```

hoặc:

```text
Xác nhận thanh toán
+ Cập nhật số tiền booking
+ Cập nhật trạng thái
+ Cập nhật số chỗ
```

Nếu một bước lỗi thì phải rollback.

---

# 70. Xử lý đồng thời

Cần lưu ý trường hợp hai khách cùng đặt những chỗ cuối cùng.

Ví dụ:

```text
Tour còn 2 chỗ
```

Khách A muốn đặt:

```text
2 chỗ
```

Khách B cũng muốn đặt:

```text
2 chỗ
```

Nếu chỉ kiểm tra ở frontend, cả hai có thể cùng thấy còn 2 chỗ.

Backend cần sử dụng:

* Transaction.
* Database lock.
* Atomic update.
* Optimistic locking.

để đảm bảo chỉ một booking được phép giữ số chỗ cuối cùng.

---

# PHẦN XXI. PHẠM VI ĐỒ ÁN ĐỀ XUẤT

# 71. Chức năng cốt lõi nên thực hiện

Đối với đồ án sinh viên, nên ưu tiên các chức năng sau:

1. Đăng ký.
2. Đăng nhập.
3. Đăng xuất.
4. Quên mật khẩu.
5. Quản lý hồ sơ.
6. Phân quyền.
7. Quản lý điểm đến.
8. Quản lý địa điểm tham quan.
9. Quản lý bài viết du lịch.
10. Quản lý danh mục tour.
11. Quản lý tour.
12. Quản lý lịch trình.
13. Quản lý lịch khởi hành.
14. Tìm kiếm tour.
15. Lọc tour.
16. Xem chi tiết tour.
17. Đặt tour.
18. Quản lý hành khách.
19. Kiểm tra số chỗ.
20. Tính giá.
21. Mã giảm giá.
22. Thanh toán.
23. Đặt cọc.
24. Quản lý booking.
25. Hủy booking.
26. Hoàn tiền.
27. Đánh giá.
28. Tour yêu thích.
29. Thông báo.
30. Dashboard.
31. Thống kê doanh thu.
32. Thống kê booking.

---

# 72. Chức năng nâng cao

Nếu còn thời gian có thể bổ sung:

* Chat với nhân viên.
* AI chatbot.
* Google Maps.
* Đăng nhập Google.
* Đăng nhập Facebook.
* Gửi email tự động.
* QR Code booking.
* Xuất vé điện tử.
* Xuất hóa đơn PDF.
* Recommendation System.
* Gợi ý tour cá nhân hóa.
* Tìm kiếm bằng AI.
* SMS.
* Push Notification.

Các chức năng nâng cao không nên được ưu tiên trước khi nghiệp vụ booking, thanh toán và số chỗ hoạt động ổn định.

---

# PHẦN XXII. KIẾN TRÚC NGHIỆP VỤ CỐT LÕI

# 73. Chuỗi nghiệp vụ giới thiệu du lịch

```text
Destination
→ Attraction
→ Article
→ Tour liên quan
```

Ý nghĩa:

```text
Destination
```

là điểm đến tổng quát.

```text
Attraction
```

là địa điểm tham quan cụ thể.

```text
Article
```

là nội dung giới thiệu và cẩm nang.

```text
Tour
```

là sản phẩm thương mại liên quan đến điểm đến.

---

# 74. Chuỗi nghiệp vụ đặt tour

```text
Tour
→ Departure
→ Booking
→ BookingPassenger
→ Payment
→ Refund
→ Review
```

Trong đó bốn đối tượng quan trọng nhất là:

```text
Tour
→ Departure
→ Booking
→ Payment
```

---

# 75. Phân biệt Tour và Departure

Không được gộp Tour và Departure.

Ví dụ:

```text
Tour:
Đà Nẵng - Hội An 3N2Đ
```

là sản phẩm.

Trong khi:

```text
Departure 1:
01/10/2026

Departure 2:
08/10/2026

Departure 3:
15/10/2026
```

là những lần tổ chức khác nhau của cùng một tour.

Mỗi departure có thể có:

* Ngày khác nhau.
* Số chỗ khác nhau.
* Giá khác nhau.
* Trạng thái khác nhau.

---

# 76. Phân biệt Booking và Payment

Booking là đơn đặt tour.

Payment là giao dịch thanh toán.

Ví dụ:

```text
Booking:
BK001
Tổng tiền: 10.000.000
```

Có thể có:

```text
Payment 1:
3.000.000
```

và:

```text
Payment 2:
7.000.000
```

Do đó:

```text
Booking 1 --- N Payment
```

---

# 77. Phân biệt Customer và Passenger

Customer là người đặt tour.

Passenger là người tham gia tour.

Ví dụ:

Nguyễn Văn A đặt tour cho:

```text
Nguyễn Văn A
Nguyễn Thị B
Nguyễn Văn C
```

Booking có một người đặt nhưng có ba hành khách.

Do đó không nên sử dụng trực tiếp thông tin tài khoản làm toàn bộ danh sách hành khách.

---

# 78. Phân biệt Tour Price và Booking Price

Tour Price là giá hiện tại của tour.

Booking Price là giá đã chốt tại thời điểm khách đặt.

Ví dụ:

Ngày 01/10:

```text
Giá tour: 5.000.000
```

Khách đặt tour.

Ngày 05/10:

```text
Admin tăng giá: 5.500.000
```

Booking cũ vẫn phải:

```text
5.000.000
```

Do đó giá phải được snapshot vào booking.

---

# 79. Phân biệt Booking Status và Payment Status

Ví dụ:

```text
Booking status:
Đã xác nhận
```

nhưng:

```text
Payment status:
Đã đặt cọc
```

Hai trạng thái không giống nhau.

Không nên tạo một trường `status` duy nhất để quản lý toàn bộ.

---

# PHẦN XXIII. USE CASE TỔNG QUÁT

# 80. Use Case của khách vãng lai

Khách vãng lai:

* Đăng ký.
* Đăng nhập.
* Xem trang chủ.
* Xem điểm đến.
* Xem địa điểm tham quan.
* Xem bài viết.
* Xem danh sách tour.
* Tìm kiếm tour.
* Lọc tour.
* Xem chi tiết tour.
* Xem đánh giá.

---

# 81. Use Case của khách hàng

Khách hàng:

* Đăng xuất.
* Cập nhật hồ sơ.
* Đổi mật khẩu.
* Quản lý yêu thích.
* Chọn lịch khởi hành.
* Đặt tour.
* Nhập hành khách.
* Áp dụng voucher.
* Thanh toán.
* Xem booking.
* Hủy booking.
* Theo dõi hoàn tiền.
* Xem thông báo.
* Đánh giá tour.

---

# 82. Use Case của nhân viên

Nhân viên:

* Đăng nhập.
* Xem booking.
* Tìm booking.
* Xác nhận booking.
* Xem hành khách.
* Xác nhận thanh toán.
* Ghi nhận thanh toán.
* Xử lý hủy.
* Xử lý hoàn tiền.
* Theo dõi departure.
* Hỗ trợ khách hàng.

---

# 83. Use Case của quản trị viên

Quản trị viên:

* Quản lý user.
* Quản lý role.
* Quản lý destination.
* Quản lý attraction.
* Quản lý article.
* Quản lý article category.
* Quản lý tour category.
* Quản lý tour.
* Quản lý tour image.
* Quản lý itinerary.
* Quản lý departure.
* Quản lý booking.
* Quản lý payment.
* Quản lý refund.
* Quản lý promotion.
* Quản lý review.
* Quản lý notification.
* Xem dashboard.
* Xem thống kê.
* Xem doanh thu.

---

# PHẦN XXIV. CẤU TRÚC HỆ THỐNG ĐỀ XUẤT

# 84. Phần người dùng

Có thể gồm các trang:

```text
/
```

Trang chủ.

```text
/destinations
```

Danh sách điểm đến.

```text
/destinations/{slug}
```

Chi tiết điểm đến.

```text
/attractions/{slug}
```

Địa điểm tham quan.

```text
/articles
```

Danh sách bài viết.

```text
/articles/{slug}
```

Chi tiết bài viết.

```text
/tours
```

Danh sách tour.

```text
/tours/{slug}
```

Chi tiết tour.

```text
/booking
```

Đặt tour.

```text
/my-bookings
```

Booking của khách.

```text
/favorites
```

Tour yêu thích.

```text
/profile
```

Hồ sơ cá nhân.

```text
/notifications
```

Thông báo.

---

# 85. Phần quản trị

Có thể gồm:

```text
/admin
```

Dashboard.

```text
/admin/users
```

Quản lý tài khoản.

```text
/admin/destinations
```

Quản lý điểm đến.

```text
/admin/attractions
```

Quản lý địa điểm.

```text
/admin/articles
```

Quản lý bài viết.

```text
/admin/tours
```

Quản lý tour.

```text
/admin/departures
```

Quản lý lịch khởi hành.

```text
/admin/bookings
```

Quản lý booking.

```text
/admin/payments
```

Quản lý thanh toán.

```text
/admin/refunds
```

Quản lý hoàn tiền.

```text
/admin/promotions
```

Quản lý khuyến mãi.

```text
/admin/reviews
```

Quản lý đánh giá.

```text
/admin/reports
```

Báo cáo.

---

# PHẦN XXV. KẾT LUẬN

Hệ thống giới thiệu du lịch và đặt tour không chỉ là một website hiển thị danh sách tour.

Hệ thống gồm hai nhóm nghiệp vụ lớn.

## Nghiệp vụ giới thiệu du lịch

Bao gồm:

```text
Điểm đến
→ Địa điểm tham quan
→ Bài viết
→ Cẩm nang
→ Văn hóa
→ Ẩm thực
→ Tour liên quan
```

Mục đích là giúp người dùng tìm hiểu thông tin trước khi lựa chọn chuyến đi.

## Nghiệp vụ đặt tour

Bao gồm:

```text
Tour
→ Lịch trình
→ Lịch khởi hành
→ Kiểm tra chỗ
→ Đặt tour
→ Hành khách
→ Khuyến mãi
→ Thanh toán
→ Xác nhận
→ Thực hiện tour
→ Hủy/hoàn tiền nếu có
→ Hoàn thành
→ Đánh giá
```

Hai nhóm nghiệp vụ được liên kết thông qua:

```text
Destination
↔ Tour
```

Kiến trúc nghiệp vụ trung tâm của hệ thống là:

```text
Destination
→ Tour
→ Departure
→ Booking
→ Payment
```

Trong đó:

* `Destination` quản lý nội dung giới thiệu du lịch.
* `Tour` quản lý sản phẩm du lịch.
* `Departure` quản lý từng lịch khởi hành cụ thể.
* `Booking` quản lý đơn đặt tour.
* `Payment` quản lý giao dịch thanh toán.

Khi thiết kế hệ thống cần đặc biệt tuân thủ các nguyên tắc:

1. Không gộp `Tour` và `Departure`.
2. Không gộp `Booking` và `Payment`.
3. Không gộp trạng thái booking và trạng thái thanh toán.
4. Người đặt và hành khách là hai khái niệm khác nhau.
5. Giá booking phải được lưu tại thời điểm khách đặt.
6. Backend phải tự tính lại giá.
7. Backend phải kiểm tra lại số chỗ.
8. Phải xử lý đồng thời để tránh bán vượt chỗ.
9. Payment phải chống xử lý trùng.
10. Refund phải chống hoàn tiền trùng.
11. Dữ liệu đã phát sinh nghiệp vụ không nên bị xóa vật lý.
12. Phân quyền phải được kiểm tra ở backend.
13. Các nghiệp vụ quan trọng phải sử dụng transaction.
14. Callback thanh toán phải được xác minh.
15. Phần giới thiệu du lịch phải thực sự tồn tại trong hệ thống nếu tên đề tài là **“Hệ thống giới thiệu du lịch và đặt tour”**.

---

# PHẦN XXVI. BỔ SUNG CHO BẢN XÂY DỰNG LẠI

# 86. Chính sách và điều kiện triển khai

Nội dung rà soát đầy đủ, sơ đồ chuyển trạng thái dạng bảng, danh sách màn hình và 15 kịch bản nghiệm thu được lưu tại [docs/RA_SOAT_NGHIEP_VU.md](docs/RA_SOAT_NGHIEP_VU.md). BR51–BR65 là các ràng buộc bổ sung; các lựa chọn sản phẩm bên dưới là đề xuất để thống nhất khi triển khai, chưa phải chính sách doanh nghiệp đã được xác nhận.

| Nội dung | Đề xuất cho bản đầu |
|---|---|
| Phân loại tuổi | Theo tuổi tại ngày khởi hành: người lớn từ 12; trẻ em từ 5 đến dưới 12; em bé dưới 5. |
| Sức chứa | Mỗi hành khách chiếm một đơn vị sức chứa tour, kể cả em bé; chưa mô hình hóa ghế máy bay/phòng riêng. |
| Giữ chỗ và cọc | Giữ 15 phút; cọc tối thiểu 30% tổng tiền sau giảm giá, làm tròn lên số đồng; các giá trị cấu hình được. |
| Phần tiền còn lại | Deadline đề xuất trước khởi hành 24 giờ; đặt sát deadline phải trả đủ và vẫn phải trước mốc đóng đăng ký. |
| Hủy booking | Phí tính trên tổng booking theo chính sách đã lưu; tiền hoàn tối đa bằng số đã thu trừ phí, không âm và trừ các khoản đã hoàn. |
| Voucher | Tối đa một mã/booking; giữ lượt khi giữ chỗ, tiêu thụ khi xác nhận, trả lượt khi hết hạn hoặc hủy trước xác nhận. |
| Thanh toán | Ưu tiên chuyển khoản có đối soát; cổng online triển khai sandbox khi có cấu hình. Khách báo chuyển khoản chưa được coi là SUCCESS. |
| Báo cáo | Thực thu theo paid_at, thực hoàn theo processed_at; thu ròng trong kỳ bằng thực thu trừ thực hoàn trong kỳ. |
| Nền tảng | Đề xuất mobile cho khách hàng, web cho nhân viên/quản trị; repo hiện tại mới là React web. |

Mức tuổi, thời hạn, tỷ lệ và chính sách phải được hiển thị trước khi khách xác nhận và lưu bản chụp cùng booking. Giao diện phải lấy trạng thái booking và kết quả thanh toán từ backend.

Các phần dữ liệu cần bổ sung bằng migration gồm hồ sơ yêu cầu hủy, chính sách snapshot, deadline, khóa chống lặp giao dịch, trạng thái lượt voucher và token khôi phục mật khẩu/phiên. Không coi việc sửa tài liệu là đã triển khai xong các phần này trong backend.
