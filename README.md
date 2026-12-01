<div align="center">

<img src="docs/brand/animi-logo.svg" alt="ANIMI" width="380">

**Xem anime trên Android, gọn gàng, thuận tiện, dễ nhìn và không quảng cáo.**

[![Tải APK 1.3.3](https://img.shields.io/badge/T%E1%BA%A3i_APK-1.3.3-E8193B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.3.3/ANIMI-1.3.3.apk)
[![Tất cả phiên bản](https://img.shields.io/badge/T%E1%BA%A5t_c%E1%BA%A3_phi%C3%AAn_b%E1%BA%A3n-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/releases)
[![Mã kiểm tra](https://img.shields.io/badge/M%C3%A3_ki%E1%BB%83m_tra-SHA--256-B5E745?style=for-the-badge&logoColor=1d1d1d)](https://github.com/Mimaredesu/ANIMI/releases/download/v1.3.3/SHA256SUMS.txt)
[![Báo lỗi](https://img.shields.io/badge/B%C3%A1o_l%E1%BB%97i-Issues-262626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Mimaredesu/ANIMI/issues)

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Dung lượng](https://img.shields.io/badge/Dung_l%C6%B0%E1%BB%A3ng-4.88_MB-555555?style=flat-square)
![Phiên bản](https://img.shields.io/badge/Phi%C3%AAn_b%E1%BA%A3n-1.3.3-B5E745?style=flat-square)

</div>

---

## Giới thiệu

ANIMI là ứng dụng Android được thiết kế để tối ưu hóa việc xem anime hoàn toàn miễn phí và không quảng cáo với data được lấy trực tiếp từ AnimeVietSub thông qua máy bạn cũng như bảo đảm khả năng hoạt động độc lập chỉ cần app có kết nối với internet. Với giao diện và trình phát riêng. App không nhúng trang web để xem phim và cũng như không chạy quảng cáo của website; riêng máy chủ DU, khi DU đòi kiểm tra trình duyệt, app mở trang player của DU trong một WebView ẩn (không hiển thị, chặn quảng cáo) chỉ để nhận phiên phát.

## Có gì mới ở 1.3.3

- **DU xem lại được:** DU bắt đầu chặn kết nối không đến từ trình duyệt; ANIMI nhận phiên phát qua một WebView ẩn (không hiển thị, chặn quảng cáo) rồi vẫn phát bằng trình phát riêng.
- **Tự xử lý sự cố máy chủ:** đường thường → phiên từ WebView ẩn → hỏi chuyển HDX; DU trở lại bình thường thì app tự dùng lại đường thường.
- **Xóa được thông báo AniSense**, hộp "Xóa tin anime" hiển thị đúng.
- **Giao diện gọn hơn:** ảnh đang tải có hiệu ứng, bỏ viền trái sáng, trang phim có dòng thông tin kèm icon, bình luận (cả trong trình phát) giống website hơn, bấm avatar xem hồ sơ.

Chi tiết và phạm vi kiểm thử: [Release notes v1.3.3](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.3.3).

## Có gì mới ở 1.3.2

- **Giảm ám màu logo, watermark hoạt động thật:** Ambient light tự nhận ra logo/watermark từ chính video (ở vị trí, kích thước, màu nào cũng được) và bỏ chúng khi tính màu viền, nên không ám màu kể cả khi Độ mờ 0%.
- **Hết rung ở độ trễ 0 ms:** chuyển cảnh theo gần như ngay, dao động nhỏ được làm mượt.

Chi tiết và phạm vi kiểm thử: [Release notes v1.3.2](https://github.com/Mimaredesu/ANIMI/releases/tag/v1.3.2).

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
| **Trình phát** | Chọn máy chủ DU hoặc HDX(ADS), DU lỗi thì hỏi rồi chuyển HDX, DU chậm thì gợi ý, giữ khung hình khi chuyển tập/lỗi, tua nhanh, giữ để đổi tốc độ, bỏ qua OP/ED, tự chuyển tập, khóa màn hình, Ambient light, PiP, phát lên TV, xem bình luận |
| **Tài khoản** | Đăng nhập tài khoản nguồn, tủ phim, đánh giá, bình luận, thông báo trả lời và nhắc đến |
| **Cộng đồng** | Hồ sơ thành viên, bình luận theo tập, mở thẳng tới bình luận từ thông báo |
| **Lịch chiếu** | Lịch nguồn theo ngày, AniSense đoán giờ tập mới lên, giờ phát sóng tại Nhật, biểu đồ theo giờ |
| **AniSense** | Đề xuất kiểu app xem phim, nhắc tập đúng giờ, thống kê xem, chẩn đoán sự cố, tất cả chạy ngay trên máy |
| **Dữ liệu** | Lịch sử, xem tiếp, sao lưu và khôi phục, tiết kiệm dữ liệu 4G/5G, cài đặt và trợ năng |
| **Ngoại tuyến** | Tải tập về, lưu mã hóa và chỉ phát trong app |

## Cài đặt

1. Tải [ANIMI-1.3.3.apk](https://github.com/Mimaredesu/ANIMI/releases/download/v1.3.3/ANIMI-1.3.3.apk) về điện thoại.
2. Mở file và cho phép cài đặt nếu Android hỏi.
3. Nếu đã có bản cũ, cài đè lên để giữ dữ liệu. Bản đã cài cũng có thể cập nhật trong **Cài đặt › Về ANIMI › Cập nhật ANIMI**.

Yêu cầu Android 8 trở lên.

## Công nghệ và dịch vụ bên thứ ba

ANIMI không có máy chủ riêng: mọi yêu cầu đi thẳng từ điện thoại của bạn.

- **Ứng dụng:** Android native (Java), giao diện HTML/CSS/JS riêng đóng gói trong app, trình phát AndroidX Media3 / ExoPlayer, đọc dữ liệu bằng jsoup. AniSense (đề xuất, lịch dự đoán, thống kê, chẩn đoán) tính ngay trên máy; nhật ký lỗi và tệp sao lưu chỉ rời máy khi bạn tự xuất.
- **AnimeVietSub:** danh mục, lịch chiếu, video, bình luận và tài khoản của bạn trên nguồn. Với máy chủ DU, khi cần app tải trang player của DU trong WebView ẩn của Android để nhận phiên phát; trang chỉ được truy cập máy chủ DU và trang kiểm tra của Cloudflare.
- **HDX(ADS):** máy chủ video bên thứ ba mà AnimeVietSub liên kết. Khi bạn chọn HDX hoặc DU lỗi, app đọc thông tin phát và video MP4 trực tiếp từ nhà cung cấp này, không gửi cookie hay dữ liệu tài khoản.
- **AniList API** (công khai): giờ phát sóng tại Nhật và mã MyAnimeList cho lịch dự đoán. Chỉ gửi tên/mã anime, không gửi dữ liệu tài khoản.
- **MyAnimeList:** mã định danh và đối chiếu mùa/part, lấy qua AniList.
- **GitHub Releases:** kiểm tra và tải bản cập nhật trong app.
- **YouTube:** mở trailer bằng ứng dụng YouTube khi bạn chọn.
- **Cloudflare 1.1.1.1 / Google Public DNS:** phân giải tên miền qua HTTPS theo lựa chọn DNS trong Cài đặt. Chỉ gửi tên máy chủ cần phân giải.
- Thư viện mã nguồn mở: AndroidX Media3, AndroidX WebKit, OkHttp, Okio, Kotlin standard library (Apache 2.0), jsoup (MIT), font Be Vietnam Pro (SIL OFL 1.1). Xem trong app: **Cài đặt › Về ANIMI › Ghi công**.

ANIMI không liên kết hay được xác nhận bởi các dịch vụ trên.

## Giới hạn hiện tại

- Đăng nhập Google chỉ mở website trên trình duyệt, chưa chuyển phiên về app.
- Thông báo nền là kiểm tra định kỳ, không phải đẩy tức thì; nhắc tập AniSense hẹn theo giờ dự đoán nhưng Android vẫn có thể lùi để tiết kiệm pin.
- Máy chủ DU hiện chỉ có một mức chất lượng, nên tiết kiệm dữ liệu không giảm được dung lượng video DU.
- HDX chưa hỗ trợ bản 1080p (dùng AV1); tua tới đoạn HDX chưa ai xem có thể chậm vài giây; tải tập về máy vẫn dùng DU.
- DU phụ thuộc vào trang player của DU chạy được trong WebView của máy (mở tập chậm thêm khoảng 1–3 giây); WebView ẩn dùng DNS/proxy của hệ thống. Nếu DU đổi cách kiểm tra lần nữa, app hỏi chuyển sang HDX.
- Lần mở trình phát đầu tiên chưa có khung hình nên vẫn nền đen khi tải; DU hỏng hẳn mất khoảng 1 phút mới tới thẻ đếm ngược (thẻ gợi ý HDX hiện sau 10 giây nạp đệm).
- Ambient light cần khoảng 10–15 giây đầu mỗi lần mở phim để học vị trí logo; logo chuyển động hoặc watermark gần như trong suốt khó nhận ra.
- Phát lên TV là phản chiếu màn hình: điện thoại phải mở, chất lượng phụ thuộc Wi-Fi; chưa có Chromecast trực tiếp.
- Lịch sử chỉ có trên web không kèm mốc thời gian, nên app không biết bạn đã xem hết tập đó chưa.
- Lịch dự đoán là ước tính từ lịch sử đăng tập, không phải lịch chính thức; điểm bạn tự chấm trên website chưa hiện được trong app.
- App phụ thuộc vào website nguồn và server video, nên có thể lỗi khi nguồn thay đổi hoặc chặn kết nối. DNS qua HTTPS chỉ sửa được chặn DNS; khi mạng ngắt kết nối tới nguồn cần mạng khác hoặc WARP/VPN, và qua một số VPN nguồn có thể đòi xác minh trình duyệt mà app không tự vượt.
- Chưa hỗ trợ Encrypted Client Hello (ECH): Android chỉ có tính năng này từ Android 17.

## Kiểm tra file

| File | Kích thước | SHA-256 |
|---|---|---|
| `ANIMI-1.3.3.apk` | 5.118.250 byte | `9ba2921d7035b92851759a6c980e4f27bb8a90ed011e65361c7ea6e4202fede2` |

---

<sub>ANIMI là ứng dụng độc lập, không phải sản phẩm chính thức của AnimeVietSub. Nội dung và thương hiệu của bên thứ ba thuộc về chủ sở hữu tương ứng. Tôi cũng đồng thời tuyên bố từ chối mọi trách nhiệm của toàn bộ nội dung liên quan đến quyền sở hữu trí tuệ tại AnimeVietsub.</sub>
