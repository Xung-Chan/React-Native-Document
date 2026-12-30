# Hướng dẫn cấu hình Đa môi trường (Multi-Environment) với react-native-config

Tài liệu này hướng dẫn chi tiết từng bước thiết lập cấu hình đa môi trường (DEV, PRODUCTION,...) cho dự án React Native (Android) dựa trên `react-native-config` và Gradle Product Flavors.

---

## 📋 Mục lục
1. [Tổng quan kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Bước 1: Tạo các file môi trường (.env)](#bước-1-tạo-các-file-môi-trường-env)
3. [Bước 2: Cấu hình Gradle Properties](#bước-2-cấu-hình-gradle-properties)
4. [Bước 3: Cấu hình android/app/build.gradle](#bước-3-cấu-hình-androidappbuildgradle)
5. [Bước 4: Cập nhật scripts trong package.json](#bước-4-cập-nhật-scripts-trong-packagejson)
6. [Bước 5: Sử dụng biến môi trường trong JavaScript/TypeScript](#bước-5-sử-dụng-biến-môi-trường-trong-javascripttypescript)
7. [Các lưu ý quan trọng & Khắc phục sự cố (Troubleshooting)](#các-lưu-ý-quan-trọng--khắc-phục-sự-cố-troubleshooting)

---

## 1. Tổng quan kiến trúc

Hệ thống quản lý môi trường hoạt động theo chu trình:
```
[.env.dev / .env.production]
          ↓ (Được map bởi project.ext.envConfigFiles)
[react-native-config (dotenv.gradle)]
          ↓ (Nạp vào BuildConfig & Android Resources)
[Native Android (Java/Kotlin)]
          ↓ (Bridge)
[React Native JS/TS (Config.MY_VAR)]
```

| Môi trường | File ENV | Product Flavor | Application ID | Tên hiển thị App |
| :--- | :--- | :--- | :--- | :--- |
| **DEV** | `.env.dev` | `dev` | `xungchan.ekyccore.example` *(hoặc `.dev`)* | `[DEV] eKYC Core Example` |
| **PROD** | `.env.production` | `production` | `xungchan.ekyccore.example` | `eKYC Core Example` |

---

## Bước 1: Tạo các file môi trường (.env)

Tạo các file tương ứng trong thư mục gốc của dự án (`example/`):

### 📄 `example/.env.dev`
```properties
APP_ID_BASE=xungchan.ekyccore.example
APP_ID_SUFFIX_DEV=.dev
BASE_URL=https://dev.com
OAUTH_SESSION_ID=
ACCESS_TOKEN=
EKYC_TRANSACTION_ID=
```

### 📄 `example/.env.production`
```properties
APP_ID_BASE=xungchan.ekyccore.example
APP_ID_SUFFIX_DEV=
BASE_URL=https://prod.com
OAUTH_SESSION_ID=
ACCESS_TOKEN=
EKYC_TRANSACTION_ID=
```

> **Lưu ý:** Khuyến nghị thêm các file `.env*` chứa thông tin nhạy cảm vào `.gitignore` (chỉ commit file mẫu `.env.example`).

---

## Bước 2: Cấu hình Gradle Properties

Mở file `android/gradle.properties` và bổ sung các biến toàn cục cho Gradle:

### 📄 `example/android/gradle.properties`
```properties
# App Package ID Configuration
APP_ID_BASE=xungchan.ekyccore.example
APP_ID_SUFFIX_DEV=.dev
```

*Lợi ích:* Giúp Gradle phân giải được biến `${APP_ID_BASE}` ngay cả trước khi chạy script nạp env.

---

## Bước 3: Cấu hình android/app/build.gradle

File `example/android/app/build.gradle` là nơi quan trọng nhất cần cấu hình đúng thứ tự:

### 3.1. Đặt `envConfigFiles` lên ĐẦU TIÊN (Trước khi apply `dotenv.gradle`)
> ⚠️ **CỰC KỲ QUAN TRỌNG:** Phải khai báo `project.ext.envConfigFiles` **trước** dòng `apply from: .../dotenv.gradle`. Nếu khai báo phía sau, `dotenv.gradle` sẽ chạy trước và không tìm thấy file cấu hình!

```groovy
// 1. Khai báo map giữa Flavor và File Env
project.ext.envConfigFiles = [
    dev       : ".env.dev",
    production: ".env.production"
]
// File mặc định dự phòng khi chạy các task chung (clean, tasks, codegen,...)
project.ext.defaultEnvFile = ".env.dev"

apply plugin: "com.android.application"
apply plugin: "org.jetbrains.kotlin.android"
apply plugin: "com.facebook.react"

// 2. Apply script đọc env của react-native-config
apply from: project(':react-native-config').projectDir.getPath() + "/dotenv.gradle"
```

### 3.2. Cấu hình `debuggableVariants` trong khối `react {}`
Khi thêm flavor (như `dev`), variant debug trở thành `devDebug`. Cần thêm vào `debuggableVariants` để Gradle không đóng gói bundle tĩnh offline lúc dev:

```groovy
react {
    // Cho phép devDebug kết nối trực tiếp với Metro Server (Hot Reload)
    debuggableVariants = ["devDebug"]

    //Trỏ cấu hình về node_modules trong workspace
    /* Hermes Commands */
    // The hermes compiler command to run. By default it is 'hermesc'
    // hermesCommand = "$rootDir/my-custom-hermesc/bin/hermesc"
    hermesCommand = "../../node_modules/hermes-compiler/hermesc/%OS-BIN%/hermesc"

    /* Autolinking */
    autolinkLibrariesWithApp()
}
```

### 3.3. Cấu hình `productFlavors`
Trong khối `android {}`, thêm `flavorDimensions` và các `productFlavors`:

```groovy
android {
    ...
    namespace "xungchan.ekyccore.example"
    
    defaultConfig {
        applicationId "${APP_ID_BASE}"
        minSdkVersion rootProject.ext.minSdkVersion
        targetSdkVersion rootProject.ext.targetSdkVersion
        versionCode 1
        versionName "1.0"
        //Định nghĩa nơi chứa file BuildConfig.java của ứng dụng.
        resValue "string", "build_config_package", "xungchan.ekyccore.example" 

    }

    flavorDimensions "env"
    productFlavors {
        dev {
            dimension "env"
            // Trường hợp 1: Dùng chung ID (cài đè trực tiếp app cũ)
            applicationId "${APP_ID_BASE}"
            // Trường hợp 2: Muốn cài song song với Prod (dùng thêm --appIdSuffix=dev khi chạy)
            // applicationId "${APP_ID_BASE}${APP_ID_SUFFIX_DEV}"
            
            signingConfig signingConfigs.debug
            resValue "string", "app_name", "[DEV] eKYC Core Example"
        }
        production {
            dimension "env"
            applicationId "${APP_ID_BASE}"
            signingConfig signingConfigs.release
            resValue "string", "app_name", "eKYC Core Example"
        }
    }
    ...
}
```

---

## Bước 4: Cập nhật scripts trong package.json

Thêm các scripts tiện ích vào `example/package.json` để chạy từng môi trường nhanh chóng:

```json
"scripts": {
  "start": "react-native start --port 8083 --reset-cache",
  
  "android": "react-native run-android --no-packager --port 8083 --mode=devDebug",
  "android:dev": "react-native run-android --no-packager --port 8083 --mode=devDebug",
  "android:prod": "react-native run-android --no-packager --port 8083 --mode=productionDebug",
  
  "build:android:dev": "cd android && ./gradlew assembleDevRelease",
  "build:android:prod": "cd android && ./gradlew assembleProductionRelease"
}
```

> **Mẹo nếu dùng suffix `.dev` (`applicationId` khác):** Thêm flag `--appIdSuffix=dev` vào lệnh chạy để React Native CLI biết mở đúng app:
> `"android:dev": "react-native run-android --no-packager --port 8083 --mode=devDebug --appIdSuffix=dev"`

---

## Bước 5: Sử dụng biến môi trường trong JavaScript/TypeScript

Trong mã nguồn React Native, import `Config` từ `react-native-config`:

```tsx
import Config from 'react-native-config';

console.log('Current API Base URL:', Config.BASE_URL);
console.log('App ID Base:', Config.APP_ID_BASE);

// Ví dụ tạo instance Axios
import axios from 'axios';

export const apiClient = axios.create({
  baseURL: Config.BASE_URL,
  timeout: 15000,
});
```

---

## Các lưu ý quan trọng & Khắc phục sự cố (Troubleshooting)

### 1. Lỗi: `Config.MY_VAR` trả về `undefined`
- **Nguyên nhân:** Khối `project.ext.envConfigFiles` bị đặt bên dưới dòng `apply from: .../dotenv.gradle`.
- **Giải pháp:** Đưa `project.ext.envConfigFiles` lên trước dòng `apply from: .../dotenv.gradle` và chạy `./gradlew clean` rồi build lại.

### 2. Lỗi: `*** Missing .env file ****` khi chạy `./gradlew clean` hoặc build
- **Nguyên nhân:** Task Gradle chạy không có tên flavor (ví dụ task `clean`, `tasks`), `dotenv.gradle` không đoán được flavor nên fallback về tìm file `.env`.
- **Giải pháp:** Thêm dòng `project.ext.defaultEnvFile = ".env.dev"` ngay bên dưới `project.ext.envConfigFiles`.

### 3. Lỗi: `Activity class {.../MainActivity} does not exist` khi chạy `run-android`
- **Nguyên nhân:** Flavor của bạn có hậu tố (ví dụ `applicationId "com.example.dev"`), nhưng React Native CLI mặc định lại gọi `adb shell am start` với ID gốc trong `defaultConfig`.
- **Giải pháp:** Thêm `--appIdSuffix=dev` vào lệnh `react-native run-android`.

### 4. Thay đổi biến trong file `.env` nhưng trong code không cập nhật
- **Nguyên nhân:** Native build cache của Gradle và Metro cache chưa được làm mới.
- **Giải pháp:** Chạy lại task tạo `BuildConfig` cho đúng variant (nhanh hơn nhiều so với `./gradlew clean`):
  1. Tạo lại `BuildConfig` từ file `.env` mới (cú pháp `generate<Flavor><BuildType>BuildConfig`):
     ```bash
     cd android && ./gradlew generateUatDebugBuildConfig && cd ..
     ```
  2. Rebuild / chạy lại app: `npm run android`
