## Sự kiện và thủ tục
### 1. Tại sao nó hiển thị `insufficientblance` khi tôi xác minh tài khoản của mình?
Đặt Danh tính trên chuỗi sẽ cần 10 mã thông báo thử nghiệm. Vui lòng cố gắng lấy thêm mã thông báo thử nghiệm.

### 2. Tại sao tôi không thể nhận tPHA?
Vui lòng đặt tên người dùng cho tài khoản BiYong của bạn trước.

### 3. Đặt `username` trên BiYong như thế nào?
Mở BiYong - Nhấn **Mine** - Nhấn **Setting** - Nhấn **Username**

### 4. Tại sao tôi không thể bỏ phiếu cho một đề xuất hoặc một ứng cử viên hội đồng?
Đã nhập quá nhiều giá trị phiếu bầu. Bạn nên nhập 5.

### 5. Tại sao nó có giá 125 PHA?
Hãy kiểm tra cẩn thận. Nó có giá 125 micro PHA, tương đương với 0,125 PHA.

### 6. Làm thế nào/Khi nào để nhận phần thưởng?
Vì vẫn còn các chức năng đang được phát triển, chúng tôi sẽ phân phối 10 PHA vào ví ETH của bạn sau khi chức năng cuối cùng được khởi chạy.

### 7. Tại sao tôi không thể thấy PHA của tôi?
Vui lòng trả lời "video hướng dẫn" trong nhóm Phala → Cách thêm PHA vào ví của bạn

### 8.Gặp lỗi này như bên dưới
```
Error while dialing /dns/telemetry.polkadot.io/tcp/443/x-parity-wss/%2Fsubmit%2F: Custom { kind: Other, error: Other(B(A(Transport(ResolveError { domain_name: "telemetry.polkadot.io", error: Custom { kind: Other, error: "failed to lookup address information: Temporary failure in name resolution" } })))) }
2020-07-19 00:05:46   Syncing 22.0 bps, target=#14892 (1 peers), best: #10939 (0xf733…4443), finalized #10939 (0xf733…4443),  21.2kiB/s  0.4kiB/s
2020-07-19 00:05:47  Discovered new external address for our node: /ip4/112.93.255.201/tcp/30333/p2p/12D3KooWRmyyn4it51aWwD5CEh5bqN4A4Ya6aoNZ5P7YptTFVM2j
```

Có thể do mạng không ổn định của bạn. Và đó chỉ là một cảnh báo sẽ không ảnh hưởng đến cài đặt nút.

### 9. Sự khác biệt giữa TEE, GK và Node trên bảng điều khiển Phala là gì?
* Node: Full-node
* TEE: Thiết lập nút Người gác cổng nhưng đang chờ đăng ký
* GK: Người gác cổng đã đăng ký thành công

### 10. Tôi có phải nâng cấp lên 3.0 không?
Nó là bắt buộc đối với Người gác cộng, nhưng không cần thiết đối với Full-node.

## Người gác cổng
### 1. Tại sao những người khác đều là GK nhưng tôi lại là TEE trên bảng điều khiển?
Có quá nhiều ứng cử viên cho Người gác cổng. Hãy chờ đợt sau.
* Node: Full-node
* TEE: Thiết lập nút Người gác cổng nhưng đang chờ đăng ký
* GK: Người gác cổng đã đăng ký thành công

### 2. Có yêu cầu gì để trở thành Người gác cổng không?
Người gác cổng yêu cầu ít nhất một năm kinh nghiệm vận hành và bảo trì Linux.

