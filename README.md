<p align="center"><img src="images/icon.png" width="112" alt="Biểu tượng NetOrder"></p>

<h1 align="center">NetOrder</h1>

<p align="center">Đổi thứ tự ưu tiên mạng của máy Mac ngay trên thanh menu.</p>

<p align="center"><a href="https://github.com/linhnt101/NetOrder-releases/releases/latest"><b>Tải bản mới nhất</b></a> · <a href="#english">English</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/bang.png">
    <img src="images/mo-mang-khac.webp" width="412" alt="Bảng NetOrder dài ra khi bấm Mạng khác, rồi thu gọn lại">
  </picture>
</p>

Khi máy có nhiều mạng cùng kết nối, macOS dùng mạng đứng cao nhất trong danh sách thứ tự dịch vụ. Bình thường bạn phải vào Cài đặt hệ thống để đổi danh sách đó. Với NetOrder, bạn bấm biểu tượng trên thanh menu rồi kéo thả.

## Tính năng

- Kéo thả để đổi thứ tự, hoặc bấm **Lên đầu** để đưa một mạng lên số 1. Nút này có thể ẩn trong menu bánh răng.
- Chia mạng thành nhóm ưu tiên và **Mạng khác**. Kéo mạng ít dùng xuống Mạng khác để thu gọn và luôn xếp sau nhóm ưu tiên.
- Hiện mạng đang dùng, mạng dự phòng và địa chỉ IP của từng mạng. Bấm vào địa chỉ để sao chép.
- Báo mạng có tín hiệu nhưng chưa có địa chỉ IP, hoặc có IP nhưng không vào được Internet.
- Chuyển sang mạng ưu tiên tiếp theo vào được Internet bằng phím tắt **⌃⌥⌘N**, dùng được trong mọi ứng dụng. Có thể đổi hoặc tắt trong menu bánh răng.
- Đo tốc độ tải xuống, tải lên và độ trễ của mạng đang dùng. Mỗi lần đo có thể tốn hơn 100 MB.
- Bật hoặc tắt từng mạng bằng công tắc ở cuối hàng.
- Hoàn tác bằng nút **Hoàn tác** hoặc ⌘Z.
- Tự chạy khi bật máy. Có thể tắt trong menu bánh răng.
- Tự báo khi có bản mới và cập nhật bằng một nút bấm.
- Giao diện tiếng Việt và tiếng Anh.
- Mười giao diện, đổi ở menu bánh răng → **Giao diện**: bảy giao diện lễ hội, hai giao diện Giáng sinh, đều có hình động, và **Cổ điển** đơn giản.

<p align="center">
  <img src="images/mang-khac.png" width="412" alt="Đang kéo Ethernet xuống mục Mạng khác">
</p>

## Giao diện lễ hội và Giáng sinh

Hình chỉ chuyển động khi bảng đang mở. Ở bảy giao diện lễ hội, cảnh còn phản ứng khi bạn bật mạng hoặc bấm **Lên đầu**.

<p align="center">
  <img src="images/theme-ha-long.png" width="47%" alt="Giao diện Hạ Long">
  &nbsp;
  <img src="images/theme-tet.png" width="47%" alt="Giao diện Tết">
</p>

<p align="center">
  <img src="images/theme-giao-thua.png" width="47%" alt="Giao diện Giao thừa">
  &nbsp;
  <img src="images/theme-trung-thu.png" width="47%" alt="Giao diện Trung Thu">
</p>

<p align="center">
  <img src="images/theme-pho-hoi.png" width="47%" alt="Giao diện Phố Hội">
  &nbsp;
  <img src="images/theme-halloween.png" width="47%" alt="Giao diện Halloween">
</p>

<p align="center">
  <img src="images/theme-valentine.png" width="47%" alt="Giao diện Valentine">
  &nbsp;
  <img src="images/theme-lo-suoi.png" width="47%" alt="Giao diện Lò sưởi đêm Noel">
</p>

<p align="center">
  <img src="images/theme-rung-thong.png" width="47%" alt="Giao diện Rừng thông đêm tuyết, mặc định">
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
Bấm bánh răng, bỏ chọn **Tự mở khi bật máy**, chọn **Thoát NetOrder**, rồi kéo ứng dụng vào Thùng rác. Thứ tự mạng đã đặt vẫn được giữ.

**Đã đặt Địa chỉ nội bộ ở v1.10 thì bỏ thế nào?**
Chức năng này đã được gỡ từ v1.11, nhưng macOS vẫn giữ các địa chỉ đã đặt. Để bỏ hết, mở Terminal và chạy lệnh sau, thay `Ethernet` bằng tên mạng của bạn:

```
networksetup -setadditionalroutes "Ethernet"
```

---

## English

NetOrder lets you change your Mac's network service order from the menu bar. When several networks are connected, macOS uses the one highest in the list; drag a network, or click **Move to top**, to change which one that is. Drag networks you rarely use into **Other networks** to keep them below your priority ones. It also shows each network's IP address, warns when a network has no internet, switches to the next working priority network with **⌃⌥⌘N**, tests your connection speed, and turns individual networks on or off. It comes with seven animated festive themes (Lunar New Year, New Year's Eve, Mid-Autumn, Hoi An, Halloween, Valentine and Ha Long Bay), two animated Christmas themes and a plain Classic theme.

Requires macOS 13 or later, on Apple silicon or Intel.

1. Download the `.dmg` from the [latest release](https://github.com/linhnt101/NetOrder-releases/releases/latest).
2. Drag **NetOrder** to **Applications** and open it from there. It appears in the menu bar, not the Dock.
3. The app isn't notarized by Apple. If macOS blocks it, go to **System Settings → Privacy & Security** and choose **Open Anyway**.

Changing the order may need an administrator account. NetOrder only connects to GitHub, to check for and download signed updates, and to `captive.apple.com`, to check whether a network has internet access. Speed tests use Apple's servers through the built-in `networkQuality` tool, only when you start one, and can use more than 100 MB. Updates marked as required install on their own while the panel is closed. The app is available in Vietnamese and English.
