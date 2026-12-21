# PLaMo Translate Desktop

[English](README.md) [日本語](README.ja.md)

Một ứng dụng dịch thuật trên máy tính chạy [PLaMo 3 Translate](https://www.preferred.jp/ja/blog/tech/plamo-3-translate-weight-release) cục bộ trên máy tính của bạn. Ứng dụng hoạt động ngoại tuyến sau khi mô hình đã được tải về. Được viết bằng Rust với [GPUI](https://www.gpui.rs/).

**Được xây dựng với PLaMo.**

## Tính năng

- Dịch thuật giữa 53 ngôn ngữ. Ngôn ngữ đích mặc định là "Tiếng Nhật ⇄ Tiếng Anh (tự động)".
- Dán để dịch; văn bản bạn nhập sẽ được dịch sau một khoảng nghỉ ngắn (nút Auto trên thanh công cụ sẽ tắt tính năng này). Bản dịch được truyền vào ngay khi được tạo, với tiến trình, tốc độ và thời gian còn lại trên thanh trạng thái, và có thể dừng bất cứ lúc nào.
- Phong cách đầu ra tiếng Nhật (lịch sự hoặc đơn giản), ngữ cảnh tham chiếu và bảng thuật ngữ (`nguồn = đích`, mỗi thuật ngữ một dòng).
- Các văn bản dài được chia thành các đoạn và dịch theo thứ tự, trong đó các cặp trước đó được lưu lại làm lịch sử để đảm bảo từ ngữ nhất quán. Kết quả đầu ra nếu rơi vào vòng lặp lặp lại sẽ được phát hiện, loại bỏ và dịch lại thành các đoạn ngắn hơn. Một đoạn văn cứ lặp lại liên tục sẽ được cắt bỏ và đánh dấu trong bản dịch.
- Trình quản lý mô hình tích hợp: chọn kích thước mô hình và lượng tử hoá(0.8B, 2B, 8B hoặc 31B GGUF).
  - Mỗi tệp hiển thị chất lượng dịch thuật mà PFN công bố, cùng với sự khác biệt so với mô hình chưa lượng tử hóa.
  - Các tệp tải xuống được tiếp tục sau khi bị gián đoạn và được xác minh bằng SHA-256.
  - Các tệp mới được xuất bản sẽ được lấy từ Hugging Face mà không cần cập nhật ứng dụng.
  - **Thay đổi…** bên cạnh thư mục trong hộp thoại sẽ giữ các mô hình ở nơi khác, ví dụ như trên một ổ đĩa khác hoặc trong một thư mục chia sẻ với các công cụ khác (tên tệp phải là tên mà ứng dụng sử dụng, chẳng hạn như `plamo-3-translate-2b-Q4_K_M.gguf`). Các mô hình đã được tải xuống sẽ không bị dời đi. Khi PFN xuất bản phiên bản mới của một tệp bạn đang có, tệp đó vẫn có thể sử dụng được và hàng tương ứng sẽ hiển thị thông báo này kèm theo ngày tháng; **Cập nhật** sẽ tải tệp đó về.
- Chạy trên CPU (AVX2 hoặc AVX-512) hoặc trên GPU thông qua Vulkan. Các bản xây dựng mã nguồn cho Linux cũng có thể sử dụng ROCm. Thiết bị có thể được chọn; tùy chọn Tự động sẽ sử dụng thiết bị nhanh nhất được đo trên máy tính này, hoặc GPU rời.
- Giao diện người dùng tiếng Anh, tiếng Nhật và tiếng Việt. Theo mặc định, giao diện sẽ theo ngôn ngữ của hệ điều hành và có thể thay đổi trong Cài đặt (biểu tượng bánh răng ở thanh trạng thái). `PLAMO_LANG=ja`, `en` hoặc `vi` sẽ ghi đè lên cả hai.
- Chủ đề sáng và tối. Cái mặc định tuân theo hệ điều hành; trong Cài đặt có thể thay đổi một trong hai.
- **Kích thước UI** trong Cài đặt (100–200%) sẽ phóng to giao diện bổ sung lên trên sự mở rộng màn hình của hệ điều hành; đối với màn hình có độ phân giải cao (high-DPI), bàn làm việc sẽ không được mở rộng.
- Phần nguồn và bản dịch được cuộn cùng nhau, và khi di chuyển con trỏ trong một bản, cụm từ tương ứng trong bản kia sẽ được chọn (có thể tắt trong Cài đặt).
- **Dịch khi sao chép hai lần** (Cài đặt, mặc định là tắt): chọn văn bản trong bất kỳ ứng dụng nào và nhấn `Ctrl+C` hai lần nhanh (`Cmd+C` trên macOS), cửa sổ của ứng dụng sẽ hiện ra ở phía trước và dịch văn bản đó. Chỉ khay nhớ tạm được theo dõi, không theo dõi bàn phím, nên không cần quyền hạn. Trên Linux, tính năng này yêu cầu X11, hoặc Xwayland trong phiên Wayland.
- **Tiếp tục chạy khi cửa sổ đóng** (Cài đặt, mặc định là tắt): ứng dụng tiếp tục chạy mà không hiển thị cửa sổ, đồng thời giải phóng mô hình. Cửa sổ sẽ mở lại từ biểu tượng trong vùng thông báo (Windows), Dock (macOS), hoặc bằng cách khởi động lại ứng dụng (Linux). Khởi động ứng dụng trong khi đang chạy sẽ đưa cửa sổ của ứng dụng lên mặt trước.
- Cập nhật: ứng dụng chỉ hỏi GitHub tối đa một lần mỗi ngày xem có bản phát hành mới hơn hay không, và thanh trạng thái sẽ hiển thị thông báo tương ứng. Nhấp vào đó sẽ tải xuống phiên bản mới (được đối chiếu với `SHA256SUMS.txt`), và **Khởi động lại để cập nhật** sau đó sẽ khởi chạy phiên bản mới. Các tệp bạn đã thêm vào thư mục của ứng dụng vẫn được giữ nguyên. Một bản xây dựng từ mã nguồn chỉ liên kết đến trang phát hành. **Kiểm tra phiên bản mới** trong Cài đặt sẽ tắt tính năng kiểm tra này; **Kiểm tra ngay** ở đó sẽ hỏi ngay lập tức, bên cạnh phiên bản của ứng dụng.

- Phím tắt: `Ctrl+Enter` dịch ngay. `Ctrl+Shift+C` sao chép bản dịch. `Ctrl+Q` thoát. Trên macOS, các phím tắt này là `Cmd+Enter`, `Cmd+Shift+C` và `Cmd+Q`.

## Dịch tệp

Tab **Files** dịch các tệp TXT, Markdown, Word (`.docx`) và PowerPoint (`.pptx`) bằng cùng một mô hình cục bộ. Thả một tệp vào cửa sổ hoặc nhấn `Ctrl+O` (`Cmd+O` trên macOS), chọn ngôn ngữ, dịch và lưu với tên mới. Các tệp hiện có sẽ không bao giờ bị ghi đè. Các tác vụ bị hủy không thể lưu lại.

Việc xem xét các vị trí xác định văn bản nguồn được giữ nguyên và các vấn đề tiềm tàng về bố cục. Văn bản trong PowerPoint chỉ được thu nhỏ xuống 80% kích thước ban đầu (với giới hạn tối thiểu là 8 pt). Văn bản vốn nhỏ hơn 8 pt sẽ không được phóng to.
Các khung vẫn không vừa sẽ giữ nguyên toàn bộ bản dịch gốc cùng duy trì kích thước font và được đánh dấu để xem xét. Các bản dịch đã áp dụng không phải là đảm bảo độ chính xác dịch thuật, hãy kiểm tra các con số, điều kiện và bố cục Office so với gốc. TXT và Markdown hỗ trợ UTF-8 hoặc UTF-16 với BOM; hãy chuyển đổi các mã kí tự thông thường sang UTF-8 trước. Việc dịch tệp PDF không được bao gồm. Xem [nội dung và giới hạn được hỗ trợ](docs/file-translation.md).

## Các mô hình và giấy phép của chúng

Ứng dụng không kèm theo trọng số mô hình. Khi bạn chọn một mô hình trong ứng dụng, nó sẽ tải xuống mô hình đó từ [Preferred Networks trên Hugging Face](https://huggingface.co/pfnet). Các mô hình được cấp phép theo [PLaMo Community License](https://plamo.preferredai.jp/info/plamo-community-license-en) ([tiếng Nhật](https://plamo.preferredai.jp/info/plamo-community-license-ja)), và ứng dụng sẽ yêu cầu bạn chấp nhận điều khoản này trước khi tải xuống lần đầu.

- **Sử dụng cá nhân và phi thương mại** là miễn phí.
- **Sử dụng thương mại**, bao gồm cả sử dụng trong nội bộ tổ chức, yêu cầu [đăng ký](https://forms.gle/mTL8tBLrMYXKNZD56) nếu doanh thu hàng năm của bạn (hoặc các bên liên kết của bạn) từ 1 tỷ Yên trở xuống. Trên mức đó, cần có giấy phép riêng từ Preferred Networks.
- Nếu bạn công bố các bản dịch do mô hình tạo ra, hãy ghi rõ đó là kết quả đầu ra của PLaMo (Điều 5).

PLaMo là nhãn hiệu thương mại của Preferred Networks, Inc.

## Tải về<a name="tai-ve"></a>

Các gói cho Windows (x86_64), Linux (x86_64) và macOS (Apple Silicon) có trên trang [Releases](https://github.com/tanakh/plamo-translate-desktop/releases), cùng với các giá trị kiểm tra tổng SHA-256 tại `SHA256SUMS.txt`. Cho những thay đổi mới nhất, hãy xây dựng từ mã nguồn (bên dưới).

- **Windows** (10 trở lên): giải nén và chạy `plamo-translate-desktop.exe`. Giữ các tệp DLL ở cạnh đó: llama.cpp cùng các backend CPU và Vulkan sẽ được tải từ đó, và chỉ từ đó. Visual C++ runtime đã được bao gồm, nên không cần cài đặt thêm bất cứ thứ gì khác.
- **Windows với Intel NPU** (Core Ultra; thử nghiệm): tệp zip `-intel-npu` là cùng một ứng dụng cộng với runtime NPU của OpenVINO. Chọn **NPU** làm thiết bị trong **Models and device** (nút mô hình ở thanh trạng thái); tùy chọn Automatic sẽ không chọn thiết bị này. Phiên dịch đầu tiên sau khi mô hình được tải sẽ biên dịch cho NPU, quá trình này mất một khoảng thời gian; kết quả sẽ được lưu trong bộ nhớ đệm cho những lần khởi chạy sau đó. Trên NPU, ngữ cảnh (context) là 8192 token, nên các văn bản dài sẽ được chia thành các đoạn (chunk) nhỏ hơn. Trình điều khiển NPU đi kèm với các trình điều khiển của PC hoặc Windows Update.
NPU được dùng để tiết kiệm điện năng và giải phóng GPU thay vì tốc độ: trên Core Ultra 7 356H, 2B dịch với tốc độ khoảng 30 token/s trên NPU, 40 trên CPU và 70 trên GPU tích hợp (Vulkan).
- **Linux**: giải nén và chạy `plamo-translate-desktop`. Các thư viện chia sẻ bên cạnh được tìm thông qua thư mục của chính tệp thực thi (`RUNPATH=$ORIGIN`).
  - Nó được xây dựng trên Ubuntu 24.04 và yêu cầu glibc 2.39 hoặc mới hơn (Ubuntu 24.04, Debian 13, Fedora 40, hoặc phiên bản mới hơn), cùng với `libgomp1`, `libxkbcommon-x11-0` và `libxcb1`, những thứ thường có trong các bản cài đặt mặt bàn (desktop).
  - Nó yêu cầu một phiên Wayland hoặc X11 với trình điều khiển Vulkan, mà giao diện người dùng sử dụng để kết xuất và bản dịch có thể tận dụng trên GPU, cùng một phông chữ CJK như `fonts-noto-cjk`.
  - Ứng dụng tuân theo chia tỷ lệ hiển thị của mặt bàn. Nếu trông quá nhỏ trên màn hình có độ phân giải DPI cao (một số 'thứ trên bàn' (desktop) đặc biệt là các máy chạy X11, không tự động điều chỉnh tỷ lệ), hãy tăng **kích thước UI** trong Cài đặt.
  - Để thêm vào menu ứng dụng, hãy chạy lệnh này trong thư mục đã giải nén:

    ```sh
    mkdir -p ~/.local/share/applications ~/.local/share/icons/hicolor/256x256/apps
    sed "s|^Exec=.*|Exec=\"$PWD/plamo-translate-desktop\"|" plamo-translate-desktop.desktop \
      > ~/.local/share/applications/plamo-translate-desktop.desktop
    cp plamo-translate-desktop.png ~/.local/share/icons/hicolor/256x256/apps/
    ```
- **macOS** (13.3 trở lên, Apple Silicon): mở ảnh đĩa (`-macos-arm64.dmg`) và kéo ứng dụng vào Applications. Việc dịch sử dụng GPU thông qua Metal. Ứng dụng chưa được chứng nhận, nên ban đầu macOS sẽ từ chối mở bản đã tải về: hãy chạy `xattr -dr com.apple.quarantine "/Applications/PLaMo Translate Desktop.app"` trong Terminal, hoặc thử mở một lần và chọn **Mở bất kể** trong Cài đặt hệ thống → Quyền riêng tư và Bảo mật.
- **Chỉ dành cho tiện ích mở rộng trình duyệt** (`-browser-extension` tệp zip, Chrome hoặc Edge 137 hoặc mới hơn): tiện ích mở rộng Không dùng ứng dụng, dùng để dịch bằng mô hình chạy trong trình duyệt. Thư mục đã giải nén chính là tiện ích mở rộng; xem [Không dùng ứng dụng](#khong-dung-ung-dung).

Trên Windows và Linux, quá trình dịch sử dụng GPU rời thông qua Vulkan nếu có sẵn, và ngoài ra là đường dẫn mã CPU nhanh nhất mà CPU hỗ trợ (AVX2 hoặc AVX-512). Trên một máy tính có GPU tích hợp và không có GPU rời, mô hình đầu tiên sẽ đo lường xem CPU hay GPU tích hợp dịch nhanh hơn (GPU tích hợp có tốc độ từ chậm hơn nhiều đến nhanh hơn nhiều), và tính năng Tự động sẽ sử dụng phương án nhanh hơn.
**Đo lường và chọn** bên cạnh thiết bị trong **Mô hình và thiết bị** (nút mô hình trên thanh trạng thái) sẽ đo lường lại tất cả các phương án, ví dụ như sau khi thay đổi phần cứng.

## Tiện ích mở rộng trình duyệt

Gói bao gồm một tiện ích mở rộng cho Chrome và Edge 137 trở lên (`browser-extension/`) giúp dịch văn bản trong trình duyệt bằng mô hình được chọn trong ứng dụng. Hãy cài đặt ứng dụng trước (xem [Tải về](#tai-ve)), sau đó:

1. Trong ứng dụng, hãy mở Cài đặt (biểu tượng bánh răng ở thanh trạng thái) và chọn **Kết nối** trong mục Tiện ích mở rộng trình duyệt. Thao tác này sẽ đăng ký bản đóng gói `plamo-translate-host` đi kèm với Chrome và Edge (trên Linux và macOS còn bao gồm cả Chromium và Brave).
2. Mở `chrome://extensions` (hoặc `edge://extensions`), bật chế độ Nhà phát triển, chọn **Tải đã mở gói**, và chọn thư mục `browser-extension` (**Mở thư mục tiện ích mở rộng** trong cùng phần Cài đặt).
Trên macOS, thư mục nằm bên trong ứng dụng mà hộp thoại không mở ra: nhấn `Cmd+Shift+G` trong đó và vào `/Applications/PLaMo Translate Desktop.app/Contents/Resources/browser-extension`.
3. Chọn văn bản trên trang, nhấp chuột phải và chọn **Dịch bằng PLaMo**: bảng bên sẽ hiển thị bản dịch như được truyền vào.
Nút trên thanh công cụ sẽ mở bảng để nhập hoặc dán văn bản. Một phím tắt cũng dịch văn bản được chọn: **Phím tắt** trong mục **Cài đặt** trên bảng sẽ hiển thị các phím tắt và mở trang của trình duyệt nơi các phím này được thiết lập (`chrome://extensions/shortcuts`; ban đầu không có phím nào được thiết lập).
4. Để dịch toàn bộ một trang, hãy nhấp chuột phải vào trang đó và chọn **Dịch trang này bằng PLaMo** (hoặc **Dịch trang này** trong bảng điều khiển, hoặc sử dụng phím tắt tương ứng).
Trình duyệt chỉ cho phép nút trong bảng điều khiển có thể dịch sau khi đã sử dụng menu nhấp chuột phải hoặc một trong các phím tắt (nút trên thanh công cụ không được tính, cho đến khi tab chuyển sang một trang web khác); trên các tab khác, bảng điều khiển sẽ đề nghị cho phép tiện ích mở rộng hoạt động trên tất cả các trang web.
Các đoạn văn được dịch tại chỗ, giữ nguyên các liên kết và định dạng: những đoạn hiển thị được dịch trước, và khi bạn cuộn trang, những đoạn bạn cuộn đến sẽ được dịch.
Những đoạn ẩn (các phần thu gọn, menu) sẽ chờ cho đến khi hiển thị. **Cài đặt** trong bảng điều khiển có thể giới hạn việc dịch chỉ ở các đoạn văn gần vị trí hiển thị, và dịch phần còn lại khi bạn cuộn đến đó.
Khi yêu cầu dịch lần nữa trên một trang đã được dịch (thông qua menu, nút hoặc phím tắt), hệ thống sẽ hiển thị bản gốc và một lần nữa là về bản dịch. Văn bản dịch được hiển thị ngay lập tức từ các bản dịch đã lưu (xem bên dưới): nên bạn có thể đi tới và lui giữa bản gốc và bản dịch bằng cùng một phím. Nếu bạn ở giữa khi đang dịch hoặc sau khi dừng, quá trình dịch tiếp tục mà không có trở lại.
Một hộp ở góc dưới bên phải hiển thị tiến độ và có thể dừng, tiếp tục hoặc khôi phục; đóng hộp này sẽ kết thúc việc dịch trang (phần đã dịch sẽ được giữ nguyên). Một khung đánh dấu các đoạn văn đang được dịch (**Cài đặt** trong bảng điều khiển có thể tắt tính năng này). Việc dịch một trang khác sẽ dừng trang hiện tại, và bạn có thể tiếp tục dịch sau đó. **Trang** trong mục **Cài đặt** của bảng điều khiển sẽ hiển thị các bản dịch bên dưới bản gốc thay vào đó.
5. Một PDF mở trong trình duyệt cũng được dịch theo cùng một cách (menu chuột phải, nút trên bảng điều khiển hoặc phím tắt): tệp sẽ mở trong một tab mới, trong trình xem riêng của tiện ích mở rộng, với bản dịch của mỗi đoạn văn hiển thị phủ lên trên đoạn đó. Hình vẽ, bảng và công thức được giữ nguyên như vốn có. **Bản gốc** hiển thị tệp PDF như ban đầu; khi di chuột vào một đoạn văn đã được dịch, văn bản gốc của đoạn đó sẽ hiện ra.
   - **Lưu dưới dạng PDF** sẽ mở hộp thoại in của trình duyệt: chọn **Lưu dưới dạng PDF** làm mục tiêu lưu. Các bản dịch được lưu dưới dạng văn bản trên ảnh của mỗi trang. Những đoạn văn chưa được dịch sẽ được lưu nguyên trạng như trong bản gốc.
   - Trình xem lưu tệp PDF trong trình duyệt, vì vậy khi tải lại tab hoặc khôi phục bằng trình duyệt, tệp đó sẽ hiển thị lại với các bản dịch nó có (xem phần Bản dịch được giữ lại bên dưới). Chỉ 5 tệp PDF mở gần nhất được giữ lại (tổng tối đa 256 MB, và không quá 30 ngày).
   **Dịch lại** sẽ dịch lại một tệp PDF.
   - Chỉ với những PDF có chứa văn bản: các trang là hình ảnh, chẳng hạn như bản quét, không thể dịch được (trình xem thông báo như vậy). Văn bản viết dọc và văn bản xoay vẫn sẽ được giữ như vậy.
   - Từ menu chuột phải, trình xem PDF của trình duyệt không cho phép tiện ích mở rộng truy cập vào tệp PDF: trình xem của tiện ích mở rộng sau đó sẽ yêu cầu quyền truy cập vào trang của tệp PDF (**Cho phép truy cập vào …**), mỗi trang một lần. Phím tắt thì không cần bước này.
   - Đối với một tệp PDF trên máy tính này (`file://`), hãy bật **Cho phép truy cập URL tệp** trong phần chi tiết của tiện ích mở rộng (`chrome://extensions`).
   Khi tùy chọn này bị tắt, trình xem sẽ thông báo điều đó, kèm theo một nút để mở phần chi tiết. Thay đổi tùy chọn này sẽ khởi động lại tiện ích mở rộng, khiến tab trình xem đóng lại: hãy dịch tệp PDF một lần nữa. Nếu được mở từ menu chuột phải, trình xem cũng có thể yêu cầu quyền truy cập vào các tệp (**Cho phép truy cập tệp**) một lần.

Tiện ích mở rộng lưu trữ các bản dịch và sử dụng lại chúng: văn bản đã được dịch trước đó sẽ được hiển thị ngay lập tức thay vì được dịch lại, khi một trang được tải lại, khi một tệp PDF được mở lại, và đối với cùng một văn bản trong bảng điều khiển. Một bản dịch chỉ được sử dụng lại cho cùng một văn bản với cùng một engine và mô hình, ngôn ngữ đích và phong cách. Các bản dịch chỉ được lưu trữ trong trình duyệt này (tối đa khoảng 8 triệu ký tự, những bản ít được sử dụng gần đây nhất được ưu tiên, và không lưu trữ những bản không được sử dụng trong 30 ngày), và không có gì từ cửa sổ riêng tư (incognito) được lưu lại. **Lưu bản dịch để sử dụng lại** trong mục **Cài đặt** của bảng điều khiển sẽ tắt tính năng này, đồng thời xóa các bản dịch đang được lưu, và **Xóa** tại đó sẽ xóa chúng bất cứ lúc nào.

Khi ứng dụng tự cập nhật, tiện ích mở rộng trong thư mục của nó cũng được cập nhật theo, và bảng điều khiển cung cấp tùy chọn **Tải lại** để tải phiên bản mới (Phải bật chế độ Nhà phát triển: Nếu không, Chrome sẽ vô hiệu hóa các tiện ích mở rộng chưa đóng gói).

Các văn bản của tiện ích mở rộng (bảng điều khiển, menu và khung trên trang) tuân theo ngôn ngữ của trình duyệt; mục **Ngôn ngữ hiển thị** trong **Cài đặt** của bảng điều khiển sẽ thiết lập tiếng Anh, tiếng Nhật hoặc tiếng Việt thay vào đó, không phụ thuộc vào ứng dụng.

Host sử dụng mô hình và thiết bị được chọn trong ứng dụng, trừ khi bạn chọn các tùy chọn khác trong mục **Settings** trên bảng điều khiển (bất kỳ mô hình nào đã tải về; các tệp tải về được lưu trong ứng dụng). Host tải bản sao của riêng mình, nên khi ứng dụng cũng mở, mô hình sẽ hiện diện hai lần trong bộ nhớ. Host sẽ kết thúc hoạt động để giải phóng bộ nhớ sau 5 phút không sử dụng hoặc khi bạn chọn **Giải phóng** trên bảng điều khiển; quá trình dịch tiếp theo sẽ khởi động lại mô hình này.
Để cập nhật ứng dụng ngay tại chỗ, hãy thả host và đóng ứng dụng trước (host vẫn giữ các tệp của mình mở). Nếu bạn di chuyển thư mục của ứng dụng, hãy chọn Kết nối một lần nữa. **Ngắt kết nối** trong cùng phần này sẽ xóa đăng ký khỏi các trình duyệt (trên Windows, khỏi registry); hãy thực hiện việc này trước khi xóa ứng dụng.
Các trình duyệt được cài đặt dưới dạng gói Snap hoặc Flatpak trên Linux không thể khởi chạy host.

### Không dùng ứng dụng<a name="khong-dung-ung-dung"></a>

Tiện ích mở rộng cũng có thể tự dịch, với mô hình chạy trong trình duyệt ([wllama](https://github.com/ngxson/wllama): llama.cpp được biên dịch sang WebAssembly).

Gói tiện ích mở rộng trình duyệt (`plamo-translate-desktop-X.Y.Z-browser-extension.zip` trên trang [Releases](https://github.com/tanakh/plamo-translate-desktop/releases)) bao gồm riêng tiện ích mở rộng, để dùng thử mà không cần cài đặt ứng dụng:

1. Giải nén nó. Thư mục được tạo ra chính là tiện ích mở rộng; hãy giữ nguyên vị trí nó đó, kể từ khi trình duyệt sẽ tải tiện ích mở rộng từ đó.
2. Mở `chrome://extensions` (hoặc `edge://extensions`), bật chế độ Nhà phát triển, chọn **Tải lên đã mở gói**, và chọn thư mục đó. Chrome và Edge chỉ cài đặt tiện ích mở rộng từ các tệp thông qua các cửa hàng của họ, đó là lý do tại sao có tùy chọn Tải lên tệp đã mở gói.
3. Mở bảng điều khiển bằng nút trên thanh công cụ và tải xuống một mô hình tại mục **Cài đặt** (xem bên dưới).

Bảng thông báo sẽ hiển thị khi có phiên bản mới ra mắt (hệ thống chỉ hỏi GitHub tối đa một lần mỗi ngày; tùy chọn **Kiểm tra phiên bản mới** trong **Cài đặt** sẽ tắt tính năng này). Để cập nhật, hãy thay thế các tệp trong thư mục bằng phiên bản mới: sau đó bảng thông báo sẽ hiển thị tùy chọn **Tải lại** (hoặc nhấn nút tải lại trên tiện ích mở rộng trong `chrome://extensions`). Các cài đặt và các mô hình đã tải về vẫn được giữ nguyên.
Để sử dụng các mô hình lớn hơn và dịch nhanh hơn, hãy cài đặt ứng dụng sau đó (xem [Tải về](#tai-ve)) và chọn **Kết nối** trong phần cài đặt của ứng dụng (bước 1 ở trên). Tiện ích mở rộng đã được tải sẵn sẽ hoạt động cùng với ứng dụng, và tùy chọn **Tự động** sẽ sử dụng ứng dụng kể từ lần tiếp theo engine khởi động (sau khi **Giải phóng**, hoặc sau 5 phút không sử dụng).

- **Engine** trong mục **Cài đặt** trên bảng điều khiển: **Tự động** sử dụng ứng dụng khi ứng dụng được kết nối (bước 1 ở trên) và sử dụng trình duyệt trong các trường hợp còn lại (danh sách hiển thị lựa chọn hiện tại); **PLaMo Translate Desktop** và **Từ trình duyệt** thì chọn một trong hai. Thư mục `browser-extension` của các gói của ứng dụng cũng có thể được tải mà không cần ứng dụng, nhưng chỉ có gói của chính tiện ích mở rộng mới thông báo khi có phiên bản mới (bản sao của ứng dụng sẽ để việc này do ứng dụng xử lý): khi không có ứng dụng, hãy sử dụng gói đó.
- Trong trình duyệt, hãy chọn và tải xuống một mô hình tại mục **Cài đặt**: 0.8B hoặc 2B (Q4_K_M; các mô hình lớn hơn không vừa với bộ nhớ của WebAssembly). Khi PFN phát hành phiên bản mới của mô hình bạn đang sử dụng, mô hình đó vẫn có thể dùng được, và mục **Cài đặt** sẽ hiển thị ngày cập nhật; mục **Cập nhật** sẽ tải xuống mô hình đó. Tiện ích mở rộng chỉ yêu cầu Hugging Face một lần mỗi ngày; khi ngoại tuyến, nó không thực hiện bất kỳ thao tác nào và các mô hình đã tải xuống vẫn hoạt động như trước. Lần tải xuống đầu tiên sẽ yêu cầu bạn chấp nhận Giấy phép Cộng đồng PLaMo. Các mô hình được lưu trữ trong trình duyệt, riêng biệt với ứng dụng: chúng nằm trong bộ nhớ riêng của tiện ích mở rộng trong hồ sơ trình duyệt, chứ không phải dưới dạng các tệp mà ứng dụng có thể chia sẻ. Khi cài đặt ứng dụng, tiện ích mở rộng sẽ dịch bằng mô hình của ứng dụng, và mô hình trong trình duyệt có thể được xóa tại mục **Cài đặt**.
- **Thiết bị**: **Tự động** đo lường CPU (WebAssembly) và GPU (WebGPU) ở lần dịch đầu tiên và giữ lại cái nhanh hơn, ví dụ như **Tự động (GPU)** với tốc độ đã đo. **Đo lường và chọn** bên dưới sẽ đo lại. Với 2B, việc tạo sinh chạy khoảng 48 token/s trên Ryzen AI Max+ 395 (Radeon 8060S), 67 trên Radeon RX 9070 XT, và 18 trên CPU của Ryzen 9 9950X: chậm hơn app nhưng vẫn dùng được. Đọc văn bản dài thì chậm hơn. Chọn **CPU** làm thiết bị, số lượng luồng có thể được thiết lập bên dưới.
Việc dịch trang chạy lô bốn đoạn văn cùng lúc, các đoạn được phân chia xen kẽ để trang được điền từ trên xuống; **Dịch các trang song song** trong **Cài đặt**. Tắt chế độ này, giúp từ ngữ theo sát hơn với các đoạn trước nhưng dịch chậm hơn.
Tiện ích mở rộng yêu cầu GPU hiệu năng cao, nhưng Chrome và Edge sử dụng GPU mà Windows gán cho chúng: trên PC mà màn hình chạy trên GPU tích hợp, hãy cấp cho trình duyệt GPU rời trong Cài đặt Windows → Hệ thống → Màn hình → Đồ họa.
- Tương tự như ứng dụng, mô hình sẽ được giải phóng sau 5 phút không sử dụng, hoặc bằng lệnh **Giải phóng**.

## Xây dựng từ mã nguồn

Yêu cầu: Rust (rustup cài đặt phiên bản trong `rust-toolchain.toml`), CMake và trình biên dịch C/C++.

Linux (Ubuntu hoặc Debian):

```sh
sudo apt install cmake libfontconfig-dev libwayland-dev libxkbcommon-x11-dev libx11-xcb-dev
cargo run -p plamo-translate-desktop --release
```

Bản phát triển này chạy trên CPU, với llama.cpp được liên kết tĩnh.
Các gói được xây dựng tương tự như quy trình Release: với profile tối ưu hóa kích thước `dist` (fat LTO, stripped), Vulkan và các backend được tải động.
Backend Vulkan cũng cần `libvulkan-dev glslc spirv-headers`.

```sh
cargo build --profile dist -p plamo-translate-desktop --features engine/vulkan,engine/dynamic-backends
```

Trên Linux (bao gồm cả WSL2) với GPU AMD, backend ROCm (HIP) chạy mô hình trên GPU. Nó yêu cầu ROCm và các gói phát triển đi kèm, ví dụ như `amdrocm-core-dev10.1-gfx1201 amdrocm-blas-dev10.1` cho RX 9070 XT. `scripts/rocm.sh` thiết lập môi trường và xây dựng vào `target/rocm`:

```sh
scripts/rocm.sh cargo run -p plamo-translate-desktop --release --features rocm
```

Windows yêu cầu Visual Studio 2022 với "Phát triển desktop với C++" (MSVC và Windows SDK) cùng CMake. Bản xây dựng GPU cũng yêu cầu [Vulkan SDK](https://vulkan.lunarg.com/sdk/home#windows):

```powershell
cargo build -p plamo-translate-desktop --release --features engine/vulkan,engine/dynamic-backends
```

Với `dynamic-backends`, hãy sao chép các module `ggml-*.dll` từ `target/release/build/llama-cpp-sys-2-*/out/backends` vào cạnh tệp thực thi, hoặc chạy nó bằng `cargo run`, vốn sẽ tìm thấy chúng trong thư mục xây dựng.

macOS (Apple Silicon) yêu cầu Xcode Command Line Tools và CMake (`brew install cmake`).
Tại đây, llama.cpp chạy trên GPU thông qua Metal, tương tự như trong bản xây dựng phát triển ở trên.
`scripts/package-macos.sh` xây dựng gói: một app bundle cho macOS 13.3 hoặc mới hơn trong một ảnh đĩa.
Nó yêu cầu `cargo-about` (`brew install cargo-about`) cho các thông báo về bên thứ ba.
Bundle này được ký ad hoc, điều mà Gatekeeper chỉ chấp nhận trên máy Mac đã xây dựng nó, trừ khi `CODESIGN_IDENTITY` cung cấp Developer ID và ứng dụng đó được công chứng.

```sh
scripts/package-macos.sh
```

### Phát triển

- `crates/pfml`: Công cụ tạo prompt PFML3 (định dạng prompt của PLaMo).
- `crates/engine`: backend llama.cpp, danh mục mô hình, tải về, chia văn bản dài. Không phụ thuộc vào GUI.
- `crates/appdata`: cài đặt, vị trí tệp và ghi nhật, được chia sẻ giữa ứng dụng và máy chủ trình duyệt.
- `crates/app`: ứng dụng GPUI.
- `crates/host`: `plamo-translate-host`, host nhắn tin native cho tiện ích mở rộng trình duyệt.
- `extension/`: tiện ích mở rộng trình duyệt (Manifest V3).
- `docs/design.md`: tài liệu thiết kế.

Các bài kiểm thử (CI chạy tương tự):

```sh
cargo test --workspace --release
for f in tests/extension/*.test.mjs; do node "$f"; done
```

Dòng thứ hai kiểm tra các phần của tiện ích mở rộng chạy mà không cần trình duyệt, và yêu cầu Node.js.

Hai ví dụ dùng dòng lệnh chạy engine mà không cần GUI:

```sh
cargo run -p engine --release --example translate -- --model path/to/model.gguf --to en "こんにちは"
cargo run -p engine --release --example download -- --list
```

Đường dẫn GGUF được truyền dưới dạng đối số thứ nhất (hoặc trong `PLAMO_MODEL`) sẽ ghi đè lên mô hình được chọn trong ứng dụng.

### Tệp và nhật ký

Các mô hình (trong `models/`, trừ khi chọn thư mục khác trong hộp thoại Models), danh sách mô hình được lưu trong bộ nhớ đệm (`catalog.json`), lần kiểm tra cuối cùng để tìm phiên bản mới (`update.json`), các nhật ký nhỏ (`app.log` và `host.log` cho host của tiện ích mở rộng trình duyệt),
và các đồ thị đã biên dịch của NPU (`openvino-cache/`) được lưu trữ tại:

- Windows: `%LOCALAPPDATA%\plamo-translate-desktop\data`
- Linux: `~/.local/share/plamo-translate-desktop` (`$XDG_DATA_HOME`)
- macOS: `~/Library/Application Support/plamo-translate-desktop`

Tab Tệp lưu trữ các bản sao của các bản dịch tệp đã hoàn tất trong thư mục dữ liệu cục bộ của ứng dụng tại `file-history/`. Sử dụng nút xóa trên một hàng lịch sử hoặc **Xóa lịch sử…** để xóa các bản sao đã lưu.

Nhật ký ghi lại quá trình khởi động, các thiết bị được phát hiện, việc tải mô hình, tải xuống, xóa, thay đổi cài đặt, cũng như những nơi các văn bản dài được thử lại hoặc được cắt bỏ, nhưng không bao giờ ghi lại văn bản đã được dịch.
Một nhật ký lớn hơn 1 MiB sẽ được chuyển đến `app.log.1` khi khởi động.

Một bản cập nhật được chuẩn bị trong `update` tại thư mục của ứng dụng (trên macOS, một thư mục ẩn nằm cạnh ứng dụng, `.PLaMo Translate Desktop-update`), và bản cập nhật này sẽ bị xóa khi khởi động lần tiếp theo.

Cài đặt nằm ở `settings.json`: `%APPDATA%\plamo-translate-desktop\config` trên Windows, `~/.config/plamo-translate-desktop` (`$XDG_CONFIG_HOME`) trên Linux,
và thư mục dữ liệu nêu trên trên macOS.

## Giấy phép

Mã nguồn của ứng dụng này được cấp phép theo một trong các điều khoản sau:

- Giấy phép Apache, Phiên bản 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- Giấy phép MIT ([LICENSE-MIT](LICENSE-MIT))

tùy theo lựa chọn của bạn. Các mô hình PLaMo không thuộc về kho lưu trữ này và được điều chỉnh bởi Giấy phép Cộng đồng PLaMo.

Các gói bao gồm phần mềm của bên thứ ba: các crate Rust của ứng dụng, llama.cpp, các biểu tượng Lucide, wllama của tiện ích mở rộng trình duyệt (được xây dựng với Emscripten và Dawn), trên Windows là runtime Visual C++, và trong gói Intel NPU là OpenVINO, oneTBB và trình tải OpenCL.
Các giấy phép của chúng nằm trong `THIRD-PARTY-NOTICES.txt` của mỗi gói, được tạo bởi `scripts/notices.sh` (gói tiện ích mở rộng trình duyệt chỉ có giấy phép của engine trong trình duyệt).