### 3. Gặp tình huống này khi đăng ký TEE
![](https://camo.githubusercontent.com/92d98163341ee4b04fd8b099364d9a4760313e0e/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f4e72677044666b306b6435766a7278396966345f715761395f2d4d636b55454a4e7a427a656f756c6b6d6b6d76476c6751465357762d4f496d37506e325862762d3066315577696730674f76584e434741696a4c49555a3447663245623153524261426a4367646a6c39482d3242586e684a67734a727845394657414b594f527648794835613738)   
![](https://camo.githubusercontent.com/a67f49ffe32323b64436b7a351f8f17829f266a6/68747470733a2f2f6c68352e676f6f676c6575736572636f6e74656e742e636f6d2f58562d42397745656a457263756b6f7473476953474a7a36657746447931614b546b416d4f526578513836736f4f5a574f32344f3254716f4765425f68493866436f42633076447674394b2d544446307a304a6479442d473944566d53304573317a33524f7a3976396a7a3261424c6959706d6e3935585863367a636d56616c7564626673336444)   
Vui lòng kiểm tra xem trình điều khiển SGX của bạn đã được cài đặt thành công chưa và máy tính của bạn có được khởi động ở chế độ UEFI hay không.

### 4. Có cần thiết phải chạy một nút Người gác cổng với IP tĩnh không?
Không. Nhưng có thể có khả năng ngoại tuyến nếu bạn đang chạy với một IP mạng nội bộ.

### 5. Gặp `libsgx_urts.so`:
![](https://camo.githubusercontent.com/a15e9f47180b5ffad01119fd7bd3f66983a7807d/68747470733a2f2f6c68332e676f6f676c6575736572636f6e74656e742e636f6d2f37575878744365725168487743625366327568452d596f332d4850377672475658707a5a6c564e44735f52436f50494c686f4b69644d7358716c656c71345466707856366a4a626151414357585657632d335954595071797a49644d4b6a6b53634854577056366d6831674e746d69665230726263327632323275344952504553615955454b556b)  
Vui lòng tải xuống phiên bản trình điều khiển SGX mới nhất tại https://01.org/intel-softwareguard-extensions/downloads/intel-sgx-dcap-1.7-release

### 6. Tôi có thể chạy bao nhiêu nút Người gác cổng với một cáp mạng?
Bạn có thể chạy rất nhiều, miễn là bạn có thiết bị TEE.

### 7. Làm thế nào để Người gác cổng nhận được phần thưởng?
Đặt danh tính trên chuỗi.

## Full-node
### 1. Thiết lập Full-node như thế nào?
Vui lòng tham khảo [hướng dẫn](https://wiki.phala.network/en-us/basics/run-a-full-node/) của chúng tôi với máy tính VPS hoặc Ubuntu 18.04.

### 2. Sự khác biệt giữa full-node và nút Người gác cổng là gì?
* Độ khó: Full-node dễ dàng hơn.
* Phần cứng: Cả hai đều cần chạy máy tính của bạn 24/7. Nhưng full-node không yêu cầu thiết bị có SGX, có nghĩa là INTEL và AMD đều có được. Nút Người gác cổng yêu cầu một thiết bị có SGX, có thể là máy khai thác của chúng tôi hoặc các thiết bị khác vượt qua thử nghiệm đánh thức.
* Đặt cọc: Đối với testnet, chỉ Người giữ cổng mới cần đặt cọc 10 tPHA. Đối với mainnet, full-node vẫn chưa đặt cọc. Số tiền đặt cọc chính xác cho Người gác cổng sẽ được cập nhật chính thức.
* Phần thưởng: Đối với testnet, cả hai đều có thể nhận được phần thưởng PHA. Đối với mainnet, không có phần thưởng nào dành cho full-node và những Người giữ cổng không có đủ người bầu chọn.

### 3. Sự khác biệt giữa các nút và khai thác là gì?
Nút không phải là khai thác và khai thác không nhất thiết phải là nút. Để có sự phân biệt cụ thể, vui lòng tra Google và tìm hiểu về sự khác biệt giữa sổ cái phân tán và mã thông báo.

### 4. Làm sao để kiểm tra nút của tôi?
Nhấn https://telemetry.polkadot.io/#list/Phala%20PoC-2  
Làm thế nào để tìm thấy nó trên Telemetry một cách nhanh chóng?
Nhấp vào thanh màu xám này phía trên tất cả các tên. Chờ cho đến khi nó chuyển sang màu hồng, sau đó tất cả các nút sẽ được sắp xếp theo thứ tự bảng chữ cái theo tên của chúng.  
![](https://camo.githubusercontent.com/da1092a8415acc84b8e4a9d78f41ce514767f19a/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f79757175652f302f323032302f706e672f313734323237352f313539343936353435353936352d66626532303533322d346137312d343037622d613037632d3538346130333364393730352e706e67)

### 5. Làm thế nào để kiểm tra phần thưởng của tôi?
Nhấn https://poc2-dashboard.phala.network/#/
Xin lưu ý rằng nếu tên nút không được đặt ở định dạng `AAA | địa chỉ testnet`, nó sẽ không được hệ thống tính toán phần thưởng Phala đưa vào.
Hãy thay đổi tên nút ngay lập tức.

### 6. Làm thế nào để thay đổi tên nút?
#### 6.1 Nhập `./phala-node --name "name | Controller address"` trong operating terminal trên Ubuntu
#### 6.2 Nhập `sudo. /fullnode.sh node name` và đặt tất cả các tên nút của bạn như thế này trong PuTTY
![](https://camo.githubusercontent.com/6516a97d50d205a9461a1bf7f29f3792226ce999/68747470733a2f2f63646e2e6e6c61726b2e636f6d2f79757175652f302f323032302f706e672f313734323237352f313539353332313539343236342d31663865396236392d383566622d343231372d396437642d6134353363353139333332342e706e67)
### 7. Tôi nên làm gì sau khi nó hiển thị `InvalidLestenMultiaddr`?
Vui lòng nâng cấp thời gian chạy nút của bạn lên poc2-3.0-alpha1 bằng cách sử dụng
```
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node

rm -f ./phala-node
curl -sL https://github.com/Phala-Network/phala-blockchain/releases/download/poc2-3.0-alpha1/phala-node -o phala-node
./phala-node --chain poc2 --name "h4x | Fz6if35RXq2jgYeGELBXiTBnSdE8NqDkA3iah5dG3hBaWXd"
```

### 8. Điều gì sẽ xảy ra nếu tôi vô tình tắt nút của mình?
Nhập `./phala-node --chain poc2 --name "node name | testname"`

### 9. Làm thế nào để chạy lại full-node khi nó đang chạy trên một máy ảo?
Nhập lại ba dòng mã.

### 10. Tôi có thể cài đặt Ubuntu với máy ảo trên Win để chạy các Full-node không?
Có.