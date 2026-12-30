# Cẩm nang Toàn diện về Bảo mật trong Ứng dụng React Native

Tài liệu này tổng hợp các kiến thức cốt lõi, cơ chế phòng thủ chuyên sâu và thực hành chuẩn quốc tế về bảo mật ứng dụng di động React Native, từ tầng lưu trữ dữ liệu (Data-at-Rest), an toàn đường truyền (Data-in-Transit), chống dịch ngược mã nguồn, kiểm soát tính toàn vẹn thiết bị (Device Integrity / RASP) cho đến cập nhật mã động (OTA).

---

## 📋 Mục lục

1. [Lưu trữ Dữ liệu An toàn (Data-at-Rest)](#1-lưu-trữ-dữ-liệu-an-toàn-data-at-rest)
   - [1.1. So sánh AsyncStorage vs react-native-keychain](#11-so-sánh-asyncstorage-vs-react-native-keychain)
   - [1.2. Cơ chế cách ly phần cứng (Hardware Isolation)](#12-cơ-chế-cách-ly-phần-cứng-hardware-isolation)
2. [Bảo mật Đường truyền Mạng (Data-in-Transit)](#2-bảo-mật-đường-truyền-mạng-data-in-transit)
   - [2.1. Ba trạng thái của dữ liệu trong vòng đời bảo mật](#21-ba-trạng-thái-của-dữ-liệu-trong-vòng-đời-bảo-mật)
   - [2.2. Tấn công MitM qua Charles Proxy / Fiddler và Cơ chế TLS Handshake](#22-tấn-công-mitm-qua-charles-proxy--fiddler-và-cơ-chế-tls-handshake)
   - [2.3. Giải pháp chống bắt gói tin: SSL / TLS Pinning](#23-giải-pháp-chống-bắt-gói-tin-ssl--tls-pinning)
3. [Chống Dịch ngược & Bảo vệ Mã nguồn (Reverse Engineering & Code Protection)](#3-chống-dịch-ngược--bảo-vệ-mã-nguồn-reverse-engineering--code-protection)
   - [3.1. Kẻ tấn công có thể trích xuất những gì từ file APK / IPA Release?](#31-kẻ-tấn-công-có-thể-trích-xuất-những-gì-từ-file-apk--ipa-release)
   - [3.2. Hermes Engine: Bytecode có phải giải pháp Obfuscation hoàn chỉnh?](#32-hermes-engine-bytecode-có-phải-giải-pháp-obfuscation-hoàn-chỉnh)
   - [3.3. Giải pháp giảm thiểu tối đa rủi ro lộ Business Logic & Secret Keys](#33-giải-pháp-giảm-thiểu-tối-đa-rủi-ro-lộ-business-logic--secret-keys)
4. [Kiểm tra Tính toàn vẹn Thiết bị & Chống Can thiệp Runtime (Device Integrity & RASP)](#4-kiểm-tra-tính-toàn-vẹn-thiết-bị--chống-can-thiệp-runtime-device-integrity--rasp)
   - [4.1. Truy vấn cài đặt hệ thống (Developer Options & ADB Debugging)](#41-truy-vấn-cài-đặt-hệ-thống-developer-options--adb-debugging)
   - [4.2. Phát hiện Root, Jailbreak, Emulator và Frida Hooking](#42-phát-hiện-root-jailbreak-emulator-và-frida-hooking)
   - [4.3. Phòng chống UI Redressing & Tapjacking (Lớp phủ đè)](#43-phòng-chống-ui-redressing--tapjacking-lớp-phủ-đè)
   - [4.4. Ngăn chặn rò rỉ dữ liệu qua màn hình Recent Apps (App Switcher)](#44-ngăn-chặn-rò-rỉ-dữ-liệu-qua-màn-hình-recent-apps-app-switcher)
   - [4.5. Chống chụp ảnh màn hình và quay video màn hình (Screen Recording / Capture)](#45-chống-chụp-ảnh-màn-hình-và-quay-video-màn-hình-screen-recording--capture)
5. [Bảo mật Nạp mã Động & Cập nhật OTA (Dynamic Code Loading & OTA Updates)](#5-bảo-mật-nạp-mã-động--cập-nhật-ota-dynamic-code-loading--ota-updates)
   - [5.1. Rủi ro đầu độc CDN và can thiệp đường truyền tải Bundle](#51-rủi-ro-đầu-độc-cdn-và-can-thiệp-đường-truyền-tải-bundle)
   - [5.2. Các cơ chế bảo vệ: Code Signing, Hash Verification & SRI](#52-các-cơ-chế-bảo-vệ-code-signing-hash-verification--sri)
6. [💡 9 Nguyên tắc Vàng Cần Ghi Nhớ (Key Takeaways)](#6--9-nguyên-tắc-vàng-cần-ghi-nhớ-key-takeaways)

---

## 1. Lưu trữ Dữ liệu An toàn (Data-at-Rest)

### 1.1. So sánh `AsyncStorage` vs `react-native-keychain`

| Tiêu chí | `AsyncStorage` | `react-native-keychain` |
| :--- | :--- | :--- |
| **Định dạng dữ liệu** | **Plaintext (Văn bản thuần, KHÔNG mã hóa)**. | **Được mã hóa hoàn toàn** trước khi lưu trữ. |
| **Vị trí lưu trữ trên Android** | File XML / SQLite trong thư mục `/data/data/<package_name>/`. | Android Keystore Provider + `EncryptedSharedPreferences`. |
| **Vị trí lưu trữ trên iOS** | Thư mục Sandbox của app (file `.manifest` hoặc plist). | iOS Keychain Services (phân vùng bảo mật riêng của OS). |
| **Rủi ro bảo mật** | **Rất cao**: Khi thiết bị bị Root/Jailbreak hoặc backup dữ liệu, hacker có thể mở file và đọc toàn bộ token, thông tin cá nhân. | **Rất an toàn**: Dù file database bị trích xuất thì hacker cũng không có khóa để giải mã. |
| **Mục đích sử dụng** | Chỉ dùng lưu trữ cờ giao diện, cài đặt theme, dữ liệu phi nhạy cảm. | Lưu trữ Refresh Token, Access Token, Mật khẩu, Mã PIN, Khóa sinh trắc học. |

### 1.2. Cơ chế cách ly phần cứng (Hardware Isolation)

`react-native-keychain` gây khó khăn tối đa cho hacker nhờ vào 2 lớp bảo vệ:
1. **Thiếu khóa giải mã**: Dù dữ liệu đã mã hóa trong SQLite hay SharedPreference bị trích xuất, hacker vẫn không thể đọc được nội dung nếu không có khóa giải mã.
2. **Khóa Master Key được bảo vệ bởi phần cứng (Hardware Isolation)**:
   - Trên **Android**: Sử dụng **TEE (Trusted Execution Environment)** hoặc chip **StrongBox Keymaster**.
   - Trên **iOS**: Sử dụng **Secure Enclave** (chip đồng xử lý bảo mật chuyên dụng độc lập với CPU chính).
   - **Nguyên lý hoạt động**: Master Key không bao giờ được xuất ra ngoài bộ nhớ RAM thông thường. Mọi thao tác mã hóa/giải mã đều được đưa trực tiếp vào chip phần cứng để xử lý bên trong và chỉ trả về kết quả thuần.

---

## 2. Bảo mật Đường truyền Mạng (Data-in-Transit)

### 2.1. Ba trạng thái của dữ liệu trong vòng đời bảo mật

1. **Data-at-Rest (Dữ liệu tĩnh)**: Dữ liệu đang được lưu trữ vật lý trên bộ nhớ flash của thiết bị khi ứng dụng tắt hoặc không hoạt động.
2. **Data-in-Transit (Dữ liệu đang di chuyển)**: Dữ liệu truyền tải qua hạ tầng mạng giữa Client và Server (ví dụ: request gọi API backend, tích hợp SDK bên thứ 3).
3. **Data-in-Use (Dữ liệu đang xử lý)**: Dữ liệu đã được nạp vào bộ nhớ RAM để CPU/JS Engine xử lý tại thời điểm runtime.

### 2.2. Tấn công MitM qua Charles Proxy / Fiddler và Cơ chế TLS Handshake

* **Hình thức tấn công (Man-in-the-Middle - MitM)**:
  * Kẻ tấn công cài một Proxy trung gian (như Charles Proxy, Fiddler, Burp Suite) giữa Client và Server.
  * Proxy này phát một chứng chỉ CA giả mạo và đóng vai trò như Server trước mặt Client, đồng thời đóng vai Client trước mặt Server thực tế.
  * Hacker có thể đọc trộm toàn bộ thông tin nhạy cảm (Username, Password, Token, OTP) hoặc sửa đổi dữ liệu Request/Response tùy ý.
* **Cơ chế bẻ gãy bắt gói tin**:
  * Khi Client khởi tạo kết nối TLS/HTTPS, Proxy trung gian sẽ gửi chứng chỉ của nó về cho App.
  * Nếu hệ thống kiểm tra và thấy chứng chỉ này không thuộc danh sách tin cậy đã cấp phép, kết nối sẽ bị hủy bỏ ngay lập tức với lỗi `SSLHandshakeException`. Khi đó, **chưa có bất kỳ dữ liệu nhạy cảm nào được gửi đi**.
  * Trong môi trường Debug, nếu lập trình viên muốn phân tích gói tin, chứng chỉ của proxy phải được khai báo rõ ràng trong `network_security_config.xml` (Android) hoặc cho phép qua cấu hình debug.

### 2.3. Giải pháp chống bắt gói tin: SSL / TLS Pinning

> [!IMPORTANT]
> **SSL/TLS Pinning (Ghim chứng chỉ)** là kỹ thuật bắt buộc cho ứng dụng Fintech / Ngân hàng:
> - **Nguyên lý**: Ứng dụng ghim cứng dấu vân tay (Fingerprint / SHA-256 Public Key Pinning) của chứng chỉ Server ngay bên trong mã nguồn ứng dụng.
> - **Hiệu quả**: Khi bắt tay TLS, dù người dùng có tự cài chứng chỉ CA độc hại của Charles Proxy vào máy (Trusted User CAs), ứng dụng vẫn từ chối kết nối nếu vân tay chứng chỉ không khớp hoàn toàn với mã ghim trong app.

---

## 3. Chống Dịch ngược & Bảo vệ Mã nguồn (Reverse Engineering & Code Protection)

### 3.1. Kẻ tấn công có thể trích xuất những gì từ file APK / IPA Release?

Khi giải nén file `.apk` (dùng `apktool`, `jadx-gui`) hoặc `.ipa`, kẻ tấn công có thể dễ dàng khai thác:

1. **JavaScript Bundle**:
   - Nếu không bật **Hermes Engine**: Toàn bộ mã nguồn JS chỉ bị minify tên biến, hacker dễ dàng đọc được cấu trúc Redux store, Saga, logic điều hướng navigation và logic validate phía frontend.
2. **Tài nguyên tĩnh (Assets)**:
   - Toàn bộ ảnh, font chữ, icon, file JSON cấu hình và remote chunks trong kiến trúc Micro-Frontend.
3. **Tầng Native Code & Cấu hình Android**:
   - Tệp `AndroidManifest.xml`: Danh sách Activities, Services, Broadcast Receivers, Deeplink Schemes.
   - Tệp `res/values/strings.xml`: Chứa các API Key nhúng tĩnh (Google Map, Firebase, OneSignal,...).
4. **Biến môi trường (.env) và `BuildConfig.java`**:
   - Các biến cấu hình từ `.env` khi build sẽ được chuyển thành hằng số tĩnh trong `BuildConfig.java`.
   - Các chuỗi này lưu dạng **plaintext** và hacker có thể đọc được 100% nội dung `.env` thông qua decompiler.

### 3.2. Hermes Engine: Bytecode có phải giải pháp Obfuscation hoàn chỉnh?

> [!WARNING]
> **Hermes KHÔNG PHẢI là một giải pháp Obfuscation hoàn chỉnh!**
> - **Bản chất của Hermes**: Là một JavaScript Engine tối ưu cho React Native, chuyển đổi mã nguồn JavaScript thành **Hermes Bytecode (HBC)** trước khi đóng gói nhằm tăng tốc độ khởi động (TBT/TTI) và giảm dung lượng RAM.
> - **Khả năng bị dịch ngược**: Kẻ tấn công hoàn toàn có thể sử dụng các công cụ dịch ngược bytecode như `hbctool` hoặc `hermes-dec` để tái tạo lại cấu trúc code JavaScript ban đầu.

### 3.3. Giải pháp giảm thiểu tối đa rủi ro lộ Business Logic & Secret Keys

1. **Tuyệt đối KHÔNG lưu Private/Secret Key trong `.env`**:
   - `.env` trên mobile chỉ dùng lưu các cấu hình tĩnh công khai (URL Base API, App ID, Public Key).
   - Secret key bắt buộc phải do Backend quản lý.
2. **Bảo vệ mã nguồn JavaScript**:
   - Sử dụng công cụ làm rối mã (Obfuscator) như `javascript-obfuscator` hoặc các giải pháp thương mại (Jscrambler) trước khi build Hermes Bytecode.
3. **Bảo vệ tầng Native (Android / iOS)**:
   - Kích hoạt **ProGuard / R8** trên Android để shrink code, thu nhỏ và làm rối tên class/method native.
   - Đối với ứng dụng tài chính đòi hỏi cấp độ cao: Sử dụng **DexGuard** (bảo vệ chống can thiệp chuyên sâu, mã hóa chuỗi string nhạy cảm, mã hóa tài nguyên assets và ẩn các lệnh gọi API).
4. **Lưu trữ API Key qua C++ / NDK**:
   - Lưu trữ các key nhạy cảm trong mã nguồn C/C++ (JNI / CMake) thay vì file Java/XML để gây khó khăn cho việc quét chuỗi tự động.

---

## 4. Kiểm tra Tính toàn vẹn Thiết bị & Chống Can thiệp Runtime (Device Integrity & RASP)

### 4.1. Truy vấn cài đặt hệ thống (Developer Options & ADB Debugging)

Ứng dụng có thể truy vấn `ContentResolver` của Android để phát hiện xem máy có đang bật chế độ nhà phát triển (Developer Options) hoặc gỡ lỗi USB (ADB) hay không:

#### Cách viết bằng Java:
```java
// Kiểm tra Developer Options
int devOptions = Settings.Global.getInt(
    context.getContentResolver(), 
    Settings.Global.DEVELOPMENT_SETTINGS_ENABLED, 0
);
boolean isDevMode = (devOptions == 1);

// Kiểm tra ADB Debugging qua USB
int adbEnabled = Settings.Global.getInt(
    context.getContentResolver(), 
    Settings.Global.ADB_ENABLED, 0
);
boolean isAdbActive = (adbEnabled == 1);
```

#### Cách viết bằng Kotlin:
```kotlin
val isDevMode = Settings.Global.getInt(
    context.contentResolver,
    Settings.Global.DEVELOPMENT_SETTINGS_ENABLED, 0
) == 1

val isAdbActive = Settings.Global.getInt(
    context.contentResolver,
    Settings.Global.ADB_ENABLED, 0
) == 1
```

### 4.2. Phát hiện Root, Jailbreak, Emulator và Frida Hooking

Ứng dụng nhạy cảm cần tích hợp giải pháp **RASP (Runtime Application Self-Protection)** (như `freerasp-react-native`):
- **Phát hiện Root / Jailbreak**: Kiểm tra quyền truy cập thư mục hệ thống `/system/bin/su`, `/Applications/Cydia.app`, kiểm tra quyền ghi trên phân vùng read-only.
- **Phát hiện Emulator**: Kiểm tra các thông số phần cứng đặc thù của máy ảo (như QEMU, Genymotion, Build.FINGERPRINT).
- **Phát hiện Frida / Xposed Hooking**: Quét bộ nhớ để tìm sự tồn tại của `frida-server`, các cổng mặc định `27042`, hoặc kiểm tra tính toàn vẹn của con trỏ hàm trong bảng `got/plt`.

### 4.3. Phòng chống UI Redressing & Tapjacking (Lớp phủ đè)

* **Rủi ro**: Kẻ tấn công tạo một ứng dụng độc hại có cửa sổ trong suốt đè lên trên giao diện ứng dụng tài chính (ví dụ: app ngân hàng / ví điện tử) để lừa người dùng bấm vào các nút chuyển tiền hoặc cấp quyền.
* **Giải pháp trên Android**:
  Bổ sung cấu hình tại `MainActivity` để hệ điều hành tự động ẩn các cửa sổ overlay không thuộc hệ thống khi ứng dụng chạy ở foreground:
  ```java
  if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
      getWindow().setHideOverlayWindows(true);
  }
  ```

### 4.4. Ngăn chặn rò rỉ dữ liệu qua màn hình Recent Apps (App Switcher)

* **Rủi ro**: Khi người dùng ấn phím Home hoặc chuyển đổi app (App Switcher), OS sẽ tự động chụp một ảnh snapshot làm thumbnail. Ảnh chụp này có thể để lộ thông tin số dư tài khoản, số CCCD, hợp đồng vay.
* **Giải pháp**:
  - **Android**: Bật cờ `FLAG_SECURE` (xem chi tiết mục 4.5). Hệ điều hành sẽ thay thế snapshot bằng màn hình trắng hoặc đen hoàn toàn.
  - **iOS**: Bắt sự kiện ứng dụng chuẩn bị vào background (`sceneWillResignActive` hoặc `AppState.addEventListener('change')` trong React Native) để phủ đè một lớp blur hoặc màn hình logo chờ trước khi OS kịp chụp thumbnail.

### 4.5. Chống chụp ảnh màn hình và quay video màn hình (Screen Recording / Capture)

#### Android — Cờ `FLAG_SECURE` toàn diện:
Thêm cờ bảo mật trực tiếp trong `MainActivity.java` hoặc bọc qua Native Module để bật/tắt theo từng màn hình nhạy cảm:

```java
// Bật chế độ bảo vệ cửa sổ
getWindow().setFlags(
    WindowManager.LayoutParams.FLAG_SECURE,
    WindowManager.LayoutParams.FLAG_SECURE
);
```

> [!NOTE]
> Cờ `FLAG_SECURE` có khả năng:
> 1. Chặn hoàn toàn việc chụp ảnh màn hình bằng phím cứng hoặc gesture.
> 2. Ngăn chặn các ứng dụng quay màn hình của bên thứ ba (chỉ thu được màn hình đen).
> 3. Tự động che đen ảnh thumbnail trên màn hình Recent Apps.
> 4. Chặn xuất tín hiệu video ra màn hình ngoài không an toàn (Miracast / HDMI).

#### iOS — Cơ chế bảo vệ chủ động:
iOS không có cờ `FLAG_SECURE` cấp hệ thống như Android, do đó cần áp dụng 2 kỹ thuật:

1. **Phát hiện và cảnh báo khi quay màn hình**:
   - Lắng nghe thông báo `UIScreen.capturedDidChangeNotification` hoặc kiểm tra thuộc tính `UIScreen.main.isCaptured`.
   - Nếu phát hiện màn hình đang bị record hoặc cast qua AirPlay, ứng dụng lập tức che giao diện bằng màn hình cảnh báo đen.
2. **Kỹ thuật chống chụp màn hình bằng `UITextField` (Secure View)**:
   - Nhúng component nhạy cảm vào bên trong một Native View sử dụng lớp layer đồ họa của `UITextField` với thuộc tính `isSecureTextEntry = true`.
   - Hệ điều hành iOS sẽ tự động làm trống (trắng/đen) phân vùng view đó mỗi khi người dùng chụp ảnh màn hình.

---

## 5. Bảo mật Nạp mã Động & Cập nhật OTA (Dynamic Code Loading & OTA Updates)

### 5.1. Rủi ro đầu độc CDN và can thiệp đường truyền tải Bundle

Trong các hệ thống nạp mã từ xa như **CodePush**, **Repack (Micro-Frontend)**:
- Kẻ tấn công có thể thực hiện tấn công Man-in-the-Middle (MitM) trên đường truyền tải CDN hoặc chiếm quyền kiểm soát server chứa bundle.
- Nếu không có cơ chế xác thực, app sẽ nạp mã JS độc hại về máy và thực thi trực tiếp, dẫn đến mất toàn bộ quyền kiểm soát dữ liệu tài khoản người dùng.

### 5.2. Các cơ chế bảo vệ: Code Signing, Hash Verification & SRI

1. **Ký số mã nguồn (Code Signing với Asymmetric Key Pair)**:
   - Phía CI/CD: Bundle JS sau khi đóng gói được ký bằng **Private Key** của nhà phát triển để sinh ra chữ ký số (Digital Signature).
   - Phía Mobile App: Ứng dụng nhúng sẵn **Public Key**. Khi tải bundle mới về, app bắt buộc phải xác minh chữ ký thành công trước khi nạp vào JavaScript Engine.
2. **Kiểm tra tính toàn vẹn qua mã băm (Hash Verification / Checksum)**:
   - Mỗi bundle đi kèm một mã SHA-256 hash từ server quản lý phiên bản. App tải file về sẽ tính toán lại SHA-256 của file local và so sánh, nếu sai lệch dù chỉ 1 byte thì hủy bỏ ngay.
3. **Subresource Integrity (SRI) trong Micro-Frontend**:
   - Khi nạp các remote chunks qua CDN, cấu hình manifest bắt buộc phải chứa thuộc tính `integrity` (ví dụ: `sha384-...`) để runtime tự động đối chiếu trước khi thực thi.

---

## 6. 💡 9 Nguyên tắc Vàng Cần Ghi Nhớ (Key Takeaways)

1. **Dữ liệu `.env` không an toàn trên Client**:
   Mọi thứ nằm trong `.env` đều có thể được dịch ngược dễ dàng từ APK/IPA qua `BuildConfig.java`. Tuyệt đối không lưu Server Secret Key hay Private Token trong app client.
2. **File `.apk` / `.ipa` luôn có thể bị dịch ngược**:
   Đóng gói Release không đồng nghĩa với an toàn. Luôn chủ động phòng vệ nhiều lớp: Hermes Engine, JavaScript Obfuscator, ProGuard/R8 hoặc DexGuard.
3. **Phân loại dữ liệu (Data Classification) để lưu trữ đúng chỗ**:
   - Dữ liệu cấu hình, cờ hiển thị: Lưu trữ bằng `AsyncStorage` / `MMKV`.
   - Dữ liệu định danh, Access/Refresh Token, Mật khẩu: **Bắt buộc** lưu trong `react-native-keychain` (tận dụng phần cứng Keystore / Keychain).
4. **Loại bỏ triệt để Log (`console.log`) và Cache trong bản Release**:
   Sử dụng Babel plugin (`transform-remove-console`) để gỡ bỏ toàn bộ log nhạy cảm, tránh rò rỉ token qua `adb logcat`.
5. **Kiểm tra tính toàn vẹn của Bundle tải về (OTA / Remote Chunks)**:
   Mọi cập nhật mã nguồn động qua mạng đều phải được ký số (Code Signing) và kiểm tra checksum trước khi nạp vào app.
6. **Thận trọng tối đa khi nhúng WebView**:
   Chỉ mở WebView cho các domain tin cậy đã whitelist, kiểm soát chặt chẽ `postMessage` và tắt các interface native nguy hiểm nếu không cần thiết.
7. **App chạy nền (Background) không có nghĩa là dữ liệu đã được ẩn**:
   Luôn sử dụng `FLAG_SECURE` hoặc che phủ giao diện khi chuyển sang Recent Apps để bảo vệ số dư và thông tin cá nhân.
8. **Thêm thư viện bên thứ ba là trao quyền cho mã lạ**:
   Mỗi package NPM thêm vào đều tiềm ẩn rủi ro tấn công chuỗi cung ứng (Supply Chain Attack). Cần audit định kỳ và lock version chặt chẽ.
9. **Nguyên tắc "Zero Trust": Client quyết định trải nghiệm, Backend quyết định quyền thực thi**:
   Không bao giờ tin tưởng tuyệt đối vào các validation ở tầng Client. Mọi logic xác thực, phân quyền và kiểm tra nghiệp vụ bắt buộc phải do Backend làm chốt chặn cuối cùng.
