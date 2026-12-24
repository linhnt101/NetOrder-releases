<p align="center"><img src="images/icon.png" width="112" alt="Biểu tượng NetOrder"></p>

<h1 align="center">NetOrder</h1>

<p align="center">Đổi thứ tự ưu tiên mạng của máy Mac ngay trên thanh menu.</p>

<p align="center"><a href="https://github.com/linhnt101/NetOrder-releases/releases/latest"><b>Tải bản mới nhất</b></a> · <a href="#english">English</a></p>

<p align="center">
  <img src="images/bang.png" width="47%" alt="Bảng NetOrder hiện Wi-Fi đang dùng và Ethernet dự phòng">
  &nbsp;
  <img src="images/mang-khac.png" width="47%" alt="Đang kéo Ethernet xuống mục Mạng khác">
</p>

Khi máy có nhiều mạng cùng kết nối, macOS dùng mạng đứng cao nhất trong danh sách thứ tự dịch vụ. Bình thường bạn phải vào Cài đặt hệ thống để đổi danh sách đó. Với NetOrder, bạn bấm biểu tượng trên thanh menu rồi kéo thả.

## Tính năng

- Kéo thả để đổi thứ tự, hoặc bấm **Lên đầu** để đưa một mạng lên số 1. Nút này có thể ẩn trong menu bánh răng.
- Chia mạng thành nhóm ưu tiên và **Mạng khác**. Kéo mạng ít dùng xuống Mạng khác để thu gọn và luôn xếp sau nhóm ưu tiên.
- Hiện mạng đang dùng, mạng dự phòng và địa chỉ IP của từng mạng. Bấm vào địa chỉ để sao chép.
- Dùng mạng nội bộ và Internet cùng lúc: chọn các dải địa chỉ luôn đi qua mạng nội bộ, còn lại đi qua mạng đứng đầu.
- Báo mạng có tín hiệu nhưng chưa có địa chỉ IP, hoặc có IP nhưng không vào được Internet.
- Chuyển sang mạng ưu tiên tiếp theo vào được Internet bằng phím tắt **⌃⌥⌘N**, dùng được trong mọi ứng dụng. Có thể đổi hoặc tắt trong menu bánh răng.
- Đo tốc độ tải xuống, tải lên và độ trễ của mạng đang dùng. Mỗi lần đo có thể tốn hơn 100 MB.
- Bật hoặc tắt từng mạng bằng công tắc ở cuối hàng.
- Hoàn tác bằng nút **Hoàn tác** hoặc ⌘Z.
- Tự chạy khi bật máy. Có thể tắt trong menu bánh răng.
- Tự báo khi có bản mới và cập nhật bằng một nút bấm.
- Giao diện tiếng Việt và tiếng Anh.
- Bảy giao diện, đổi ở menu bánh răng → **Giao diện**: sáu giao diện Giáng sinh có hình động và **Cổ điển** đơn giản.

## Giao diện Giáng sinh

<p align="center">
  <img src="images/theme-banh-gung.png" width="47%" alt="Giao diện Tiệm bánh gừng">
  &nbsp;
  <img src="images/theme-lang-tuyet.png" width="47%" alt="Giao diện Làng tuyết ban mai">
</p>
<p align="center">
  <img src="images/theme-chim-canh-cut.png" width="47%" alt="Giao diện Chim cánh cụt trượt băng">
  &nbsp;
  <img src="images/theme-lo-suoi.png" width="47%" alt="Giao diện Lò sưởi đêm Noel">
</p>
<p align="center">
  <img src="images/theme-rung-thong.png" width="47%" alt="Giao diện Rừng thông đêm tuyết, mặc định">
  &nbsp;
  <img src="images/theme-ao-len.png" width="47%" alt="Giao diện Áo len đỏ">
</p>

## Cài đặt

Cần macOS 13 trở lên, máy chip Apple hoặc Intel.

