# React Native CLI, ADB, Gradle & Scrcpy Cheatsheet

## 1. Gradle
- Build apk
```cmd
.\gradlew assembleRelease
``` 
- Install apk
```cmd
adb install app-release.apk
``` 
- Build và cài APK debug
```cmd
.\gradlew installDebug
``` 

## 2. Tạo project
```cmd
npx @react-native-community/cli@latest init <Name>
```

## 3. Run project
B1. Chạy metro
```cmd1
npx react-native start --port 8001
```
#### 4.1 USB
B2. Build app apk vào device
- Forward port từ device vào pc: ```adb tcp:<device-port> tcp:<host-port>``` -> Không cần dùng tunnel
- Build apk vào device
```cmd2
adb reverse tcp:8001 tcp:8001
npx react-native run-android --no-packager --port 8001
```

#### 4.2 WI-FI
```cmd2
adb tcpip 5555
adb connect <device-ip>
npx react-native run-android --no-packager --port 8001
```

## 4. Mở DevMenu
```cmd
adb shell input keyevent 82
```

## 5. Đồng bộ Clipboard 2 chiều giữa điện thoại Android và PC (scrcpy)
- **Cách 1: Dùng `scrcpy` (Tự động đồng bộ Clipboard 2 chiều – Khuyên dùng)**
  - Từ Android 10 trở lên, Google đã chặn các lệnh `adb shell service call clipboard` thông thường vì lý do bảo mật. Công cụ mã nguồn mở nhẹ nhất để vượt qua giới hạn này là **`scrcpy` (Screen Copy)**, cho phép đồng bộ trực tiếp bộ nhớ tạm (Clipboard) giữa điện thoại và Windows.
  - **B1. Cài đặt nhanh `scrcpy`** (nếu máy chưa có) qua Windows Terminal / PowerShell bằng `winget` hoặc `scoop`:
    ```powershell
    winget install Genymobile.scrcpy
    ```
  - **B2. Khởi chạy `scrcpy`**: Sau khi cài xong, mở một cửa sổ Terminal mới và chạy lệnh:
    ```cmd
    scrcpy
    ```
    *Xác nhận*: Một cửa sổ phản chiếu màn hình điện thoại của bạn sẽ hiện lên trên máy tính.
  - **B3. Copy trực tiếp sang máy tính**:
    1. Trên cửa sổ `scrcpy` (hoặc thao tác trực tiếp trên màn hình điện thoại), nhấn giữ vào đoạn text trong ứng dụng và chọn **Sao chép (Copy)** (hoặc bôi đen rồi bấm `Ctrl + C` ngay trên cửa sổ `scrcpy`).
    2. Quay lại ứng dụng trên máy tính (VS Code, Notepad, trình duyệt...) và nhấn `Ctrl + V`.
    *Xác nhận*: Nội dung vừa copy trên điện thoại sẽ được dán thẳng vào máy tính nhờ cơ chế tự động đồng bộ clipboard của `scrcpy`.
