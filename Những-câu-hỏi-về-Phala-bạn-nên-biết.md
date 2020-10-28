### 1. Mạng Phala là gì?
Phala là mạng **hợp đồng thông minh bí mật** đầu tiên được xây dựng trên [**Substrate**](https://twitter.com/substrate_io), nhằm cung cấp các dịch vụ tính toán và bảo vệ dữ liệu bí mật cho các doanh nghiệp và người dùng. Mạng Phala sẽ phục vụ toàn bộ hệ sinh thái [**Polkadot**](https://twitter.com/polkadotnetwork) với tư cách là một trong những [**parachain**](https://polkadot.network/technology/#carousel-parachains) của Polkadot.

### 2. Ai là người sáng lập Phala?
Các thành viên cốt lõi trong nhóm của chúng tôi đến từ các công ty Internet nổi tiếng như Google, Tencent, v.v. Hang Yin, Người đồng sáng lập và Giám đốc khoa học của Mạng Phala, là nhà phát triển chính cho thuật toán khai thác Equihash mới của [**Bitcoin Gold**](https://twitter.com/bitcoingold).

### 3. Phala có sản phẩm gì?
* [**pLIBRA**](https://plibra.io/): một thành phần tính toán bí mật được xây dựng cho Libra do nền tảng Web3 cấp
* [**Web3 Analytics**](https://w3a.phala.network/): một công cụ phân tích dữ liệu tiên tiến thế hệ tiếp theo, có thể phân tích dữ liệu người dùng và đưa ra kết quả mà không xâm phạm quyền riêng tư cá nhân.

Khi Mạng Phala phát triển, sẽ có nhiều ứng dụng và dịch vụ tuyệt vời hơn dựa trên Phala để phục vụ mọi người và cộng đồng của chúng ta.

### 4. Phala có tài chính không?
Chúng tôi đã hoàn thành vòng tài trợ đầu tiên và vốn cổ phần tư nhân; Ngoài ra, với sự phát triển của sản phẩm và mạng lưới, sẽ có nhiều phương thức thu nhập phong phú hơn.

### 5. Phala áp dụng công nghệ gì?
Phala áp dụng [**TEE (Môi trường thực thi đáng tin cậy)**](https://en.wikipedia.org/wiki/Trusted_execution_environment) cho phép dữ liệu bí mật chạy trong một môi trường riêng tư và biệt lập và chỉ xuất kết quả khi có sự cho phép.

Nó đảm bảo tính bảo mật bằng cách chạy các hợp đồng thông minh bên trong Mã hóa TEE trên CPU. Ngoài ra, cấu trúc kết hợp như vậy giúp công nghệ TEE có nhiều chức năng, an toàn và tương thích hơn. Cụ thể, Phala có:
* Thiết kế phân lớp và Tìm nguồn cung ứng sự kiện đã được giới thiệu để cho phép khả năng tương tác giữa các hợp đồng và thậm chí cả chuỗi;
* Thiết kế phân lớp đảm bảo tính bảo mật và thời gian chết của thợ đào sẽ không ảnh hưởng đến mạng;
* Bất kỳ ai có CPU Intel đều có thể trở thành thợ đào và blockchain xác minh mọi hoạt động của thợ đào.

Bên cạnh đó, Phala Network được phát triển dựa trên Substrate. Nó cung cấp một hợp đồng bí mật có thể tương tác. Cuối cùng, tất cả các blockchain có thể chia sẻ cơ sở hạ tầng của Mạng Phala, mang lại lợi ích cho toàn bộ hệ sinh thái Web3.

### 6. Sự khác biệt giữa Phala và các dự án cùng loại là gì?
**Tính song song cấp hợp đồng và khả năng kết hợp**! Tám trong số 10 hợp đồng thông minh hàng đầu trong Ethereum được sử dụng kết hợp, vì vậy các hợp đồng bí mật không có khả năng tổng hợp sẽ rất khó sử dụng. Thật không may, không có giao thức tương tự nào thực hiện cùng một hiệu ứng!

Các hợp đồng bí mật của Phala có thể gọi cho nhau trước khi tính toán. Hợp đồng B có thể tham khảo kết quả tính toán chuỗi của hợp đồng A. Phương pháp thực hiện này rất giống với thiết kế của chuỗi tiếp sức và parachain của Polkadot. Những khó khăn là đồng bộ hóa dữ liệu, trình tự trạng thái và giao thức truyền thông. Sau khi nghiên cứu với nhóm Polkadot, chúng tôi đã thiết kế một sơ đồ hoàn thiện. Để biết thêm thông tin, vui lòng tham khảo [Whitepaper kỹ thuật](https://files.phala.network/phala-paper.pdf) để biết thêm chi tiết.

### 7. Tích hợp công nghệ của Phala có phức tạp không?
**Không có gì**. Có 2 lựa chọn:

Nếu bạn không muốn di chuyển hoàn toàn khỏi Ethereum, bạn có thể gọi Phala thông qua hợp đồng cầu nối trên ETH. Các nhà phát triển chỉ cần triển khai một hợp đồng bí mật trên chuỗi Phala để thực hiện hoạt động kinh doanh cốt lõi của họ. Thông qua dữ liệu chuỗi chéo, chúng tôi có thể cho phép các cuộc gọi hai chiều từ ETH đến Phala, không chỉ có thể nhận ra tính bảo mật của Phala mà còn tái sử dụng hệ sinh thái phong phú trên ETH.

Quá trình di chuyển hoàn toàn có thể hoạt động tốt hơn. Phala hỗ trợ hợp đồng thông minh WASM và bất kỳ ngôn ngữ nào hỗ trợ WASM đều có thể được sử dụng để phát triển hợp đồng Phala. Đặc biệt, đối với mã Solidity hiện có, trình biên dịch có thể được sử dụng để tự động di chuyển mã từ Solidity sang WASM.

Đối với các sản phẩm của chúng tôi, chẳng hạn như Web3 Analytics, **sẽ chỉ mất vài phút nữa để kích hoạt chức năng của Phala!**

### 8. Tổng cung của PHA là bao nhiêu?
1 tỷ.

### 9. Làm thế nào để nhận PHA?
Thiết kế kinh tế của Phala rất độc đáo: 70% PHA (700 triệu) có thể được khai thác, và 9% PHA (90 triệu) sẽ được phân phối cho tất cả mọi người thông qua airdrop!

Cách tham gia khai thác đáng tin cậy:
* Trở thành người khai thác: Cung cấp hỗ trợ TEE và sức mạnh tính toán cho mạng, được gọi là khai thác TEE;
* Tiếp cận mạng lưới: Kết nối sản phẩm với mạng lưới của chúng tôi, quy mô người dùng càng lớn thì càng nhận được nhiều ưu đãi;
* Sử dụng phần mềm được kết nối Phala (với tư cách là người dùng): Sử dụng phần mềm hoặc ứng dụng được kết nối Phala và bạn có thể nhận được ưu đãi chỉ bằng cách mở nó.

Cách tham gia airdrop:

Phala airdrop sẽ được tiến hành theo 3 giai đoạn với các quy định khác nhau. Xin vui lòng lưu ý các tin tức chính thức để biết chi tiết. :)

### 10. Tôi có cần mua máy khai thác để trở thành thợ đào không?
Khai thác có sẵn miễn là bạn có một máy tính với chip Intel thế hệ thứ 6 (hoặc cao hơn)! Cho dù đó là máy tính để bàn hay máy tính xách tay, bạn có thể khai thác mọi lúc và mọi nơi!

Tuy nhiên, hiện tại chỉ hỗ trợ hệ thống Linux (cả windows và mac).

### 11. Tôi có thể tìm hiểu về nền kinh tế mã thông báo của Phala ở đâu?
Vui lòng tham khảo [Tài liệu Kinh tế Phala](https://files.phala.network/phala-token-economics-en.pdf).

### 12. Khi nào thì testnet và mainnet của Phala sẽ sẵn sàng?
* **Testnet:** [nhấn](https://github.com/Phala-community/Wiki-Vietnam/wiki/Phala-Testnet) để kiểm tra 4 giai đoạn của Phala testnet.
* **Mainnet:** Quý 3 năm 2020.

**Khai thác** sẽ có sẵn khi mạng chính được khởi chạy.

### 13. Khi nào Phala lên sàn giao dịch?
Khoảng cuối năm 2020. Chúng tôi sẽ khởi chạy mainnet đầu tiên và sau đó là sàn giao dịch.

### 14. Cơ chế quản trị cộng đồng của Phala là gì?
Chúng tôi đã áp dụng một cơ chế độc đáo kết hợp với 'bỏ phiếu kín' và 'dân chủ lỏng'.

Nếu mối quan hệ được ủy quyền có thể được quan sát bởi toàn bộ mạng, thì việc tổ chức bỏ phiếu kín sẽ là vô ích vì việc tìm ra phương pháp hối lộ thông qua tính toán dữ liệu hoặc khai thác dữ liệu có thể dễ dàng. Đây là lý do tại sao bỏ phiếu dân chủ thường ẩn danh. Tuy nhiên, là một nền tảng hợp đồng thông minh bí mật, Mạng Phala có thể làm cho mỗi cuộc bầu cử có thể xác minh và đáng tin cậy trong thiết kế hệ thống vì các mối quan hệ tin cậy có thể được tính toán một cách bí mật.

Ưu điểm của dân chủ lỏng nằm ở sự dung hòa giữa dân chủ trực tiếp và dân chủ gián tiếp, không chỉ đảm bảo một nền dân chủ thực sự và thuần túy, mà còn làm tăng tỷ lệ cử tri và có thể giải quyết các vấn đề một cách chuyên nghiệp và hợp lý. Tính toán dân chủ lỏng yêu cầu một gói dữ liệu lớn có thể không vừa trong một khối; phí gas cũng có thể đắt. Tuy nhiên, với công nghệ TEE, chúng ta có thể thực hiện dân chủ lỏng với hiệu quả và tính bảo mật.