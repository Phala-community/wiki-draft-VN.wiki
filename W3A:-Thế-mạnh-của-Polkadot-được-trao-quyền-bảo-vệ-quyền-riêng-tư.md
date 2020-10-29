Web3 Analytics là một giải pháp thay thế Google Analytics phi tập trung nhằm cung cấp cho người dùng toàn quyền kiểm soát dữ liệu của họ. Nó cung cấp phép đo hiệu suất web, thống kê tùy chỉnh và bảng điều khiển trực quan hóa dữ liệu. Với sức mạnh của TEE, dữ liệu cá nhân của người dùng được giữ bí mật và chỉ có thể được sử dụng theo cách đã được phê duyệt. Do đó, người dùng thực sự có được quyền kiểm soát 100% dữ liệu của họ.

Dùng thử bản demo: https://w3a.phala.network/

## W3A muốn giải quyết vấn đề gì?
Mặc dù ngày càng có nhiều nhà phát triển và nhà thiết kế sản phẩm tham gia vào thế giới Web3.0 trong những năm gần đây, hầu hết họ đều phớt lờ rằng họ vẫn đang sử dụng cơ sở hạ tầng tập trung - các công cụ phân tích dữ liệu - để xây dựng ứng dụng và web. Mỗi phút, những người xây dựng dự án đang tự cho mình là một phần lý do dẫn đến các sự kiện vi phạm dữ liệu, vì họ phải thu thập dữ liệu người dùng có chủ đích hoặc ngoài ý muốn để cải tiến sản phẩm.

