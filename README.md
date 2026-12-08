# NANO Launcher

Một chỗ để cài, cập nhật và gỡ các app của NANO Dev, và mở các game của NANO Dev, trên Windows và macOS. Không phải vào từng trang GitHub Releases để tải bộ cài nữa: launcher tự tìm bản mới, kiểm SHA-256 rồi cài im lặng.

Repo này chỉ chứa bộ cài và ghi chú phát hành. Mã nguồn để ở repo riêng.

![Thư viện app và game](screenshots/library.png)

## Tải về

Vào trang [Releases](https://github.com/congluuit/NANOLauncher-releases/releases/latest) và chọn file theo máy:

| Hệ điều hành | File |
| --- | --- |
| Windows 10/11 64-bit | `NANOLauncher-x.y.z-x64-setup.exe` |
| macOS 11 trở lên, chip Apple hoặc Intel | `NANOLauncher-x.y.z-macos-universal.dmg` |

Release nào chưa có file `.dmg` nghĩa là phiên bản đó chưa có bản macOS.

Windows: bộ cài cài theo người dùng, không hỏi quyền admin. SmartScreen có thể báo "ứng dụng không rõ nhà phát hành" vì bộ cài chưa có chứng chỉ ký mã. Bấm More info rồi Run anyway.

macOS: app chưa được Apple notarize nên lần đầu mở sẽ bị chặn. Kéo app vào Applications, chuột phải vào app, chọn Open rồi Open lần nữa. Hoặc chạy lệnh:

```sh
xattr -dr com.apple.quarantine "/Applications/NANO Launcher.app"
```

## Launcher làm được gì

- Chia thư viện thành Apps và Games, có ô tìm theo tên hoặc tag. Mục "Trên máy này" lọc ra app đã cài và app có bản mới.
- Cài app chỉ một lần bấm. Launcher lấy release mới nhất trên GitHub, chọn đúng file cho máy (Windows x64, macOS universal), tải về, so SHA-256 với checksum GitHub công bố, rồi chạy bộ cài ở chế độ im lặng. Hỗ trợ bộ cài NSIS, Inno Setup, MSI và DMG.
- Biết app nào đã cài và đang ở bản nào (đọc registry trên Windows, đọc `Info.plist` trên macOS). Có bản mới thì nút trên thẻ đổi thành Cập nhật. App đang chạy thì launcher không cập nhật, báo bạn đóng app trước.
- Game web mở thẳng trên trình duyệt. Game Android mở trang Google Play hoặc trang tải APK.
- Panel chi tiết có mô tả, liên kết, dung lượng file và ghi chú của bản phát hành.

![Panel chi tiết của một app](screenshots/detail.png)

### Gỡ sạch

Gỡ cài đặt xong, app thường để lại thư mục cài, config, cache, log, dữ liệu WebView hay khóa registry. Khi gỡ qua launcher, bạn chọn "Xóa sạch dữ liệu app để lại": launcher chạy trình gỡ của app, chờ nó xong, rồi xóa nốt những thứ còn sót. Trước khi xóa, hộp xác nhận liệt kê từng mục kèm dung lượng.

![Hộp xác nhận gỡ và xóa sạch](screenshots/uninstall.png)

App đã gỡ từ trước mà còn dữ liệu thì panel chi tiết có mục "Dọn dữ liệu" để xóa riêng phần đó.

Launcher chỉ xóa những đường dẫn đã khai báo cho từng app, và chỉ bên trong các thư mục dữ liệu ứng dụng (`%APPDATA%`, `%LOCALAPPDATA%`, `%PROGRAMDATA%`, Program Files, `~/Library`). Nó không bao giờ xóa chính các thư mục đó hay thư mục dùng chung ngay bên dưới. Registry chỉ đụng tới `HKCU\Software\<tên app>`.

Những thứ launcher chưa dọn: mật khẩu lưu trong Windows Credential Manager hoặc macOS Keychain, rule firewall và driver mà app đã cài. Các mục này cần quyền admin hoặc cần chính app tự gỡ.

## Tự cập nhật

Mỗi lần mở, launcher hỏi repo này xem có bản mới không. Có bản mới thì chân thanh bên trái hiện nút "Cập nhật launcher vX.Y.Z". Bấm vào, launcher tải bộ cài, kiểm SHA-256 (file không kiểm được thì dừng, không cài), chạy bộ cài im lặng rồi tự mở lại bản mới. Trên macOS, launcher chép bản mới vào Applications rồi mở lại.

Muốn kiểm tra bằng tay thì vào Cài đặt, mục Launcher, bấm "Kiểm tra bản launcher mới". Tắt "Kiểm tra bản mới khi mở launcher" trong Cài đặt nếu không muốn launcher tự gọi GitHub lúc mở.

Danh sách app và game nằm ở thư mục `catalog/` của repo này. Từ v0.1.3, launcher tải danh sách mới mỗi lần mở, nên app hay game mới hiện ra mà không cần cập nhật launcher. Danh sách có chữ ký số: launcher chỉ nhận bản do NANO Dev ký, icon cũng được kiểm SHA-256, nên không ai sửa được danh sách để trỏ tới bộ cài lạ.

## Đang có trong launcher

### Apps

| App | Việc làm được |
| --- | --- |
| [NANO Cast](https://github.com/congluuit/NANOCast) | Chiếu màn hình hoặc một cửa sổ lên TV cùng mạng Wi-Fi/LAN, gần như không trễ. |
| [NANO Multiple Git GUI](https://github.com/congluuit/NANOMultipleGitGUI) | App Git cho người ôm nhiều tài khoản. Mỗi repo nhớ đúng danh tính commit, SSH key và credential. |
| [NANO FreeDisk](https://github.com/congluuit/NANOFreeDisk) | Soi ổ đĩa xem dung lượng đi đâu, tìm file rác và file trùng, chỉ dọn thứ an toàn. |
| [NANO Printer Tool](https://github.com/congluuit/NNPrinterTool) | Quản lý máy in USB lẫn máy in mạng, xem trước rồi in Word, Excel, PowerPoint, PDF hay ảnh. |
| [NANO System76 Fan](https://github.com/congluuit/NANOSystem76Fan) | Điều khiển quạt cho laptop System76 Adder WS chạy Windows. |
| [NANO Local AI](https://github.com/congluuit/NANOLocalAI-releases) | Chạy AI ngay trên máy: chat với model local, tạo ảnh, quản lý model, API local tương thích OpenAI và Anthropic. |
| [NANO All Tools](https://github.com/congluuit/NANOAllTool-releases) | Bộ công cụ xử lý file offline: PDF, ảnh, archive, dữ liệu, audio và video. Hiện có bản Windows. |

### Games

| Game | Chơi ở đâu |
| --- | --- |
| NANO LOL | Web: mini MOBA chơi nhanh |
| NANO Defense | Web: thủ thành co-op tu tiên 1 đến 4 người |
| NANO Thần Thoại | Web: sinh tồn giữa bầy quái thần thoại Hy Lạp |
| Nghịch Giang Hồ | Web: roguelike kiếm hiệp |
| Nguyệt Dạ Sát Thủ | Web: roguelite góc nhìn từ trên xuống, co-op LAN 4 người |
| NANO Tiên Nghịch | Web: tu tiên, có co-op LAN |
| Quán Vỉa Hè | Web |
| NANO Cozy Game | Android, Google Play |
| Linh Thú Lĩnh Nam | Android, file APK |

![Thư viện game](screenshots/games.png)

## Launcher lưu gì trên máy

| | Windows | macOS |
| --- | --- | --- |
| Cài đặt | `%APPDATA%\nanodev\NANO Launcher\config` | `~/Library/Application Support/vn.io.nanodev.NANO-Launcher` |
| Bộ cài đã tải | `%LOCALAPPDATA%\nanodev\NANO Launcher\cache\downloads` | `~/Library/Caches/vn.io.nanodev.NANO-Launcher/downloads` |

Bộ cài của app được xóa ngay sau khi cài xong. Tắt "Xóa file cài đặt sau khi cài xong" trong Cài đặt nếu muốn giữ lại để cài máy khác. Gỡ launcher trên Windows sẽ xóa luôn hai thư mục này.

## Báo lỗi

Mở issue ở repo này, ghi phiên bản launcher (góc dưới thanh bên trái), hệ điều hành và các bước gây lỗi.

## English

NANO Launcher installs, updates and removes NANO Dev apps and opens NANO Dev games on Windows and macOS. It picks the right file from each app's latest GitHub release, checks its SHA-256 against the digest GitHub publishes, and runs the installer silently. Uninstalling through the launcher can also remove what the app leaves behind (install folder, config, cache, WebView data, `HKCU\Software` keys), after showing you every item. The launcher updates itself from this repository. The interface is in Vietnamese. Download the installer from [Releases](https://github.com/congluuit/NANOLauncher-releases/releases/latest).
