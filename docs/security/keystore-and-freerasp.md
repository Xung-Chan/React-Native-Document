# Hướng dẫn Quản lý Keystore & Tích hợp Bảo mật với freeRASP trong React Native

Tài liệu này tổng hợp kiến thức về cách tạo, cấu hình và quản lý Keystore (Debug & Release) trên Android, cùng hướng dẫn tích hợp giải pháp bảo mật runtime **freeRASP** (`freerasp-react-native`).

---

## 📋 Mục lục
1. [Lệnh tạo Keystore](#1-lệnh-tạo-keystore)
2. [So sánh Debug Keystore vs Release Keystore](#2-so-sánh-debug-keystore-vs-release-keystore)
3. [Bộ 4 thông tin bắt buộc phải bảo mật và lưu trữ](#3-bộ-4-thông-tin-bắt-buộc-phải-bảo-mật-và-lưu-trữ)
4. [Tích hợp freeRASP (freerasp-react-native)](#4-tích-hợp-freerasp-freerasp-react-native)
   - [4.1. Trích xuất certificateHashes từ Keystore](#41-trích-xuất-certificatehashes-từ-keystore)
   - [4.2. Cấu hình bảo mật](#42-cấu-hình-bảo-mật)
     - [Cách 1: Functional Component (useFreeRasp)](#cách-1-functional-component-sử-dụng-hook-usefreerasp---khuyên-dùng)
     - [Cách 2: Class Component (talsecStart)](#cách-2-class-component-sử-dụng-talsecstart)
   - [4.3. Tài liệu tham khảo](#43-tài-liệu-tham-khảo)

---

## 1. Lệnh tạo Keystore

Để tạo một Keystore mới cho ứng dụng Android (dùng ký bản Release hoặc Upload Key), sử dụng công cụ `keytool` đi kèm trong JDK:

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

**Giải thích các tham số:**
- `-genkeypair`: Yêu cầu sinh cặp khóa (Public Key & Private Key).
- `-v`: Hiển thị chi tiết log quá trình thực hiện (verbose).
- `-storetype PKCS12`: Chuẩn lưu trữ định dạng Keystore công nghiệp của Java (khuyên dùng thay thế chuẩn JKS cũ).
- `-keystore my-upload-key.keystore`: Tên file Keystore đầu ra.
- `-alias my-key-alias`: Bí danh (alias) đại diện cho cặp khóa bên trong Keystore.
- `-keyalg RSA`: Thuật toán mã hóa sinh khóa (RSA).
- `-keysize 2048`: Độ dài khóa (2048 bits).
- `-validity 10000`: Thời gian hiệu lực của chứng chỉ số (10.000 ngày ~ 27 năm).

---

## 2. So sánh Debug Keystore vs Release Keystore

| Đặc điểm | Debug Keystore | Release Keystore |
| :--- | :--- | :--- |
| **Mục đích** | Chạy thử nghiệm, gỡ lỗi (debug), kiểm thử tính năng cục bộ. | Đóng gói sản phẩm hoàn thiện, phân phối qua Google Play hoặc cài đặt chính thức. |
| **Cách tạo** | Được Android SDK hoặc React Native tự động tạo lần đầu khi build. | Nhà phát triển tự tạo thủ công bằng lệnh `keytool`. |
| **Thông tin mặc định** | Keystore pass: `android`, Key pass: `android` | Do lập trình viên tự cấu hình và đặt mật khẩu phức tạp. |
| **Vị trí lưu trữ** | Thường nằm ở `~/.android/debug.keystore` trên máy tính cá nhân. | Lưu trữ bảo mật (CI/CD secrets, vault, phần cứng bảo mật); tuyệt đối không commit public lên Git. |
| **Độ bảo mật** | Rất thấp (thông tin ai cũng biết, khóa công khai). | Rất cao (khóa bí mật - Private Key của nhà phát hành). |
| **Google Play** | Bị từ chối tải lên. | Bắt buộc phải có để tải lên cửa hàng ứng dụng. |
| **Hậu quả nếu mất** | Không ảnh hưởng; chỉ cần xóa đi, SDK sẽ tự tạo lại cái mới. | Rất nghiêm trọng; không thể cập nhật phiên bản mới cho ứng dụng (nếu không dùng Google Play App Signing). |

> [!IMPORTANT]
> **Lưu ý quan trọng khi làm việc nhóm:**
> - **Dùng chung Keystore trong team:** Khi tạo bản app Release, toàn bộ lập trình viên trong dự án (hoặc hệ thống CI/CD tự động) bắt buộc phải ký bằng cùng một tệp `release.keystore` (hoặc Upload Keystore).
> - **Cập nhật phiên bản:** Khi muốn update ứng dụng lên phiên bản mới trên Google Play, bắt buộc phải dùng lại chính Keystore đó. Nếu mất hoặc dùng sai Keystore, hệ điều hành Android và Google Play sẽ từ chối cài đặt đè do không khớp chữ ký số (App Signature).

---

## 3. Bộ 4 thông tin bắt buộc phải bảo mật và lưu trữ

Tuyệt đối lưu trữ cẩn thận 4 thông tin sau vào hệ thống quản lý mật mật (Password Manager, CI/CD Secrets, Vault) và không commit trực tiếp lên Git công khai:

1. **Tệp Keystore (`release.keystore` hoặc `my-upload-key.keystore`):**
   - Tệp nhị phân chứa chứng chỉ và cặp khóa ký số (Private Key). Nếu mất tệp này thì dù có mật khẩu cũng không thể ký ứng dụng.
2. **`STORE_PASSWORD`:**
   - Mật khẩu bảo vệ dùng để giải mã và mở tệp Keystore.
3. **`KEY_PASSWORD`:**
   - Mật khẩu bảo vệ riêng cho cặp khóa bên trong Keystore (với chuẩn PKCS12 hiện nay thường được cấu hình trùng với `STORE_PASSWORD`).
4. **`KEY_ALIAS`:**
   - Tên định danh (bí danh) của cặp khóa trong Keystore. Việc lưu sẵn Alias giúp cấu hình build Gradle (`build.gradle`) tự động mà không bị gián đoạn.

---

## 4. Tích hợp freeRASP (freerasp-react-native)

[freeRASP](https://www.talsec.app/) là thư viện RASP (Runtime Application Self-Protection) giúp bảo vệ ứng dụng React Native khỏi các mối đe dọa như: Root/Jailbreak, can thiệp mã bằng Frida/Xposed, chạy máy ảo, can thiệp chữ ký ứng dụng,...

### 4.1. Trích xuất `certificateHashes` từ Keystore

freeRASP yêu cầu cung cấp danh sách SHA-256 certificate hashes (dạng Base64) để phát hiện hành vi giả mạo chứng chỉ hoặc repackage ứng dụng.

- **Đối với Debug Keystore:**
  ```bash
  keytool -exportcert -alias androiddebugkey -keystore android/app/debug.keystore -storepass android | openssl sha256 -binary | openssl base64
  ```
  *Kết quả mẫu:* `+sYXRdwJA3hvue3mKpYrOZ9zSPC7b4mbgzJmdZEDO5w=`

- **Đối với Release Keystore:**
  ```bash
  keytool -exportcert -alias <your-key-alias> -keystore <path/to/release.keystore> -storepass <store-password> | openssl sha256 -binary | openssl base64
  ```

---

### 4.2. Cấu hình bảo mật

#### Cách 1: Functional Component (Sử dụng Hook `useFreeRasp` - Khuyên dùng)

Tích hợp trực tiếp tại file root của ứng dụng (ví dụ: `App.tsx`):

```tsx
import React from 'react';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { useFreeRasp } from 'freerasp-react-native';
import { AppNavigator } from './navigation/Navigator';

// 1. Cấu hình ứng dụng
const config = {
  androidConfig: {
    packageName: 'com.awesomeproject',
    // Hash chữ ký số trích xuất từ keystore (hỗ trợ hash của cả debug và release)
    certificateHashes: ['+sYXRdwJA3hvue3mKpYrOZ9zSPC7b4mbgzJmdZEDO5w='],
    supportedAlternativeStores: ['com.sec.android.app.samsungapps'],
  },
  iosConfig: {
    appBundleId: 'com.awesomeproject',
    appTeamId: 'your_team_ID',
  },
  watcherMail: 'your_email_address@example.com', // Nhận cảnh báo và báo cáo bảo mật từ Talsec Portal
  isProd: !__DEV__, // true: Production mode, false: Development/Testing mode
  killOnBypass: true,
};

// 2. Định nghĩa các hành vi khi phát hiện nguy cơ tấn công
const actions = {
  // --- Dùng chung Android & iOS ---
  privilegedAccess: () => console.log('[freeRASP] Privileged Access / Root / Jailbreak detected'),
  debug: () => console.log('[freeRASP] Debugger attached'),
  simulator: () => console.log('[freeRASP] Emulator / Simulator detected'),
  appIntegrity: () => console.log('[freeRASP] App integrity compromised (Repackaged)'),
  unofficialStore: () => console.log('[freeRASP] Installed from unofficial store'),
  hooks: () => console.log('[freeRASP] Hook framework detected (Frida, Xposed, Substrate)'),
  deviceBinding: () => console.log('[freeRASP] Device binding issue'),
  secureHardwareNotAvailable: () => console.log('[freeRASP] Secure hardware not available'),
  systemVPN: () => console.log('[freeRASP] System VPN detected'),
  passcode: () => console.log('[freeRASP] Device passcode / Lock screen not set'),
  screenshot: () => console.log('[freeRASP] Screenshot captured'),
  screenRecording: () => console.log('[freeRASP] Screen recording detected'),
  timeSpoofing: () => console.log('[freeRASP] System time altered / Spoofed'),

  // --- Riêng Android ---
  obfuscationIssues: () => console.log('[freeRASP] Obfuscation issue (ProGuard/R8)'),
  devMode: () => console.log('[freeRASP] Developer mode is ON'),
  adbEnabled: () => console.log('[freeRASP] ADB debugging enabled'),
  multiInstance: () => console.log('[freeRASP] Dual app / Multi-instance detected'),
  locationSpoofing: () => console.log('[freeRASP] Fake location / Mock location detected'),
  unsecureWifi: () => console.log('[freeRASP] Connected to unsecure Wi-Fi network'),
  automation: () => console.log('[freeRASP] Automation / Accessibility tool abuse detected'),
  bootloader: () => console.log('[freeRASP] Unlocked bootloader detected'),

  // --- Riêng iOS ---
  deviceID: () => console.log('[freeRASP] Device ID spoofing detected'),
};

const raspExecutionStateActions = {
  allChecksFinished: () => {
    console.log('[freeRASP] All security checks have finished.');
  },
};

export default function App() {
  // Kích hoạt RASP listener
  useFreeRasp(config, actions, raspExecutionStateActions);

  return (
    <SafeAreaProvider>
      <AppNavigator />
    </SafeAreaProvider>
  );
}
```

---

#### Cách 2: Class Component (Sử dụng `talsecStart`)

Nếu dự án dùng Class Component, có thể khởi động freeRASP trong `componentDidMount`:

```tsx
import React, { Component } from 'react';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { talsecStart, setThreatListeners } from 'freerasp-react-native';
import { AppNavigator } from './navigation/Navigator';

export default class App extends Component {
  async componentDidMount() {
    // 1. Gắn các callback xử lý threat
    await setThreatListeners(actions);

    // 2. Bắt đầu phiên kiểm tra của Talsec
    const response = await talsecStart(config);
    console.log('[freeRASP] Started:', response);
  }

  render() {
    return (
      <SafeAreaProvider>
        <AppNavigator />
      </SafeAreaProvider>
    );
  }
}
```

---

### 4.3. Tài liệu tham khảo

- 📖 [Tài liệu chính thức freeRASP cho React Native (Talsec Docs)](https://docs.talsec.app/freerasp/freerasp/integration/react-native)
- 📌 [freeRASP alternative: Initialize in a Class Component](https://docs.talsec.app/freerasp/freerasp/integration/react-native#alternative-initialize-freerasp-in-a-class-component)