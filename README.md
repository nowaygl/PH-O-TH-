# Phần mềm Chuyên ngành Pháo Thủ — TC 2022

**Tác giả:** Trịnh Duy Thịnh - Đại đội 1 - Tiểu đoàn 1 - Lữ đoàn 368 - Quân đoàn 12

Ứng dụng chạy **100% Offline**, đóng gói tự động ra **3 nền tảng** qua GitHub Actions:
- **PC Windows (`.exe`)**: Bản chạy ngay (`Portable.exe`) và bản cài đặt (`Setup.exe`) qua Electron.
- **Android (`.apk`)**: Bản cài trực tiếp trên điện thoại/máy tính bảng Android qua Capacitor.
- **iOS (`.ipa`)**: Bản `.ipa` (unsigned) cài lên iPhone/iPad qua Sideloadly, AltStore, TrollStore hoặc ESign.

## Cách build tự động trên GitHub (3 bước)

1. Tạo một Repository mới trên GitHub (ví dụ `PhanMem-PhaoThu-TC2022`).
2. Giải nén file ZIP này và đẩy (upload/push) **toàn bộ các file & thư mục** (bao gồm cả thư mục ẩn `.github/workflows/build-all.yml`) lên nhánh `main`.
3. Vào tab **Actions** trên GitHub để theo dõi tiến trình build (khoảng 3–6 phút). Khi chạy xong, vào mục **Releases** (bên phải trang Repo) để tải trực tiếp cả 3 file `.exe`, `.apk` và `.ipa`.

> **Lưu ý khi cài file `.ipa` trên iPhone/iPad:** Do GitHub Actions build không cần tài khoản Apple Developer trả phí, file `PhanMem_PhaoThu_TC2022_iOS.ipa` là bản chưa ký (unsigned). Bạn có thể cài dễ dàng bằng **Sideloadly** (trên PC Windows/Mac), **AltStore**, **ESign** hoặc **TrollStore**.
