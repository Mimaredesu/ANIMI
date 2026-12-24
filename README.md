<div align="center">

<img src="docs/brand/animi-logo.svg" alt="ANIMI" width="380">

**Xem anime trên Android, gọn gàng, thuận tiện, dễ nhìn và không quảng cáo.**

[![Tải APK 1.7.2](https://img.shields.io/badge/T%E1%BA%A3i_APK-1.7.2-E8193B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.7.2/ANIMI-1.7.2.apk)
[![Tất cả phiên bản](https://img.shields.io/badge/T%E1%BA%A5t_c%E1%BA%A3_phi%C3%AAn_b%E1%BA%A3n-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases)
[![Mã kiểm tra](https://img.shields.io/badge/M%C3%A3_ki%E1%BB%83m_tra-SHA--256-B5E745?style=for-the-badge&logoColor=1d1d1d)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.7.2/SHA256SUMS.txt)
[![Báo lỗi](https://img.shields.io/badge/B%C3%A1o_l%E1%BB%97i-Issues-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/issues)

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Dung lượng](https://img.shields.io/badge/Dung_l%C6%B0%E1%BB%A3ng-5.68_MB-555555?style=flat-square)
![Phiên bản](https://img.shields.io/badge/Phi%C3%AAn_b%E1%BA%A3n-1.7.2-B5E745?style=flat-square)

</div>

---

## Giới thiệu

ANIMI là ứng dụng Android được thiết kế để tối ưu hóa việc xem anime hoàn toàn miễn phí và không quảng cáo với data được lấy trực tiếp từ AnimeVietSub thông qua máy bạn cũng như bảo đảm khả năng hoạt động độc lập chỉ cần app có kết nối với internet. Với giao diện và trình phát riêng. Mặc định app không nhúng trang web để xem phim và không hiện quảng cáo của website. Ngoại lệ là đường Web: khi bạn chọn, hoặc khi cả DU và HDX đều lỗi ở chế độ Tự động, trang phát của tập được mở ngay dưới trình phát ANIMI, chỉ phần video hiện ra, nút và quảng cáo của trang bị ẩn, trang không được mở tab hay chuyển trang. Riêng máy chủ DU, khi DU đòi kiểm tra trình duyệt, app mở trang player của DU trong một WebView ẩn (không hiển thị, chặn quảng cáo) chỉ để nhận phiên phát.

## Có gì mới ở 1.7.2

- **DU phát lại được:** theo kịp trình phát mới của DU (đổi ngày 18/12). Thêm máy chủ **DU #2**: cùng nguồn với DU nhưng tải qua cổng khác; một cổng hỏng giữa tập thì app tự đổi sang cổng kia.
- **Đường Web tự nối lại:** đang xem mà trang bị đứng thì app tự mở lại và tua về chỗ cũ.
- **Cửa sổ nhỏ (PiP)** vẫn phát khi bạn thoát app; tải offline bấm "Thử lại" thì tải tiếp phần còn thiếu.
- **Biết phim đã đủ tập:** đối chiếu MyAnimeList và AniList để hiện "HOÀN TẤT" kể cả khi web nguồn vẫn ghi "đang chiếu", và báo phim sắp chiếu mùa tới.
- **Fan cứng phim này:** khối mới trong trang phim khi nguồn có dữ liệu.

Chi tiết: [Release notes v1.7.2](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.7.2).

## Có gì mới ở 1.7.1

- **Hỏi nhanh hiểu tâm trạng hơn:** ANIMI đoán tâm trạng của bạn từ các câu trả lời (vui hay buồn, êm hay dồn dập), xếp sau những bộ lệch hẳn tâm trạng và ít hỏi câu ngược với điều bạn vừa nói.
- **Câu hỏi tiếp theo lựa chọn:** chọn tâm trạng hay bối cảnh nào thì có câu hỏi tiếp cho đúng kiểu đó; chọn "Chưa biết nữa" thì ANIMI hỏi hôm nay bạn thế nào (mệt thì gợi bộ êm, buồn thì gợi bộ vui).
- **Thêm nhiều câu hỏi:** chiến tranh, cổ trang Trung Quốc, thần linh, robot, lời nguyền, giáo viên, yêu tinh, thiếu nhi, bách hợp, đam mỹ, phim 3D và hơn thế nữa.

Chi tiết: [Release notes v1.7.1](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.7.1).

## Có gì mới ở 1.7.0

- **Hỏi nhanh (AniSense):** bong bóng mới ở góc dưới bên phải. Trả lời vài câu trắc nghiệm rồi các câu có/không đi sâu dần theo cách bạn trả lời; ANIMI đoán bộ bạn đang muốn và gợi ý thêm tối đa 7 bộ, mỗi series một bộ, bỏ qua phim đã xem.
- **Tìm theo tên khác:** tìm bằng tên tiếng Anh, Nhật hay Hán-Việt mà nguồn không ra, Khám phá hiện hàng "Có phải bạn tìm:" để mở thẳng phim.
- **Lịch dự đoán chắc hơn:** bỏ bản khớp MyAnimeList mâu thuẫn với trang phim, biết phần nào đã chiếu đủ tập; sang mùa mới, phim mùa trước không còn bị tính là "mùa này".
- **Mở app nhanh hơn:** giao diện nạp xong nhanh hơn hẳn khi khởi động lạnh.

Chi tiết: [Release notes v1.7.0](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.7.0).

## Ảnh màn hình

| Trang chủ | Chi tiết phim | Lịch chiếu của phim |
|:---:|:---:|:---:|
| <img src="docs/screenshots/home.jpg" width="240" alt="Trang chủ"> | <img src="docs/screenshots/detail.jpg" width="240" alt="Chi tiết phim"> | <img src="docs/screenshots/detail-schedule.jpg" width="240" alt="Biểu đồ dự đoán trong trang phim"> |

| AniSense · Lịch dự đoán | Khả năng & MyAnimeList | Thông tin & lịch chiếu |
|:---:|:---:|:---:|
| <img src="docs/screenshots/schedule-forecast.jpg" width="240" alt="Lịch dự đoán AniSense"> | <img src="docs/screenshots/forecast-mal.jpg" width="240" alt="Kịch bản và đối chiếu MyAnimeList"> | <img src="docs/screenshots/detail-facts.jpg" width="240" alt="Thông tin phim và lịch chiếu"> |

| Khám phá | Lịch nguồn | Cài đặt |
|:---:|:---:|:---:|
| <img src="docs/screenshots/explore.jpg" width="240" alt="Khám phá"> | <img src="docs/screenshots/schedule-source.jpg" width="240" alt="Lịch nguồn"> | <img src="docs/screenshots/settings.jpg" width="240" alt="Cài đặt"> |

<sub>Chụp trên giả lập Android 15, chưa đăng nhập. Ảnh bìa và tên phim thuộc chủ sở hữu tương ứng.</sub>

## Tính năng chính

| Nhóm | Bạn có thể làm gì |
|---|---|
| **Khám phá** | Tìm kiếm gợi ý khi gõ, dán link phim/tập để mở thẳng, bộ lọc, lịch chiếu, bảng xếp hạng, sắp chiếu, thư viện A–Z, chọn phim ngẫu nhiên |
| **Trình phát** | Phòng xem chung cùng Wi‑Fi, phụ đề từ tệp và chỉnh kiểu phụ đề, máy chủ Tự động tìm DU và HDX cùng lúc, lỗi hay tải chậm thì tự chuyển, cả hai lỗi thì sang đường Web (trang DU/HDX), vẫn chọn tay được DU, DU #2, HDX(ADS) hoặc Web, giữ khung hình khi chuyển tập/lỗi, tua nhanh, giữ để đổi tốc độ, bỏ qua OP/ED, tự chuyển tập, khóa màn hình, Ambient light, PiP, phát lên TV, xem bình luận |
| **Tài khoản** | Đăng nhập tài khoản nguồn, tủ phim, đánh giá, bình luận, thông báo trả lời và nhắc đến |
| **Cộng đồng** | Hồ sơ thành viên, bình luận theo tập, mở thẳng tới bình luận từ thông báo |
| **Lịch chiếu** | Lịch nguồn theo ngày, AniSense đoán giờ tập mới lên, giờ phát sóng tại Nhật, biểu đồ theo giờ |
| **AniSense** | Đề xuất kiểu app xem phim, Hỏi nhanh chọn phim qua vài câu hỏi, nhắc tập đúng giờ, thống kê xem, chẩn đoán sự cố, tất cả chạy ngay trên máy |
| **Dữ liệu** | Danh sách tự tạo chia sẻ bằng link/QR, nhấn giữ để thao tác nhanh, lịch sử, xem tiếp, sao lưu và khôi phục, tiết kiệm dữ liệu 4G/5G, cài đặt và trợ năng |
| **Video ngoài** | Phát video trên máy (MP4, MKV, MOV…, phụ đề rời), từ link Google Drive, Dropbox, archive.org, MP4/HLS/DASH bằng trình phát ANIMI; ảnh thu nhỏ, lưới/danh sách, sắp xếp và xem tiếp |
| **Ngoại tuyến** | Tải tập về, lưu mã hóa và chỉ phát trong app; tự tải tập mới khi có Wi‑Fi và đang sạc, tự dọn tập đã xem khi bạn đồng ý |

## Cài đặt

1. Tải [ANIMI-1.7.2.apk](https://github.com/Mimaredesu/ANIMI/releases/download/v1.7.2/ANIMI-1.7.2.apk) về điện thoại.
2. Mở file và cho phép cài đặt nếu Android hỏi.
3. Nếu đã có bản cũ, cài đè lên để giữ dữ liệu. Bản đã cài cũng có thể cập nhật trong **Cài đặt › Về ANIMI › Cập nhật ANIMI**.

Yêu cầu Android 8 trở lên.

## Công nghệ và dịch vụ bên thứ ba

ANIMI không có máy chủ riêng: mọi yêu cầu đi thẳng từ điện thoại của bạn.

- **Ứng dụng:** Android native (Java), giao diện HTML/CSS/JS riêng đóng gói trong app, trình phát AndroidX Media3 / ExoPlayer, đọc dữ liệu bằng jsoup. AniSense (đề xuất, lịch dự đoán, thống kê, chẩn đoán) tính ngay trên máy; nhật ký lỗi và tệp sao lưu chỉ rời máy khi bạn tự xuất.
- **AnimeVietSub:** danh mục, lịch chiếu, video, bình luận và tài khoản của bạn trên nguồn. Với máy chủ DU, khi cần app tải trang player của DU trong WebView ẩn của Android để nhận phiên phát; trang chỉ được truy cập máy chủ DU và trang kiểm tra của Cloudflare.
- **Đường Web (khi bạn chọn, hoặc khi DU và HDX đều lỗi ở chế độ Tự động):** trang phát của tập trên máy chủ DU hoặc HDX được tải trong WebView dưới trình phát ANIMI. Trang tự tải nội dung của nó như khi mở bằng trình duyệt (có thể gồm quảng cáo, nhưng bị ẩn và không được mở tab hay chuyển trang). App chỉ đọc thời gian, trạng thái và kích thước video để điều khiển, không đọc dữ liệu video và không bấm hộ trong trang.
- **HDX(ADS):** máy chủ video bên thứ ba mà AnimeVietSub liên kết. Ở chế độ Tự động (tìm cùng lúc với DU), khi bạn chọn HDX hoặc khi DU lỗi, app đọc thông tin phát và video MP4 trực tiếp từ nhà cung cấp này, không gửi cookie hay dữ liệu tài khoản.
- **AniList API** (công khai): giờ phát sóng tại Nhật, mã MyAnimeList cho lịch dự đoán, phần tiếp cho "Mùa mới" và kho phim của Hỏi nhanh (đóng gói sẵn trong app, mỗi tuần tải thêm phim mùa này và mùa trước). Chỉ gửi tên/mã anime, không gửi dữ liệu tài khoản.
- **Kitsu, Tenrai** ([tenrai.org](https://tenrai.org), API công khai của bên thứ ba đọc dữ liệu MyAnimeList): bổ sung thông tin phim cho Hỏi nhanh; Tenrai còn cho danh sách phim theo mùa và số tập. Chỉ gửi tên/mã anime và mùa.
- **Bảng âm Hán-Việt** ([hanviet-pinyin-wordlist](https://github.com/ph0ngp/hanviet-pinyin-wordlist), MIT): đóng gói trong app để đọc tên phim Trung Quốc theo âm Hán-Việt; không gọi mạng.
- **MyAnimeList:** mã định danh, đối chiếu mùa/part, trạng thái và số tập, lấy qua AniList và Tenrai; app không gọi MyAnimeList trực tiếp.
- **GitHub Releases:** kiểm tra và tải bản cập nhật trong app.
- **YouTube:** mở trailer bằng ứng dụng YouTube khi bạn chọn.
- **Cloudflare 1.1.1.1 / Google Public DNS:** phân giải tên miền qua HTTPS theo lựa chọn DNS trong Cài đặt. Chỉ gửi tên máy chủ cần phân giải.
- Thư viện mã nguồn mở: AndroidX Media3, AndroidX WebKit, OkHttp, Okio, Kotlin standard library (Apache 2.0), ZXing (Apache 2.0, mã QR), jsoup (MIT), font Be Vietnam Pro (SIL OFL 1.1); phông phụ đề UVN-Van Bold © 2001 Tom Truong. Xem trong app: **Cài đặt › Về ANIMI › Ghi công**.

ANIMI không liên kết hay được xác nhận bởi các dịch vụ trên.

## Giới hạn hiện tại

- Đăng nhập Google chỉ mở website trên trình duyệt, chưa chuyển phiên về app.
- Thông báo nền là kiểm tra định kỳ, không phải đẩy tức thì; nhắc tập AniSense hẹn theo giờ dự đoán nhưng Android vẫn có thể lùi để tiết kiệm pin.
- Máy chủ DU hiện chỉ có một mức chất lượng, nên tiết kiệm dữ liệu không giảm được dung lượng video DU.
- HDX luôn mở bản nét nhất (tới 1080p), nhưng bản chỉ có dạng AV1 thì chưa hỗ trợ; tua tới đoạn HDX chưa ai xem có thể chậm vài giây; tải tập về máy vẫn dùng DU.
- DU phụ thuộc vào trang player của DU chạy được trong WebView của máy (mở tập chậm thêm khoảng 1–3 giây); WebView ẩn dùng DNS/proxy của hệ thống. Nếu DU đổi cách kiểm tra lần nữa, chế độ Tự động chuyển ngay sang HDX (khi cố định DU thì app hỏi).
- Lần mở trình phát đầu tiên chưa có khung hình nên vẫn nền đen khi tải; Khi cố định DU, DU hỏng hẳn mất khoảng 1 phút mới tới thẻ đếm ngược (thẻ gợi ý HDX hiện sau 6–15 giây nạp đệm, theo thời gian DU thường cần trên máy bạn; 10 giây khi chưa đủ dữ liệu).
- Ambient light cần khoảng 10–15 giây đầu mỗi lần mở phim để học vị trí logo; logo chuyển động hoặc watermark gần như trong suốt khó nhận ra.
- Phòng xem chung chỉ chạy trong cùng mạng Wi‑Fi (không qua Internet); mạng có cách ly thiết bị (Wi‑Fi khách, một số router) sẽ không tìm thấy phòng.
- DU #2 dùng chung trang phát và khóa với DU: DU lỗi ở phần đó thì DU #2 cũng lỗi, nó chỉ giúp khi cổng tải video hỏng.
- Phát lên TV là phản chiếu màn hình: điện thoại phải mở, chất lượng phụ thuộc Wi-Fi; chưa có Chromecast trực tiếp.
- Lịch sử chỉ có trên web không kèm mốc thời gian, nên app không biết bạn đã xem hết tập đó chưa.
- Lịch dự đoán là ước tính từ lịch sử đăng tập, không phải lịch chính thức; điểm bạn tự chấm trên website chưa hiện được trong app.
- App phụ thuộc vào website nguồn và server video, nên có thể lỗi khi nguồn thay đổi hoặc chặn kết nối. DNS qua HTTPS chỉ sửa được chặn DNS; khi mạng ngắt kết nối tới nguồn cần mạng khác hoặc WARP/VPN, và qua một số VPN nguồn có thể đòi xác minh trình duyệt mà app không tự vượt.
- Chưa hỗ trợ Encrypted Client Hello (ECH): Android chỉ có tính năng này từ Android 17.

## Kiểm tra file

| File | Kích thước | SHA-256 |
|---|---|---|
| `ANIMI-1.7.2.apk` | 5.956.492 byte | `295531f6eafe7255ce809977f0a5367ef40e9f1eef48ae638607c4d206814214` |

---

<sub>ANIMI là ứng dụng độc lập, không phải sản phẩm chính thức của AnimeVietSub. Nội dung và thương hiệu của bên thứ ba thuộc về chủ sở hữu tương ứng. Tôi cũng đồng thời tuyên bố từ chối mọi trách nhiệm của toàn bộ nội dung liên quan đến quyền sở hữu trí tuệ tại AnimeVietsub.</sub>
