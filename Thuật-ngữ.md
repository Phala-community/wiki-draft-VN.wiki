## Các phương pháp tìm kiếm phổ biến
1. Baidu `Blockchain từ để tra cứu`
2. Baidu Scholar hoặc Google Scholar `Nhập từ để tra cứu`
3. Tìm một số [bảng thuật ngữ blockchain do cư dân mạng biên soạn](http://www.pinlue.com/article/2017/12/0613/274969658843.html) và nhập `từ cần kiểm tra` sau khi nhấn `ctrl + F`.

## Attestation 验证: Chứng thực
Trong hệ thống xác thực Phala, **chứng thực** là một loại thông báo mà người xác thực phát đi cho biết liệu họ nghĩ khối ứng cử viên parachain là hợp lệ hay không hợp lệ.

## Block 区块: Khối
Một tập hợp dữ liệu, chẳng hạn như các giao dịch, cùng cho thấy sự chuyển đổi trạng thái của blockchain.

## Block explorer 区块浏览器: Trình duyệt khối
Một ứng dụng cho phép người dùng khám phá các khối khác nhau trên một blockchain.

## BLS BLS签名
Chữ ký Boneh-Lynn-Shacham (BLS) ký chậm, xác minh rất chậm, yêu cầu các đường cong thân thiện ghép nối chậm và kém an toàn hơn nhiều và có xu hướng dễ uốn nguy hiểm. Tuy nhiên, BLS cho phép một loạt các tùy chọn tổng hợp chữ ký vượt xa bất kỳ sơ đồ chữ ký đã biết nào khác, điều này làm cho BLS trở thành một sơ đồ ưa thích để bỏ phiếu trong các thuật toán đồng thuận và cho chữ ký ngưỡng.

## Bonding 绑定: Liên kết
Một quy trình mà các mã thông báo có thể bị "đóng băng" để đổi lấy một số lợi ích khác. Ví dụ: đặt cọc là một hình thức liên kết mà bạn nhận được phần thưởng để đổi lấy việc đảm bảo mạng. Bạn cũng có thể liên kết mã thông báo để đổi lấy một khe cắm parachain.

## Byzantine Fault Tolerance 拜占庭容错: Khả năng chịu lỗi của Byzantine
Thuộc tính của một hệ thống chịu được các lỗi của Byzantine; nghĩa là, một hệ thống mà không chỉ các hệ thống con riêng lẻ có thể bị lỗi mà còn có thể không rõ ràng là một hệ thống con cụ thể có bị lỗi hay không. Có nghĩa là, những người quan sát khác nhau trên hệ thống có thể không đồng ý về việc hệ thống có bị lỗi hay không. Đảm bảo khả năng chịu lỗi của Byzantine là một phần quan trọng trong việc phát triển bất kỳ hệ thống phân tán nào.

## Consensus 共识: Nhất trí
Quá trình một nhóm các thực thể đồng ý về một giá trị dữ liệu cụ thể (chẳng hạn như thứ tự và cấu tạo của các khối trên blockchain). Có nhiều thuật toán được sử dụng để xác định sự đồng thuận.

## Dapps Dapp(去中心化应用)
Một thuật ngữ chung cho một ứng dụng phi tập trung, nghĩa là một ứng dụng chạy như một phần của mạng phân tán thay vì chạy trên một hệ thống hoặc tập hợp hệ thống cụ thể.

## PHAs

## Duty Roster: Bảng phân công nhiệm vụ
Một bảng tra cứu chỉ định công việc mà một trình xác thực cụ thể bắt buộc phải thực hiện (tức là chứng thực tính hợp lệ của một paracahain cụ thể). Bảng phân công nhiệm vụ thường xuyên xáo trộn bộ xác thực thành các tập con khác nhau cho mỗi parachain.

## Era 区块时(大部分时候也直接用era来说): Kỷ nguyên
Một (toàn bộ) số phiên, là khoảng thời gian mà trình xác thực đặt (và từng bộ đề cử đang hoạt động của trình xác thực) được tính toán lại và nơi phần thưởng được trả.

## Equivocation 验证器矛盾: Không rõ ràng
Cung cấp thông tin xung đột cho mạng. BABE tương đương đòi hỏi phải tạo nhiều khối trong cùng một vị trí. Việc trang bị GRANDPA sẽ bao gồm việc ký kết nhiều chuỗi xung đột.

## Extrinsic 交易: Phép ngoại cảm
Những thay đổi trạng thái đến từ thế giới bên ngoài, tức là chúng không phải là một phần của chính hệ thống. Phép ngoại cảm có thể có hai dạng, "[nội dung](https://github.com/Phala-community/wiki-draft-VN/wiki/Thu%E1%BA%ADt-ng%E1%BB%AF#Inherent-nội-dung)" và "[giao dịch](https://github.com/Phala-community/wiki-draft-VN/wiki/Thu%E1%BA%ADt-ng%E1%BB%AF#Transaction-交易-Giao-dịch)".

## Finality 区块确认: Cuối cùng
Thuộc tính của một khối không thể hoàn nguyên. Nói chung, các khối được tạo không phải là cuối cùng cho đến một thời điểm nào đó trong tương lai - có lẽ không bao giờ, trong trường hợp "tính cuối cùng theo xác suất". Chuỗi chuyển nối tiếp Polkadot sử dụng tiện ích xác định tính cuối cùng được gọi là GRANDPA.

## Inherent: Nội dung
Phép ngoại cảm vốn là "sự thật vốn có." Nội dung không bị đồn thổi trên mạng và được tác giả khối ghép vào. Chúng không đúng như mong muốn gửi tiền, do đó chúng không mang theo chữ ký. Thời gian chạy của blockchain phải có các quy tắc để xác thực nội dung. Ví dụ: dấu thời gian là nội dung. Chúng được xác thực bằng cách nằm trong một số biên mà mỗi trình xác thực cho là hợp lý.

## Transaction 交易: Giao dịch
Một phép ngoại cảm được ký kết. Các giao dịch được đồn thổi trên mạng và phải trả phí giao dịch. Các giao dịch là "có thể đúng", không giống như nội dung. Ví dụ: người ta có thể chứng minh rằng Alice muốn gửi tiền cho Bob bằng việc cô ấy đã ký một thông báo chuyển tiền bằng khóa cá nhân của mình.