Trong bài báo, [_**Mất mát của kinh doanh: chi phí lớn nhất của một vụ vi phạm dữ liệu**_](https://www.pandasecurity.com/mediacenter/security/cost-of-a-data-breach/), được viết vào ngày 14 tháng 8 năm 2019, có đề cập đến chi phí trung bình mà một công ty phải trả là 3,92 triệu đô la khi một vụ vi phạm dữ liệu xảy ra. Tất cả các chủ sở hữu dữ liệu đều phải chia sẻ một thành tích to lớn như vậy, nhưng hầu như không phải vậy.

## W3A: Hộp đen phân tích dữ liệu
Web3 Analytics là một giải pháp thay thế Google Analytics phi tập trung nhằm cung cấp cho người dùng toàn quyền kiểm soát dữ liệu của họ. Nó cung cấp phép đo hiệu suất web, thống kê tùy chỉnh và bảng điều khiển trực quan hóa dữ liệu, với chi phí chỉ tích hợp 10 dòng mã. Được trao quyền bởi mạng TEE, hợp đồng thông minh bí mật Phala chạy tính toán phân tích dữ liệu trong các nút TEE và chỉ xuất kết quả cho các bên được ủy quyền, tách biệt và song song.

Trong Web3 Analytics, dữ liệu người dùng được mã hóa end-to-end giữa trình duyệt người dùng và phụ trợ (một hợp đồng bí mật) và dữ liệu được mã hóa sẽ được lưu trữ trong một mạng lưu trữ phi tập trung. Khóa mã hóa chỉ có chủ sở hữu và hợp đồng thông minh mới có thể truy cập được, cho phép người dùng rút hoặc xóa dữ liệu người dùng của họ bất cứ khi nào hoặc bất cứ nơi nào họ muốn.

Theo thiết kế, dữ liệu cá nhân thô chỉ được đọc và xử lý bởi hợp đồng thông minh và sẽ không được xuất ra từ TEE mà không có sự cho phép của chủ sở hữu. Đồng thời, kết quả phân tích sẽ được hiển thị trên bảng điều khiển của cả khách hàng người dùng và khách hàng nhà phát triển, giúp đạt được “phân tích mà không rò rỉ bất kỳ dữ liệu thô nào”.

Sau khi thỏa thuận cho thuê dữ liệu đã được thực hiện, số tiền của thỏa thuận sẽ được ghi lại trên blockchain. Và lợi nhuận sẽ được phân phối minh bạch cho chủ sở hữu dữ liệu.

Các tính chất của Web3 Analytics:
* Đo lường và thống kê sự kiện tự động và tùy chỉnh cho ứng dụng Web và thiết bị di động
* Trực quan hóa dữ liệu trên trang tổng quan dành cho nhà phát triển
* Quản lý dữ liệu phi tập trung: Người dùng có 100% quyền kiểm soát đối với dữ liệu được thu thập và quyền truy cập của nó trên bảng điều khiển dữ liệu cá nhân
* Plaza dữ liệu: Một thị trường cho thuê dữ liệu

## Plaza dữ liệu
[Plaza dữ liệu](https://github.com/Phala-Network/phala-polka-apps) là một tính năng mới do W3A cung cấp, nơi bạn có thể “thuê” dữ liệu: bằng cách trả một số tiền PHA nhất định, bạn có quyền phân tích dữ liệu của ai đó cho một trường hợp sử dụng cụ thể. Dữ liệu có thể được phân tích bằng thuật toán của bạn.

4 bước:
* Người tiêu dùng dữ liệu trước tiên cần viết một hợp đồng thông minh (thuật toán) và giải thích dữ liệu họ cần và nó dùng để làm gì, dữ liệu này sẽ được dịch đến các nhà cung cấp dữ liệu theo cách thân thiện với người dùng;
* Các nhà cung cấp dữ liệu cho phép truy cập vào dữ liệu của họ;
* Yêu cầu truy cập dữ liệu được cấp phép sẽ được xử lý bởi W3A trong các vùng phủ TEE.
* W3A xuất kết quả cho người tiêu dùng dữ liệu và các nhà cung cấp dữ liệu sẽ nhận được kết quả của họ cùng một lúc.

## Lộ trình phát triển
Phala đã và đang phát triển W3A từ quý 1 năm 2020. Trong những tuần qua, chúng tôi đã làm việc với các chức năng chính như:
* SDK mã hóa dữ liệu an toàn
* Hợp đồng thông minh phân tích dữ liệu bảo vệ quyền riêng tư
* Kho dữ liệu cá nhân  
... và việc triển khai nhanh hơn hàng triệu lần so với sMPC.

Trong 3 tháng tới, cả máy khách người dùng và máy khách nhà phát triển sẽ sẵn sàng để thử nghiệm công khai. Các nhà phát triển tích hợp W3A cũng sẽ nhận được một lượng PHA LỚN như phần thưởng của việc hỗ trợ các công nghệ bảo vệ quyền riêng tư.

## Cùng nhau xây dựng Web3
[Mạng Phala](https://github.com/Phala-Network/phala-blockchain) là một mạng hợp đồng thông minh bí mật có thể tương tác xuyên chuỗi dành cho các ứng dụng và dịch vụ phi tập trung bảo vệ quyền riêng tư. Phala chỉ mất một tháng để nhận được [Khoản tài trợ Web3 Foundation](https://github.com/w3f/General-Grants-Program) đầu tiên của chúng tôi vào tháng 6 năm 2019 - [pLIBRA](https://github.com/Phala-Network/phala-blockchain). Phala cũng là một trong những thành viên đầu tiên của [Chương trình Substrate Builders](https://www.substrate.io/builders-program/). Chúng tôi xây dựng mạng của mình trên Substrate vì:
* Substrate cung cấp các phần chung mà hầu hết mọi blockchain đều cần như mạng, đồng thuận có thể định cấu hình, lưu trữ, mempool, v.v. Do đó, chúng tôi có thể tập trung nhiều hơn vào bản thân Phala, tầm nhìn của chúng tôi và hệ sinh thái thay vì mắc kẹt trong quá trình phát triển phức tạp từ đầu.
* Là một mạng hợp đồng bí mật, chúng tôi không muốn giới hạn ranh giới chỉ với blockchain của mình mà còn mang lại lợi ích cho toàn bộ hệ sinh thái Web3. XCMP, SPREE và cơ sở hạ tầng có khả năng tương tác khác trên Polkadot làm cho nó trở nên khả thi. Đương nhiên, chúng tôi tin rằng Polkadot là phù hợp nhất.

Kể từ ngày chúng tôi đăng ký tài trợ W3A, Phala đã nhận được hỗ trợ cả về kỹ thuật và sự kiện từ [Web3 Foundation](https://web3.foundation/) và [Parity](https://parity.io/).

Ví dụ: một trong những phần cốt lõi trong Phala Network là thiết lập sự tin cậy giữa blockchain và pRuntime trong TEE. Do đó, pRuntime cần phải xác thực các khối và thông điệp bắt nguồn từ blockchain trong TEE, có nghĩa là chúng ta cần xây dựng một ứng dụng xác thực ánh sáng Substrate trong TEE.

Không giống như các blockchain đơn giản như Bitcoin, việc xác thực các khối bằng thuật toán đồng thuận nâng cao của Substrate, Grandpa over Babe, là một thử thách khó khăn hơn. Chính các kỹ sư từ Chương trình Substrate Builder đã cung cấp cho chúng tôi sự trợ giúp đắc lực: các mẫu mã và một vài phiên xử lý mã ngay từ đầu. Nếu không có sự hỗ trợ từ Parity và W3F, chúng tôi không thể tưởng tượng nó có thể được xây dựng chỉ trong vòng ba tuần.

Trong tương lai gần, Phala sẽ hoạt động với tư cách là một trong những phân nhánh của Polkadot và cơ sở hạ tầng bảo mật của blockchain để cung cấp dịch vụ bảo vệ dữ liệu với hiệu suất tính toán song song cấp hợp đồng.