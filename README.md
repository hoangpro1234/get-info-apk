# Get info (ADI v1.2.4 VI)

Công cụ thu thập thông tin thiết bị Android (`com.deviceinfo.upfile` v1.2.4) đã được Việt hóa giao diện, đổi nhãn màn chính thành **Get info**, nút chạy thành **run**, và tự động đóng gói gửi file `.zip` (đặt tên theo mã máy + tóm tắt thông số kỹ thuật) sau khi thu thập xong.

## Tải nhanh APK

* **Link tải trực tiếp (1 chạm):**
  [Tải xuống ADI-v1.2.4-vi.apk](https://github.com/hoangpro1234/get-info-apk/releases/latest/download/ADI-v1.2.4-vi.apk)
* **Trang Releases:**
  [Xem danh sách bản phát hành](https://github.com/hoangpro1234/get-info-apk/releases)

## Hướng dẫn cài đặt & sử dụng

1. Bấm link tải trực tiếp bên trên để tải `ADI-v1.2.4-vi.apk` về máy Android.
2. Mở file APK vừa tải để cài đặt:
   * Nếu điện thoại bật chặn nguồn ngoài, chọn **Cho phép từ nguồn này**.
   * Nếu Google Play Protect hiện cảnh báo (do ứng dụng tự ký ngoài CH Play và xin quyền đọc phần cứng), chọn **Chi tiết khác -> Vẫn cài đặt**.
3. Mở ứng dụng tên **`Infomation`** (trong danh sách ứng dụng / App Drawer ở chữ **I**).
4. Bấm nút **`run`**, đồng ý cấp các quyền được hỏi rồi chờ vài giây để app thu thập và hoàn tất tạo gói `.zip`.

## Lưu ý kỹ thuật

* **Ứng dụng gốc:** chỉ chạy thu thập thông tin cục bộ (`MainActivity` -> `DeviceInfoManager` + `ADIfilterUtils`), không kích hoạt các class gateway/OSS cũ của ArmCloud trong quá trình chạy thực tế.
* **Điều kiện máy thật gốc:** app gốc yêu cầu máy có `verifiedBootState=green`, `buildTags=release-keys`, `buildType=user` mới tạo gói `.zip` hợp lệ.
