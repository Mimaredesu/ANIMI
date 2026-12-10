<div align="center">

<img src="docs/brand/animi-logo.svg" alt="ANIMI" width="380">

**Xem anime trên Android, gọn gàng, thuận tiện, dễ nhìn và không quảng cáo.**

[![Tải APK 1.6.2](https://img.shields.io/badge/T%E1%BA%A3i_APK-1.6.2-E8193B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.6.2/ANIMI-1.6.2.apk)
[![Tất cả phiên bản](https://img.shields.io/badge/T%E1%BA%A5t_c%E1%BA%A3_phi%C3%AAn_b%E1%BA%A3n-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases)
[![Mã kiểm tra](https://img.shields.io/badge/M%C3%A3_ki%E1%BB%83m_tra-SHA--256-B5E745?style=for-the-badge&logoColor=1d1d1d)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.6.2/SHA256SUMS.txt)
[![Báo lỗi](https://img.shields.io/badge/B%C3%A1o_l%E1%BB%97i-Issues-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/issues)

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Dung lượng](https://img.shields.io/badge/Dung_l%C6%B0%E1%BB%A3ng-5.22_MB-555555?style=flat-square)
![Phiên bản](https://img.shields.io/badge/Phi%C3%AAn_b%E1%BA%A3n-1.6.2-B5E745?style=flat-square)

</div>

---

## Giới thiệu

ANIMI là ứng dụng Android được thiết kế để tối ưu hóa việc xem anime hoàn toàn miễn phí và không quảng cáo với data được lấy trực tiếp từ AnimeVietSub thông qua máy bạn cũng như bảo đảm khả năng hoạt động độc lập chỉ cần app có kết nối với internet. Với giao diện và trình phát riêng. Mặc định app không nhúng trang web để xem phim và không hiện quảng cáo của website. Ngoại lệ là đường Web: chỉ khi bạn chọn, trang phát của tập được mở ngay dưới trình phát ANIMI, chỉ phần video hiện ra, nút và quảng cáo của trang bị ẩn, trang không được mở tab hay chuyển trang. Riêng máy chủ DU, khi DU đòi kiểm tra trình duyệt, app mở trang player của DU trong một WebView ẩn (không hiển thị, chặn quảng cáo) chỉ để nhận phiên phát.

## Có gì mới ở 1.6.2

- **Đường Web khi DU và HDX đều lỗi:** chọn "Web · Trang DU" hoặc "Web · Trang HDX" trong menu Máy chủ, hoặc bấm "Thử đường Web" trên thẻ lỗi. Video của trang phát ngay trong trình phát ANIMI, dùng được đủ chức năng: tua, tốc độ, bỏ qua OP/ED, chọn tập, Ambient Light, xem chung. App không tự chuyển sang Web.
- **Chuyển máy chủ nhanh hơn nhờ bộ học** (dữ liệu chỉ lưu trên máy): ANIMI nhớ mỗi máy chủ thường mất bao lâu để ra hình và gần đây lỗi bao nhiêu lần. Gợi ý chuyển HDX hiện sớm hơn khi DU chậm hơn thường lệ. Khi DU hay lỗi, HDX được chuẩn bị sẵn để chuyển là phát ngay.
- **Chuyển máy chủ êm hơn:** giữ khung hình đang xem cho tới khi video mới chạy, không còn màn đen.
- **Sửa lỗi:** DU với trang phát chỉ cho chạy trong khung nhúng; HDX bản 1080p hỏng tự xuống 720p.

Chi tiết: [Release notes v1.6.2](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.6.2).

## Có gì mới ở 1.6.1

- **Sửa DU báo 403 trên một số mạng có IPv6 (thường là 4G):** khi phiên xác minh của DU bị từ chối, ANIMI thử lại một lần qua loại địa chỉ IP còn lại.

Chi tiết: [Release notes v1.6.1](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.6.1).

## Có gì mới ở 1.6.0

- **Nhấn giữ để làm nhanh:** giữ thẻ phim để xem thông tin, xem tiếp, lưu vào tủ phim, thêm vào danh sách, chia sẻ hay sao chép tên; giữ nút tập để phát, tải hoặc sao chép link; giữ video trong máy để đổi tên, đánh dấu đã xem; giữ bình luận để sao chép hoặc trả lời.
- **Video trong máy và Google Drive:** tên gọn "Tập NN · tên phim", ảnh thu nhỏ, xem dạng lưới hoặc danh sách, sắp xếp theo tập/tên/dung lượng/ngày, nhớ tập đang xem và nút "Xem tiếp".
- **Thể loại:** nút ⓘ cạnh "Thể loại" trong ☰ mở trang giải thích 48 thể loại.
- **Phòng xem chung** chuyển vào ☰ Khám phá anime; khung tải trang khớp đúng chỗ nội dung, các nút căn giữa lại.
- **Đã gỡ:** ảnh xem trước khi tua, máy chủ Jellyfin/WebDAV, nhập/xuất danh sách AniList và MyAnimeList. Lịch dự đoán vẫn đối chiếu MyAnimeList như cũ.

Chi tiết: [Release notes v1.6.0](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.6.0).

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
| **Trình phát** | Phòng xem chung cùng Wi‑Fi, phụ đề từ tệp và chỉnh kiểu phụ đề, chọn máy chủ DU hoặc HDX(ADS) hoặc đường Web (trang DU/HDX), DU lỗi thì hỏi rồi chuyển HDX, DU chậm thì gợi ý theo thời gian đã học, giữ khung hình khi chuyển tập/lỗi, tua nhanh, giữ để đổi tốc độ, bỏ qua OP/ED, tự chuyển tập, khóa màn hình, Ambient light, PiP, phát lên TV, xem bình luận |
| **Tài khoản** | Đăng nhập tài khoản nguồn, tủ phim, đánh giá, bình luận, thông báo trả lời và nhắc đến |
| **Cộng đồng** | Hồ sơ thành viên, bình luận theo tập, mở thẳng tới bình luận từ thông báo |
| **Lịch chiếu** | Lịch nguồn theo ngày, AniSense đoán giờ tập mới lên, giờ phát sóng tại Nhật, biểu đồ theo giờ |
| **AniSense** | Đề xuất kiểu app xem phim, nhắc tập đúng giờ, thống kê xem, chẩn đoán sự cố, tất cả chạy ngay trên máy |
| **Dữ liệu** | Danh sách tự tạo chia sẻ bằng link/QR, nhấn giữ để thao tác nhanh, lịch sử, xem tiếp, sao lưu và khôi phục, tiết kiệm dữ liệu 4G/5G, cài đặt và trợ năng |
| **Video ngoài** | Phát video trên máy (MP4, MKV, MOV…, phụ đề rời), từ link Google Drive, Dropbox, archive.org, MP4/HLS/DASH bằng trình phát ANIMI; ảnh thu nhỏ, lưới/danh sách, sắp xếp và xem tiếp |
| **Ngoại tuyến** | Tải tập về, lưu mã hóa và chỉ phát trong app; tự tải tập mới khi có Wi‑Fi và đang sạc, tự dọn tập đã xem khi bạn đồng ý |

## Cài đặt

1. Tải [ANIMI-1.6.2.apk](https://github.com/Mimaredesu/ANIMI/releases/download/v1.6.2/ANIMI-1.6.2.apk) về điện thoại.
2. Mở file và cho phép cài đặt nếu Android hỏi.
3. Nếu đã có bản cũ, cài đè lên để giữ dữ liệu. Bản đã cài cũng có thể cập nhật trong **Cài đặt › Về ANIMI › Cập nhật ANIMI**.

Yêu cầu Android 8 trở lên.

## Công nghệ và dịch vụ bên thứ ba

ANIMI không có máy chủ riêng: mọi yêu cầu đi thẳng từ điện thoại của bạn.

- **Ứng dụng:** Android native (Java), giao diện HTML/CSS/JS riêng đóng gói trong app, trình phát AndroidX Media3 / ExoPlayer, đọc dữ liệu bằng jsoup. AniSense (đề xuất, lịch dự đoán, thống kê, chẩn đoán) tính ngay trên máy; nhật ký lỗi và tệp sao lưu chỉ rời máy khi bạn tự xuất.
- **AnimeVietSub:** danh mục, lịch chiếu, video, bình luận và tài khoản của bạn trên nguồn. Với máy chủ DU, khi cần app tải trang player của DU trong WebView ẩn của Android để nhận phiên phát; trang chỉ được truy cập máy chủ DU và trang kiểm tra của Cloudflare.
- **Đường Web (chỉ khi bạn chọn):** trang phát của tập trên máy chủ DU hoặc HDX được tải trong WebView dưới trình phát ANIMI. Trang tự tải nội dung của nó như khi mở bằng trình duyệt (có thể gồm quảng cáo, nhưng bị ẩn và không được mở tab hay chuyển trang). App chỉ đọc thời gian, trạng thái và kích thước video để điều khiển, không đọc dữ liệu video và không bấm hộ trong trang.
- **HDX(ADS):** máy chủ video bên thứ ba mà AnimeVietSub liên kết. Khi bạn chọn HDX hoặc DU lỗi, app đọc thông tin phát và video MP4 trực tiếp từ nhà cung cấp này, không gửi cookie hay dữ liệu tài khoản.
- **AniList API** (công khai): giờ phát sóng tại Nhật, mã MyAnimeList cho lịch dự đoán và phần tiếp cho "Mùa mới". Chỉ gửi tên/mã anime, không gửi dữ liệu tài khoản.
- **MyAnimeList:** mã định danh và đối chiếu mùa/part, lấy qua AniList; app không gọi MyAnimeList trực tiếp.
- **GitHub Releases:** kiểm tra và tải bản cập nhật trong app.
- **YouTube:** mở trailer bằng ứng dụng YouTube khi bạn chọn.
- **Cloudflare 1.1.1.1 / Google Public DNS:** phân giải tên miền qua HTTPS theo lựa chọn DNS trong Cài đặt. Chỉ gửi tên máy chủ cần phân giải.
- Thư viện mã nguồn mở: AndroidX Media3, AndroidX WebKit, OkHttp, Okio, Kotlin standard library (Apache 2.0), ZXing (Apache 2.0, mã QR), jsoup (MIT), font Be Vietnam Pro (SIL OFL 1.1); phông phụ đề UVN-Van Bold © 2001 Tom Truong. Xem trong app: **Cài đặt › Về ANIMI › Ghi công**.

ANIMI không liên kết hay được xác nhận bởi các dịch vụ trên.

## Giới hạn hiện tại

- Đăng nhập Google chỉ mở website trên trình duyệt, chưa chuyển phiên về app.
- Thông báo nền là kiểm tra định kỳ, không phải đẩy tức thì; nhắc tập AniSense hẹn theo giờ dự đoán nhưng Android vẫn có thể lùi để tiết kiệm pin.
- Máy chủ DU hiện chỉ có một mức chất lượng, nên tiết kiệm dữ liệu không giảm được dung lượng video DU.
- HDX chưa hỗ trợ bản 1080p (dùng AV1); tua tới đoạn HDX chưa ai xem có thể chậm vài giây; tải tập về máy vẫn dùng DU.
- DU phụ thuộc vào trang player của DU chạy được trong WebView của máy (mở tập chậm thêm khoảng 1–3 giây); WebView ẩn dùng DNS/proxy của hệ thống. Nếu DU đổi cách kiểm tra lần nữa, app hỏi chuyển sang HDX.
- Lần mở trình phát đầu tiên chưa có khung hình nên vẫn nền đen khi tải; DU hỏng hẳn mất khoảng 1 phút mới tới thẻ đếm ngược (thẻ gợi ý HDX hiện sau 6–15 giây nạp đệm, theo thời gian DU thường cần trên máy bạn; 10 giây khi chưa đủ dữ liệu).
- Ambient light cần khoảng 10–15 giây đầu mỗi lần mở phim để học vị trí logo; logo chuyển động hoặc watermark gần như trong suốt khó nhận ra.
- Phòng xem chung chỉ chạy trong cùng mạng Wi‑Fi (không qua Internet); mạng có cách ly thiết bị (Wi‑Fi khách, một số router) sẽ không tìm thấy phòng.
- Tải offline từ DU: "Thử lại" một tập tải dở sẽ tải lại từ đầu, vì mỗi phiên DU đổi địa chỉ.
- Phát lên TV là phản chiếu màn hình: điện thoại phải mở, chất lượng phụ thuộc Wi-Fi; chưa có Chromecast trực tiếp.
- Lịch sử chỉ có trên web không kèm mốc thời gian, nên app không biết bạn đã xem hết tập đó chưa.
- Lịch dự đoán là ước tính từ lịch sử đăng tập, không phải lịch chính thức; điểm bạn tự chấm trên website chưa hiện được trong app.
- App phụ thuộc vào website nguồn và server video, nên có thể lỗi khi nguồn thay đổi hoặc chặn kết nối. DNS qua HTTPS chỉ sửa được chặn DNS; khi mạng ngắt kết nối tới nguồn cần mạng khác hoặc WARP/VPN, và qua một số VPN nguồn có thể đòi xác minh trình duyệt mà app không tự vượt.
- Chưa hỗ trợ Encrypted Client Hello (ECH): Android chỉ có tính năng này từ Android 17.

## Kiểm tra file

| File | Kích thước | SHA-256 |
|---|---|---|
| `ANIMI-1.6.2.apk` | 5.484.827 byte | `58d4a70724761cf706ad7f6220a0cc4197ec7c759a8cdf1b48da0d75d2a802c7` |

---

<sub>ANIMI là ứng dụng độc lập, không phải sản phẩm chính thức của AnimeVietSub. Nội dung và thương hiệu của bên thứ ba thuộc về chủ sở hữu tương ứng. Tôi cũng đồng thời tuyên bố từ chối mọi trách nhiệm của toàn bộ nội dung liên quan đến quyền sở hữu trí tuệ tại AnimeVietsub.</sub>