1. Tải file `.dmg` ở trang [bản mới nhất](https://github.com/linhnt101/NetOrder-releases/releases/latest).
2. Mở file, kéo **NetOrder** vào **Applications**.
3. Mở NetOrder từ thư mục Applications. Ứng dụng nằm trên thanh menu, không hiện ở Dock.

Ứng dụng chưa được Apple xác thực nên macOS có thể chặn ở lần mở đầu. Khi đó, vào **Cài đặt hệ thống → Quyền riêng tư & Bảo mật** và chọn **Vẫn mở**.

## Cập nhật

NetOrder kiểm tra bản mới khi mở và mỗi ngày một lần. Khi có bản mới, bảng hiện nút **Cập nhật**. Muốn kiểm tra ngay, bấm bánh răng rồi chọn **Kiểm tra cập nhật…**

Từ v1.9, một số bản quan trọng có thể được đánh dấu bắt buộc. Khi đó NetOrder tự cài và mở lại lúc bảng đang đóng, không chờ bạn bấm.

Mỗi bản cập nhật đều được ký. NetOrder từ chối cài nếu chữ ký hoặc nội dung file không khớp. Từ v1.2.2 trở về trước chưa có tính năng này, nên cần cài bản mới bằng tay một lần.

## Dùng mạng nội bộ và Internet cùng lúc

Ví dụ dây mạng công ty chỉ vào được máy chủ nội bộ, còn Wi-Fi vào được Internet:

1. Để Wi-Fi đứng đầu danh sách.
2. Bấm bánh răng → **Địa chỉ nội bộ**, chọn mạng nội bộ.
3. Nhập các dải địa chỉ, ví dụ `10.20.0.0/16`, rồi bấm **Lưu**.

Chức năng này chỉ áp dụng cho địa chỉ IPv4, chưa tra được tên máy nội bộ. macOS tự lưu thiết lập nên nó vẫn còn khi khởi động lại hoặc gỡ ứng dụng. Muốn bỏ, xoá trống ô nhập rồi bấm **Lưu**.

## Câu hỏi thường gặp

**Vì sao mạng đứng số 1 mà máy vẫn dùng mạng khác?**
macOS bỏ qua mạng chưa kết nối. Máy sẽ chuyển sang mạng đó khi nó có kết nối.

**Báo "Không đổi được" thì làm sao?**
Tài khoản có thể không có quyền quản trị. Hãy thử lại bằng tài khoản quản trị.

**NetOrder có gửi dữ liệu đi đâu không?**
Ứng dụng không gửi danh sách hay thứ tự mạng của bạn đi đâu. Nó chỉ kết nối đến:

- GitHub, để kiểm tra và tải bản mới.
- `captive.apple.com` của Apple, để xem mạng có vào được Internet không. Việc này chỉ diễn ra khi bạn mở bảng hoặc bấm phím tắt.
- Máy chủ đo tốc độ của Apple, chỉ khi bạn bấm **Đo tốc độ**. NetOrder dùng công cụ `networkQuality` có sẵn trong macOS.

**Gỡ ứng dụng thế nào?**
Bấm bánh răng, bỏ chọn **Tự mở khi bật máy**, chọn **Thoát NetOrder**, rồi kéo ứng dụng vào Thùng rác. Thứ tự mạng và các địa chỉ nội bộ đã đặt vẫn được giữ, nên hãy xoá địa chỉ nội bộ trước nếu không cần nữa.

---

## English

NetOrder lets you change your Mac's network service order from the menu bar. When several networks are connected, macOS uses the one highest in the list; drag a network, or click **Move to top**, to change which one that is. Drag networks you rarely use into **Other networks** to keep them below your priority ones. It also shows each network's IP address, warns when a network has no internet, switches to the next working priority network with **⌃⌥⌘N**, tests your connection speed, and turns individual networks on or off. You can also send chosen internal address ranges through one network while everything else uses another (gear menu → **Internal Addresses**). It comes with six animated Christmas themes and a plain Classic theme.

Requires macOS 13 or later, on Apple silicon or Intel.

1. Download the `.dmg` from the [latest release](https://github.com/linhnt101/NetOrder-releases/releases/latest).
2. Drag **NetOrder** to **Applications** and open it from there. It appears in the menu bar, not the Dock.
3. The app isn't notarized by Apple. If macOS blocks it, go to **System Settings → Privacy & Security** and choose **Open Anyway**.

Changing the order may need an administrator account. NetOrder only connects to GitHub, to check for and download signed updates, and to `captive.apple.com`, to check whether a network has internet access. Speed tests use Apple's servers through the built-in `networkQuality` tool, only when you start one, and can use more than 100 MB. Updates marked as required install on their own while the panel is closed. The app is available in Vietnamese and English.
