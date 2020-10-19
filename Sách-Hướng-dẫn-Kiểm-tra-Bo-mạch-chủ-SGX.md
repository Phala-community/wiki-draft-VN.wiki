## Cảnh báo
Xin lưu ý rằng kiểm tra này sẽ XÓA DỮ LIỆU của máy tính ban đầu của bạn. Chúng tôi thực sự khuyên bạn nên xử lý bài kiểm tra này trên thiết bị dự phòng của bạn.

Sau khi thử nghiệm, hệ thống Windows của bạn sẽ được thay thế bằng hệ thống Linux. Nếu máy tính của bạn được sử dụng cho công việc hoặc mục đích khác, hãy nhớ chuẩn bị một USB cài đặt Windows để khôi phục thiết bị của bạn sau đó.

Phala SẼ KHÔNG chịu trách nhiệm cho bất kỳ thiệt hại phần cứng hoặc phần mềm hoặc mất mát dữ liệu do thao tác cá nhân không đúng cách.
# Mẹo
Cách xác định CPU của bạn:

https://www.intel.com/content/www/us/en/support/articles/000006059/processors.html

Cách xác định kiểu bo mạch chủ của bạn:

https://www.nextofwindows.com/4-ways-to-find-out-whats-the-motherboard-model-inside-your-windows-7-machine 1

Tóm tắt tất cả các bước bạn sẽ thực hiện:
1. Tạo trình cài đặt cho Ubuntu;
2. Cài đặt BIOS
3. Cài đặt Ubuntu;
4. Tải xuống các tệp thử nghiệm của chúng tôi và giải nén nó;
5. Chạy thử nghiệm

Nó sẽ mất ít hơn 30 phút.
# Trước khi bắt đầu
1. Đảm bảo bạn có máy tính hoặc máy tính xách tay Windows và USB lớn hơn 8 GB.
2. Sao lưu tất cả các tập tin cần thiết của bạn trên máy tính ban đầu và tạo Trình cài đặt cho Windows nếu bạn muốn hệ thống Windows của mình hoạt động trở lại.
3. Tải Ubuntu:  
https://ubuntu.com/download/desktop/thank-you?version=18.04.4&architecture=amd64
4. Tải Rufus:  
https://github.com/pbatard/rufus/releases/download/v3.9/rufus-3.9.exe
5. Tìm kiếm trên Google phím để vào cài đặt BIOS của bạn và bắt đầu lựa chọn đĩa (phím có thể khác nhau tùy theo các nhà cung cấp khác nhau).  
Tài liệu tham khảo: https://www.makeuseof.com/tag/enter-bios-computer/

# Bước 1: Tạo trình cài đặt cho Ubuntu
1. Cắm USB của bạn vào cổng USB trên máy tính của bạn;
2. Mở Rufus.exe mà bạn vừa tải xuống;
3. Làm theo hướng dẫn:  
Thuộc tính ổ đĩa ---------------------------------------------

Thiết bị: tên của Đĩa Flash USB của bạn

Lựa chọn khởi động: nhấn “SELECT”, tìm đến nơi đã tải về Ubuntu của bạn

Sơ đồ phân vùng: MBR

Hệ thống đích: BIOS hoặc UEFI

Các tùy chọn định dạng ---------------------------------------------

Nhãn đĩa: Bỏ qua nó

Tập tin hệ thống: FAT32

Kích thước cụm: 8192 bytes

1. Nhấn "START". Chờ cho đến khi nó hoàn tất.
2. KHÔNG LOẠI BỎ USD CỦA BẠN CHO ĐẾN KHI NÓ KẾT THÚC.
# Bước 2: Thiết lập BIOS
1. Khởi động lại máy tính của bạn, nhanh chóng nhấn phím để vào BIOS mà bạn đã kiểm tra cho đến khi nó chuyển sang trang màu đen hoặc xanh lam
2. Di chuyển con trỏ của bạn với ↑ ↓ ← → và xác nhận bằng Enter
3. Tìm Security → Secure Boot → Disabled (tắt nó đi);
4. Tìm Boot → Boot Mode → UEFI → Abled (mở nó lên);
5. Tìm Boot Priority → Linpus Lite (hoặc bất kỳ tên nào khác với Windows) → Choose (nhấn Enter);
6. Nhấn F10 để lưu lại;
7. Chờ nó khởi động như bình thường. Sau đó khởi động lại máy tính của bạn. Nó sẽ có thể vào hệ thống Ubuntu.
# Bước 3: Cài đặt Ubuntu (cái này sẽ xóa đĩa của bạn)
Để cài đặt với phân vùng, bạn có thể cần làm theo hướng dẫn sau:

https://itsfoss.com/install-ubuntu-dual-boot-mode-windows/

Phala sẽ không chịu trách nhiệm về bất kỳ sự cố hoặc mất dữ liệu nào sau này nếu bạn chọn gói này.
1. Chờ cho đến khi nó nhảy ra một trang đen.
2. Chọn “Install Ubuntu”.
3. Chọn Tiếng Việt.
4. Làm theo các hướng dẫn bình thường.
4. Chọn “xóa đĩa và cài đặt Ubuntu” khi nói đến Loại cài đặt.
6. Thực hiện theo các hướng dẫn nhỏ cho đến khi nó hoàn toàn giải quyết.
# Bước 4: Tải tập tin kiểm tra
1. Mở Firefox, nhập:

http://files.phala.network/phala-test.zip

2. Giải nén gói tệp vào màn hình của bạn.
# Bước 5: Chạy kiểm tra
1. Mở thư mục
2. Nhấn chuột phải và chọn `Open in Terminal`.

![](https://camo.githubusercontent.com/ae89c16806e7f37713bd026c8bf5be9762b2f84a/68747470733a2f2f696d6775722e636f6d2f737432647534742e706e67)

3. Nhập `sudo ./phala-sgx-init.sh`
4. Nhập `mật khẩu của bạn` (lưu ý rằng con trỏ sẽ không di chuyển trong khi nhập)
5. Chờ cho đến khi nó xuất ra như sau:

![](https://camo.githubusercontent.com/b27f054ec39425e11eba4743eeb4ecf64b8d6308/68747470733a2f2f696d6775722e636f6d2f3033366c4f6e512e706e67)

6. Nhập: `reboot`, nhấn `enter` và đợi cho đến khi nó được khởi động lại.
7. Mở thư mục, nhấp chuột phải và chọn lại `Open in Terminal`.
8. Nhập `sudo ./phala-test.sh`
9. Nhập `mật khẩu của bạn`.
10. Chờ nó xuất ra kết quả.

# Bước 6: Kiểm tra kết quả
Nếu nó hiển thị như sau:

![](https://camo.githubusercontent.com/0a80218c230d1b69b01f29f65cd1add7bd7cc800/68747470733a2f2f696d6775722e636f6d2f417974355554522e706e67)

**CHÚC MỪNG! BẠN ĐÃ ĐƯỢC THÔNG QUA!**

Nếu nó là bất cứ mã nào dưới đây, có thể có điều gì đó sai và vui lòng liên hệ với chúng tôi để được hỗ trợ kỹ thuật:

* `SGX HW TEST FAILED!` máy tính của bạn không và sẽ không vượt qua bài kiểm tra bởi vì nó không hỗ trợ SGX.
* `SGX Driver is NOT Readly` Có thể do sự cố của trình điều khiển hoặc phiên bản cũ của BIOS. Bạn có thể phải liên hệ với trung tâm trợ giúp của nhà cung cấp để được trợ giúp thêm.
* `Phala.Network TestAPP is Crash!` Kiểm tra cài đặt BIOS của bạn hoặc liên hệ với các thành viên trong nhóm của chúng tôi.
* `Test FAILED` Thử nhập `sudo ./phala-test.sh` và nhìn nếu nó làm việc. Thông thường nó sẽ cần 3-4 lần. Nếu không, vui lòng liên hệ với các thành viên trong nhóm của chúng tôi để được hỗ trợ.
# Bước 7: Gửi kết quả cho nhân viên của chúng tôi

# CÂU HỎI THƯỜNG GẶP
### 1. Làm cách nào để biết máy tính của tôi có hỗ trợ SGX hay không?
Chúng tôi tạo một DANH SÁCH CPU hỗ trợ cài đặt SGX cho bạn, vì vậy nếu thiết bị của bạn có trong danh sách, bạn có thể tham gia hoạt động này. Nếu có bất kỳ nghi ngờ nào, bạn có thể hỏi nhân viên của chúng tôi.

### 2. Làm thế nào để kiểm tra chip trên máy tính của tôi?
[desktop] -- [my computer] -- right click -- [Properties]

### 3. Người dùng Mac có thể tham gia không?
Mac không được hỗ trợ. Cảm ơn bạn vì sự tham gia của bạn.

### 4. Tôi chỉ có một máy tính và tôi không muốn xóa mọi thứ. Tôi làm gì?
Chúng tôi thực sự khuyên bạn nên xóa.

Phương pháp khoanh vùng phức tạp và rủi ro.

Máy tính không thể làm gì khác trong khi chương trình khai thác của Phala đang chạy.

Do đó, bạn nên sử dụng một máy tính dự phòng để tham gia thử nghiệm của chúng tôi.

Nếu bạn không có thiết bị dự phòng, bạn có thể cân nhắc mua công cụ khai thác của chúng tôi trong tương lai.

### 5. Tại sao tôi không thể thấy một đĩa không phải Windows trong tùy chọn khởi động?
Định dạng USB thành định dạng FAT32, sau đó ghi lại bằng phần mềm và kiểm tra.

Nếu không được, bạn có thể phải đổi USB của mình.

### 6. Tại sao tôi đã nhập mật khẩu chính xác nhưng liên tục cho tôi biết tôi đã sai sau khi tôi nhập lệnh vào terminal?
Khi nhập mật khẩu trên terminal Ubuntu, mật khẩu sẽ không xuất hiện dưới dạng ****** như bình thường và con trỏ sẽ không di chuyển. Thay vào đó, nó sẽ được nhập ở trạng thái ẩn.

Mặc dù nó không được hiển thị, nhưng đầu vào trực tiếp là hợp lệ. Cũng hãy chú ý đến trường hợp của mật khẩu.