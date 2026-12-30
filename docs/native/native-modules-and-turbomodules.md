# 📱 React Native — Native Modules & TurboModules Guide

Tài liệu hướng dẫn chi tiết cách xây dựng **Native Module** (Legacy Architecture) và **Turbo Native Module** (New Architecture), cũng như tích hợp các **Native SDK bên thứ ba** (`.aar` / `.jar`) vào ứng dụng React Native (Android).

---

## 📑 Mục Lục
- [📱 React Native — Native Modules \& TurboModules Guide](#-react-native--native-modules--turbomodules-guide)
  - [📑 Mục Lục](#-mục-lục)
  - [I. Tổng quan Kiến trúc](#i-tổng-quan-kiến-trúc)
    - [1. Compile Flow](#1-compile-flow)
      - [1. Bước 1: React Native Codegen chạy đầu tiên](#1-bước-1-react-native-codegen-chạy-đầu-tiên)
      - [2. Bước 2: Kotlin Compiler (`kotlinc`) biên dịch mã nguồn Android](#2-bước-2-kotlin-compiler-kotlinc-biên-dịch-mã-nguồn-android)
      - [3. Bước 3: C++ Compiler (CMake / Android NDK) biên dịch Glue Code](#3-bước-3-c-compiler-cmake--android-ndk-biên-dịch-glue-code)
      - [4. Bước 4: Autolinking tự động tạo `PackageList.java`](#4-bước-4-autolinking-tự-động-tạo-packagelistjava)
      - [5. Bước 5: Metro Bundler đóng gói JavaScript](#5-bước-5-metro-bundler-đóng-gói-javascript)
    - [2. Runtime Flow](#2-runtime-flow)
      - [1. Bước chuẩn bị lúc App Startup (Bootstrap)](#1-bước-chuẩn-bị-lúc-app-startup-bootstrap)
      - [2. Khi JavaScript chạy dòng `TurboModuleRegistry.getEnforcing('EkycCore')`](#2-khi-javascript-chạy-dòng-turbomoduleregistrygetenforcingekyccore)
      - [3. Tìm Module trong Package](#3-tìm-module-trong-package)
      - [4. Bọc thành C++ JSI HostObject và trả về cho JS](#4-bọc-thành-c-jsi-hostobject-và-trả-về-cho-js)
    - [3. Kiến trúc trong một Module](#3-kiến-trúc-trong-một-module)
  - [II. Cách 1: Turbo Native Module (New Architecture - JSI \& Codegen) **Recommended**](#ii-cách-1-turbo-native-module-new-architecture---jsi--codegen-recommended)
    - [1. Định nghĩa Spec trong TypeScript (Contract Layer)](#1-định-nghĩa-spec-trong-typescript-contract-layer)
    - [2. Cấu hình Codegen trong package.json](#2-cấu-hình-codegen-trong-packagejson)
    - [3. Chạy lệnh sinh Codegen Schema](#3-chạy-lệnh-sinh-codegen-schema)
    - [4. Viết Native Module Class (Kotlin)](#4-viết-native-module-class-kotlin)
    - [5. Tạo Turbo Package (BaseReactPackage)](#5-tạo-turbo-package-basereactpackage)
    - [6. Đăng ký Turbo Package vào MainApplication.kt](#6-đăng-ký-turbo-package-vào-mainapplicationkt)
    - [7. Sử dụng TurboModule trong TypeScript](#7-sử-dụng-turbomodule-trong-typescript)
  - [III. Cách 2: Native Module Truyền Thống (Legacy Architecture - Bridge)](#iii-cách-2-native-module-truyền-thống-legacy-architecture---bridge)
    - [1. Tạo Module Class (Kotlin)](#1-tạo-module-class-kotlin)
    - [2. Đăng ký Module qua ReactPackage](#2-đăng-ký-module-qua-reactpackage)
    - [3. Khai báo Package vào MainApplication.kt](#3-khai-báo-package-vào-mainapplicationkt)
    - [4. Gọi Native Module trong TypeScript / JavaScript](#4-gọi-native-module-trong-typescript--javascript)
  - [IV. Tích Hợp Native SDK Bên Thứ Ba (.aar / .jar)](#iv-tích-hợp-native-sdk-bên-thứ-ba-aar--jar)
    - [Bước 1: Đặt file .aar vào thư mục libs](#bước-1-đặt-file-aar-vào-thư-mục-libs)
    - [Bước 2: Cấu hình dependencies trong build.gradle.kts](#bước-2-cấu-hình-dependencies-trong-buildgradlekts)
    - [Bước 3: Cấu hình noCompress cho Asset Resource](#bước-3-cấu-hình-nocompress-cho-asset-resource)
  - [V. Native Package Trong SuperApp](#v-native-package-trong-superapp)
    - [Bước 1: Khởi tạo Package bằng CLI](#bước-1-khởi-tạo-package-bằng-cli)
    - [Bước 2: Viết Logic Native \& Export ra TypeScript](#bước-2-viết-logic-native--export-ra-typescript)
    - [Bước 3:  Tích hợp vào Host App](#bước-3--tích-hợp-vào-host-app)
    - [Tiếp tục bước: 3. Chạy lệnh sinh Codegen Schema](#tiếp-tục-bước-3-chạy-lệnh-sinh-codegen-schema)
  - [VI. Giải Đáp Thắc Mắc \& Best Practices (Q\&A)](#vi-giải-đáp-thắc-mắc--best-practices-qa)
    - [1. Cơ chế TurboReactPackage / BaseReactPackage tối ưu hiệu năng như thế nào?](#1-cơ-chế-turboreactpackage--basereactpackage-tối-ưu-hiệu-năng-như-thế-nào)
    - [2. Quy tắc đặt tên (Spec, Codegen, Module)](#2-quy-tắc-đặt-tên-spec-codegen-module)
    - [3. Định nghĩa Interface \& TypeScript Type an toàn](#3-định-nghĩa-interface--typescript-type-an-toàn)
    - [4. Đối với kiến trúc viết trực tiếp native code vào trong host app thì ở mini app làm sao biết được native module tồn tại mà gọi? Nếu import chéo thì nó anti-pattern](#4-đối-với-kiến-trúc-viết-trực-tiếp-native-code-vào-trong-host-app-thì-ở-mini-app-làm-sao-biết-được-native-module-tồn-tại-mà-gọi-nếu-import-chéo-thì-nó-anti-pattern)
    - [5. Trong package native module có cần phải có android/app,android/app/build.gralde không](#5-trong-package-native-module-có-cần-phải-có-androidappandroidappbuildgralde-không)
    - [6. Package Native có thể dùng file aar bên ngoài không](#6-package-native-có-thể-dùng-file-aar-bên-ngoài-không)
    - [7. Cơ chế Metro Bundler tự động chọn file](#7-cơ-chế-metro-bundler-tự-động-chọn-file)
  - [Phụ thuộc vào nền tảng sử dụng Metro Bundler  quyết định  sẽ file  nạp file `.native.ts` hay `.ts`](#phụ-thuộc-vào-nền-tảng-sử-dụng-metro-bundler--quyết-định--sẽ-file--nạp-file-nativets-hay-ts)
  - [VII. Bảng So Sánh Legacy Module vs TurboModule](#vii-bảng-so-sánh-legacy-module-vs-turbomodule)

---

## I. Tổng quan Kiến trúc

```mermaid
graph LR
    subgraph Legacy ["Legacy Architecture (Bridge)"]
        JS1["JavaScript Thread"] <-->|"JSON Serialization (Async/Batch)"| Bridge["React Native Bridge"]
        Bridge <-->|"JSON Deserialization"| Native1["Native Modules (Java/Kotlin)"]
    end
    
    subgraph New ["New Architecture (TurboModules)"]
        JS2["JavaScript / TS Engine"] <-->|"JSI (Direct C++ Binding / Typed Memory)"| Native2["Turbo Native Module (Kotlin/C++)"]
    end
```

> **GHI CHÚ:**
> - **Legacy Native Module**: Giao tiếp qua Bridge bất đồng bộ bằng chuỗi JSON (chậm hơn, không type-safe giữa 2 runtime).
> - **Turbo Native Module**: Sử dụng **JSI (JavaScript Interface)** cho phép JS gọi trực tiếp C++/Native methods đồng bộ hoặc bất đồng bộ với kiểu dữ liệu tĩnh mạnh mẽ nhờ **Codegen**.

### 1. Compile Flow

#### 1. Bước 1: React Native Codegen chạy đầu tiên
- Gradle kích hoạt task `:generateCodegenArtifactsFromSchema`.
- **Đầu vào:** File TypeScript `NativeEkycCore.ts`.
- **Đầu ra tự động sinh trong thư mục build:**
  1. **File Java:** `NativeEkycCoreSpec.java`
     ```java
     public abstract class NativeEkycCoreSpec extends ReactContextBaseJavaModule implements TurboModule {
       public static final String NAME = "EkycCore";
       @ReactMethod public abstract void startEkyc(Promise promise);
       @ReactMethod public abstract void getResult(Promise promise);
     }
     ```
  2. **File C++ JNI:** `EkycCoreSpec-generated.cpp`
     ```cpp
     // C++ ánh xạ trực tiếp tên hàm JS 'startEkyc' thành con trỏ hàm JNI gọi Java
     methodMap_["startEkyc"] = MethodMetadata {0, __hostFunction_NativeEkycCoreSpecJSI_startEkyc};
     ```
  3. **File C++ JSI:** `TurboEkycCore.h` kế thừa `TurboModule`
  4. **File C++ JSI:** `TurboEkycCore.cpp` kế thừa `TurboEkycCore`


---

#### 2. Bước 2: Kotlin Compiler (`kotlinc`) biên dịch mã nguồn Android
- File `EkycCoreModule.kt` kế thừa `NativeEkycCoreSpec`:
  ```kotlin
  class EkycCoreModule(reactContext: ReactApplicationContext) : NativeEkycCoreSpec(reactContext) {
    override fun startEkyc(promise: Promise) { ... }
    override fun getResult(promise: Promise) { ... }
  }
  ```
- Trình biên dịch Kotlin kiểm tra bắt buộc bạn phải viết đủ thân hàm (implementation) cho `startEkyc` và `getResult`. Sau đó biên dịch thành file `.class` ➔ đóng gói thành `.dex` (Dalvik Executable) trong APK.

---

#### 3. Bước 3: C++ Compiler (CMake / Android NDK) biên dịch Glue Code
- Trình biên dịch C++ (`clang++`) biên dịch file `EkycCoreSpec-generated.cpp`.
- Đoạn mã C++ này tạo ra các con trỏ `jmethodID` để gọi đúng hàm `startEkyc(Lcom/facebook/react/bridge/Promise;)V` của Java thông qua **JNI**.
- Kết quả được build vào các thư viện native `.so` nằm trong APK.

---

#### 4. Bước 4: Autolinking tự động tạo `PackageList.java`
- React Native Gradle Plugin kiểm tra `package.json` của thư viện.
- Nó tự động sinh file `PackageList.java` trong app:
  ```java
  public ArrayList<ReactPackage> getPackages() {
    return new ArrayList<>(Arrays.<ReactPackage>asList(
      new MainReactPackage(mConfig),
      new com.ekyccore.EkycCorePackage() // 👈 Tự động thêm vào đây
    ));
  }
  ```
- Nhờ vậy, `EkycCorePackage.kt` được liên kết vào App mà lập trình viên không cần viết tay bất kỳ dòng cấu hình nào trong `MainApplication.kt`.

---

#### 5. Bước 5: Metro Bundler đóng gói JavaScript
- File `NativeEkycCore.ts` được Metro bundler đóng gói vào file `index.android.bundle` (hoặc bytecode Hermes `.hbc`).

---

>**🎯 Kết quả khi chuyển từ Compile-Time sang Runtime:**
>Khi ứng dụng khởi chạy:
>1. **`PackageList`** cung cấp đối tượng `EkycCorePackage` cho hệ thống.
>2. File C++ binary (`.so`) đã chứa sẵn bảng hàm **`methodMap_`** khớp đúng với spec trong TS.
>3. Khi JS gọi `getEnforcing('EkycCore')`, C++ và Java đã có sẵn đầy đủ "mối nối" (JNI + Spec) để giao tiếp với nhau ngay lập tức mà không gặp bất kỳ lỗi lệch kiểu dữ liệu nào.

### 2. Runtime Flow 

#### 1. Bước chuẩn bị lúc App Startup (Bootstrap)
- Khi app khởi chạy, file MainApplication.kt gọi `PackageList(this).packages`.
- File PackageList.java  (được sinh ra tự động bởi Autolinking) cung cấp danh sách tất cả các Package, bao gồm `new com.ekyccore.EkycCorePackage()`.
- Danh sách này được đăng ký vào **`TurboModuleManager`** của Android.

#### 2. Khi JavaScript chạy dòng `TurboModuleRegistry.getEnforcing('EkycCore')`
- JavaScript thực chất gọi hàm JSI toàn cục: `global.__turboModuleProxy('EkycCore')`.
- **Tầng C++ (JSI Engine):**
  - C++ `TurboModuleManager` nhận chuỗi `"EkycCore"`.
  - C++ kiểm tra trong cache xem module này đã được tạo trước đó chưa.
  - Nếu chưa, C++ dùng **JNI** gọi ngược lên hàm `getJavaModule("EkycCore")` của **`TurboModuleManager.java`**.

#### 3. Tìm Module trong Package
- `TurboModuleManager.java` duyệt danh sách các Package (đã nạp từ `PackageList`).
- Khi duyệt đến EkycCorePackage.kt:
  ```kotlin
  override fun getModule(name: String, reactContext: ReactApplicationContext): NativeModule? {
    return if (name == EkycCoreModule.NAME) { // "EkycCore"
      EkycCoreModule(reactContext) // 👈 Khởi tạo tại đây (Lazy loading)
    } else {
      null
    }
  }
  ```
- `EkycCoreModule` được khởi tạo và trả về cho `TurboModuleManager.java`.

#### 4. Bọc thành C++ JSI HostObject và trả về cho JS
- Đối tượng Java này được trả xuống tầng C++ qua JNI.
- C++ (thông qua Codegen C++ spec `NativeEkycCoreSpecJSI`) bọc đối tượng đó thành một **JSI HostObject** (chứa các con trỏ hàm C++ trỏ trực tiếp đến Native code).
- JSI trả thẳng object này về cho biến TypeScript `export default TurboModuleRegistry.getEnforcing<Spec>('EkycCore')`.



---

> **💡 2 điểm cốt lõi bạn cần lưu ý:**
>1. **Lazy Loading (Khởi tạo lười):** Module Native `EkycCoreModule` **chưa hề được tạo ra** khi mở app. Nó chỉ thực sự được `new EkycCoreModule()` đúng vào thời điểm dòng `TurboModuleRegistry.getEnforcing('EkycCore')` được gọi lần đầu tiên (  khi người dùng mở đến tính năng/màn hình có import thư viện eKYC ➔ file JS được nạp ➔ dòng getEnforcing('EkycCore') chạy ➔ Native Module mới được tạo.).
>2. **PackageList là kho đăng ký tĩnh lúc build/startup:** `PackageList` giúp React Native biết `EkycCorePackage` tồn tại, còn `TurboModuleManager` (C++/Java) là bộ điều phối tìm kiếm và nạp module lúc runtime.

---

### 3. Kiến trúc trong một Module

Để thiết lập cấu trúc code sạch (clean architecture), dễ dàng mở rộng và bảo trì, một Module nên được tổ chức rõ ràng theo mô hình phân lớp như sau:

*   **Lớp cầu nối (Spec Layer - `module.kt`):**
    *   **Vai trò:** Tiếp nhận các request từ phía JavaScript/TypeScript.
    *   **Nhiệm vụ:** Nhận request, thực hiện các bước validation đầu vào (kiểm tra kiểu dữ liệu, các tham số bắt buộc, null-safety) trước khi chuyển tiếp. Sau đó, nó gọi đến lớp Core Manager để xử lý logic nghiệp vụ thực tế.
*   **Lớp Core (Core Layer - `manager.kt`):**
    *   **Vai trò:** Xử lý toàn bộ logic nghiệp vụ (business logic) của module.
    *   **Nhiệm vụ:** Viết bằng Kotlin thuần (Pure Kotlin), độc lập tối đa khỏi React Native runtime (không trực tiếp thao tác với JSI/Bridge hay các kiểu dữ liệu của React Native như `ReadableMap`, `Promise` nếu không cần thiết). Lớp này được gọi từ `module.kt` để thực hiện tính toán hoặc gọi SDK native bên thứ ba.
*   **Lớp Dữ liệu (Data Layer):**
    *   **Nhiệm vụ:** Thực hiện việc chuyển đổi và ánh xạ dữ liệu (Data Mapping).
    *   **Chi tiết:** Chuyển đổi qua lại giữa định dạng dữ liệu nhận từ React Native (`ReadableMap`, `ReadableArray`) sang các class dữ liệu thuần native (Kotlin Data Class/POJO) để lớp Core Manager sử dụng, giúp code an toàn và tường minh hơn.

---

#### 🔄 Quy trình/Luồng hoạt động chuẩn (Best Practice Flows)

##### A. Luồng chính (Best Practice Flow cho các tác vụ dài/tác vụ nặng/Streaming)
Áp dụng cho các tính năng nặng hoặc chạy liên tục như camera stream, quét tài liệu, xử lý ảnh bằng AI (eKYC), nhận diện thực thể, v.v.

```mermaid
sequenceDiagram
    autonumber
    participant UI as UI Component (TS)
    participant Spec as Native Spec / Module (module.kt)
    participant Core as Core Manager (manager.kt)
    
    rect rgb(240, 245, 255)
        Note over UI, Core: Luồng chính: Tác vụ nặng & Đọc/Ghi luồng dữ liệu (Stream)
        UI->>Spec: Export component UI linh hoạt & Gọi hàm Native qua Spec
        Spec->>Spec: Validate input đầu vào
        Spec->>Core: Gọi hàm xử lý logic nghiệp vụ
        Note over Core: Thực hiện logic nặng / SDK / Camera...
        Core->>UI: Phát sự kiện kèm data (qua RCTDeviceEventEmitter)
        UI->>UI: Lắng nghe sự kiện (Listener) & Cập nhật State để thay đổi UI
    end
```

**Các bước cụ thể:**
1. **Export Component TS:** Thư viện export một React Native Component (hoặc Custom Hook) linh hoạt về giao diện (UI) để ứng dụng tích hợp có thể tùy biến CSS/layout từ phía JavaScript/TypeScript.
2. **Gọi Native Module qua Spec:** Component UI gọi đến Native Module thông qua file Spec (đã Codegen) đến `module.kt` xử lý.
3. **Chuyển tiếp Core Manager:** `module.kt` tiếp nhận request, kiểm tra đầu vào hợp lệ và gọi tiếp đến Core `manager.kt` xử lý logic.
4. **Phát Event ngược lại:** `manager.kt` thực hiện các tác vụ nặng (nhập dữ liệu, quét camera, SDK). Trong hoặc sau khi xử lý xong, nó không dùng Promise trả trực tiếp mà emit (phát) các sự kiện kèm dữ liệu thông qua `RCTDeviceEventEmitter` (hoặc `DeviceEventEmitter`) về cho JS.
5. **UI lắng nghe & cập nhật:** UI Component (ở phía JS/TS) sử dụng listener để lắng nghe các event được emit từ native module và cập nhật state phù hợp để thay đổi giao diện trực quan cho người dùng.

##### B. Luồng phụ (Đối với các tác vụ nhẹ, trả kết quả tức thì)
Áp dụng cho các tác vụ không tốn nhiều tài nguyên hoặc thời gian chờ đợi (không phải datastreaming), ví dụ như lấy thông tin cấu hình, kiểm tra trạng thái phần cứng, lấy đường dẫn lưu trữ, v.v.

```mermaid
sequenceDiagram
    autonumber
    participant UI as UI Component (TS)
    participant Spec as Native Spec / Module (module.kt)
    participant Core as Core Manager (manager.kt)
    
    rect rgb(255, 245, 240)
        Note over UI, Core: Luồng phụ: Tác vụ nhẹ & Trả về tức thì (Sync/Promise)
        UI->>Spec: Gọi hàm qua Spec
        Spec->>Core: Gọi xử lý logic
        Core->>Spec: Xử lý xong -> Trả kết quả về
        Spec->>UI: Return kết quả qua Promise (Resolve/Reject)
    end
```

**Các bước cụ thể:**
* **4.1.** Core `manager.kt` sau khi hoàn thành xử lý logic nghiệp vụ sẽ return trực tiếp kết quả (hoặc callback đồng bộ) về cho lớp cầu nối `module.kt`.
* **4.2.** Lớp cầu nối `module.kt` nhận được kết quả sẽ return (resolve/reject) về cho phía JavaScript thông qua `Promise`.

---

## II. Cách 1: Turbo Native Module (New Architecture - JSI & Codegen) **Recommended**

Áp dụng cho React Native New Architecture: Type-safe, khởi tạo theo yêu cầu (lazy-loaded), hiệu năng vượt trội.

### 1. Định nghĩa Spec trong TypeScript (Contract Layer)
Quy tắc đặt tên file: `Native<ModuleName>.ts` (Bắt buộc phải có tiền tố `Native`).

📍 `specs/NativeEkycRegister.ts`:
```ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface Spec extends TurboModule {
  startEkyc(): Promise<string>;
  getResult(): Promise<string>;
}

export default TurboModuleRegistry.getEnforcing<Spec>('EkycRegister');
```

> [!TIP]
> `TurboModuleRegistry.getEnforcing<Spec>('ModuleName')` sẽ ném lỗi ngay khi runtime nếu module chưa được cài đặt native đúng, giúp debug dễ dàng hơn so với `NativeModules.<Name>`.

---

### 2. Cấu hình Codegen trong package.json
Khai báo cấu hình codegen để React Native biết thư mục chứa Spec files.

📍 `package.json`:
```json
{
  "name": "your-app",
  "version": "1.0.0",
  "codegenConfig": {
    "name": "EkycRegisterSpec",
    "type": "modules",
    "jsSrcsDir": "specs"
  }
}
```

---

### 3. Chạy lệnh sinh Codegen Schema
Chạy Gradle task để generate ra các interface C++ / Java / Kotlin:

```bash
cd android
./gradlew generateCodegenArtifactsFromSchema
```

> [!NOTE]
> Sau khi chạy xong, lớp trừu tượng `NativeEkycModuleSpec` sẽ được tự động sinh ra trong `android/app/build/generated/source/codegen/`.

---

### 4. Viết Native Module Class (Kotlin)
Kế thừa trực tiếp từ class abstract được Codegen sinh ra (`NativeEkycModuleSpec`).

📍 `android/app/src/main/java/com/yourapp/EkycRegisterModule.kt`:
```kotlin
package com.yourapp

import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.yourapp.codegen.NativeEkycRegisterSpec

class EkycRegisterModule(reactContext: ReactApplicationContext) : NativeEkycRegisterSpec(reactContext) {

    override fun getName(): String = NAME

    override fun startEkyc(promise: Promise) {
        try {
            // TODO: Gọi logic SDK hoặc mở Activity eKYC
            promise.resolve("EKYC_STARTED_SUCCESS")
        } catch (e: Exception) {
            promise.reject("EKYC_ERROR", e.message, e)
        }
    }

    override fun getResult(promise: Promise) {
        promise.resolve("{\"status\": \"VERIFIED\", \"score\": 0.98}")
    }

    companion object {
        const val NAME = "EkycModule"
    }
}
```

---

### 5. Tạo Turbo Package (BaseReactPackage)
Sử dụng `BaseReactPackage` để hỗ trợ **Lazy Loading** (chỉ khởi tạo Module khi JS gọi đến).

📍 `android/app/src/main/java/com/yourapp/EkycRegisterPackage.kt`:
```kotlin
package com.yourapp

import com.facebook.react.BaseReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.module.model.ReactModuleInfo
import com.facebook.react.module.model.ReactModuleInfoProvider

class EkycRegisterPackage : BaseReactPackage() {

    override fun getModule(
        name: String,
        reactContext: ReactApplicationContext
    ): NativeModule? {
        return if (name == EkycModule.NAME) {
            EkycRegisterModule(reactContext)
        } else {
            null
        }
    }

    override fun getReactModuleInfoProvider() = ReactModuleInfoProvider {
        mapOf(
            EkycRegisterModule.NAME to ReactModuleInfo(
                name = EkycRegisterModule.NAME,
                className = EkycRegisterModule::class.java.name,
                canOverrideExistingModule = false,
                needsEagerInit = false,
                isCxxModule = false,
                isTurboModule = true
            )
        )
    }
}
```

---

### 6. Đăng ký Turbo Package vào MainApplication.kt

📍 `android/app/src/main/java/com/yourapp/MainApplication.kt`:
```kotlin
package com.yourapp

import android.app.Application
import com.facebook.react.PackageList
import com.facebook.react.ReactApplication
import com.facebook.react.ReactHost
import com.facebook.react.defaults.DefaultReactHost.getDefaultReactHost
import com.facebook.react.defaults.DefaultNewArchitectureEntryPoint.loadReactNative

class MainApplication : Application(), ReactApplication {

    override val reactHost: ReactHost by lazy {
        getDefaultReactHost(
            context = applicationContext,
            packageList = PackageList(this).packages.apply {
                // Đăng ký Turbo Package:
                add(EkycRegisterPackage())
            },
        )
    }

    override fun onCreate() {
        super.onCreate()
        loadReactNative(this)
    }
}
```

---

### 7. Sử dụng TurboModule trong TypeScript

📍 `src/features/ekyc/useEkyc.ts`:
```ts
import EkycRegisterModule from '../../specs/NativeEkycRegister';

export const startEkycFlow = async () => {
  try {
    const status = await EkycRegisterModule.startEkyc();
    console.log('eKYC Status:', status);

    const result = await EkycModule.getResult();
    return JSON.parse(result);
  } catch (error) {
    console.error('Failed to start eKYC:', error);
    throw error;
  }
};
```

---

## III. Cách 2: Native Module Truyền Thống (Legacy Architecture - Bridge)

Dành cho các dự án dùng kiến trúc cũ (Bridge) hoặc muốn tạo nhanh module đơn giản không cần Codegen.

### 1. Tạo Module Class (Kotlin)
Tạo class kế thừa `ReactContextBaseJavaModule`, định nghĩa `getName()` và các method công khai đánh dấu bằng `@ReactMethod`.

📍 `android/app/src/main/java/com/yourapp/CalendarModule.kt`:
```kotlin
package com.yourapp

import android.util.Log
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.ReactContextBaseJavaModule
import com.facebook.react.bridge.ReactMethod
import com.facebook.react.bridge.Promise

class CalendarModule(reactContext: ReactApplicationContext) : ReactContextBaseJavaModule(reactContext) {

    // Tên module sẽ được expose sang JS/TS: NativeModules.CalendarModule
    override fun getName(): String = "CalendarModule"

    @ReactMethod
    fun createCalendarEvent(name: String, location: String) {
        Log.d("CalendarModule", "Create event called with name: $name and location: $location")
    }

    // Ví dụ method trả về Promise
    @ReactMethod
    fun getDeviceModel(promise: Promise) {
        try {
            val model = android.os.Build.MODEL
            promise.resolve(model)
        } catch (e: Exception) {
            promise.reject("ERR_DEVICE", e.message, e)
        }
    }
}
```

---

### 2. Đăng ký Module qua ReactPackage
Tạo class kế thừa `ReactPackage` để gom nhóm các Native Modules và View Managers.

📍 `android/app/src/main/java/com/yourapp/MyAppPackage.kt`:
```kotlin
package com.yourapp

import android.view.View
import com.facebook.react.ReactPackage
import com.facebook.react.bridge.NativeModule
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.uimanager.ReactShadowNode
import com.facebook.react.uimanager.ViewManager

class MyAppPackage : ReactPackage {

    override fun createViewManagers(
        reactContext: ReactApplicationContext
    ): List<ViewManager<*, *>> = emptyList()

    override fun createNativeModules(
        reactContext: ReactApplicationContext
    ): List<NativeModule> = listOf(
        CalendarModule(reactContext)
    )
}
```

---

### 3. Khai báo Package vào MainApplication.kt
Đăng ký `MyAppPackage` vào danh sách packages của ứng dụng.

📍 `android/app/src/main/java/com/yourapp/MainApplication.kt`:
```kotlin
package com.yourapp

import android.app.Application
import com.facebook.react.PackageList
import com.facebook.react.ReactApplication
import com.facebook.react.ReactHost
import com.facebook.react.defaults.DefaultReactHost.getDefaultReactHost
import com.facebook.react.ReactNativePackage
import com.facebook.react.defaults.DefaultNewArchitectureEntryPoint.loadReactNative

class MainApplication : Application(), ReactApplication {

    override val reactHost: ReactHost by lazy {
        getDefaultReactHost(
            context = applicationContext,
            packageList = PackageList(this).packages.apply {
                // Đăng ký thủ công package tại đây:
                add(MyAppPackage())
            },
        )
    }

    override fun onCreate() {
        super.onCreate()
        loadReactNative(this)
    }
}
```

---

### 4. Gọi Native Module trong TypeScript / JavaScript

📍 `src/native/CalendarModule.ts`:
```ts
import { NativeModules } from 'react-native';

interface CalendarModuleInterface {
  createCalendarEvent(name: String, location: string): void;
  getDeviceModel(): Promise<string>;
}

const { CalendarModule } = NativeModules;

export default CalendarModule as CalendarModuleInterface;
```

**Sử dụng trong Component:**
```tsx
import React from 'react';
import { Button, View } from 'react-native';
import CalendarModule from './src/native/CalendarModule';

export const CalendarScreen = () => {
  const handleCreateEvent = () => {
    CalendarModule.createCalendarEvent('Team Meeting', 'Room 101');
  };

  const handleGetModel = async () => {
    const model = await CalendarModule.getDeviceModel();
    console.log('Device Model:', model);
  };

  return (
    <View>
      <Button title="Create Event" onPress={handleCreateEvent} />
      <Button title="Get Device Model" onPress={handleGetModel} />
    </View>
  );
};
```

---


## IV. Tích Hợp Native SDK Bên Thứ Ba (.aar / .jar)

Khi tích hợp các thư viện nhúng Android (như eKYC SDK, Face Recognition SDK, QR Code Scanner) dưới dạng file đóng gói sẵn (`.aar` hoặc `.jar`).

### Bước 1: Đặt file .aar vào thư mục libs
Tạo thư mục `libs` tại đường dẫn `android/app/libs/`:

```
android/
  ├── app/
  │   ├── libs/
  │   │   ├── ekyc_sdk-release-v3.6.6.aar
  │   │   └── scanqr_ic_sdk-release-v1.0.6.aar
  │   ├── src/
  │   └── build.gradle.kts
```

---

### Bước 2: Cấu hình dependencies trong build.gradle.kts
📍 `android/app/build.gradle.kts`:

```kotlin
dependencies {
    // 1. Nhúng trực tiếp từng file .aar / .jar
    implementation(files("libs/ekyc_sdk-release-v3.6.6.aar"))
    implementation(files("libs/scanqr_ic_sdk-release-v1.0.6.aar"))

    // Hoặc nhúng toàn bộ file trong thư mục libs:
    // implementation(fileTree(mapOf("dir" to "libs", "include" to listOf("*.aar", "*.jar"))))

    // 2. Thêm các thư viện phụ thuộc của SDK (nếu SDK yêu cầu)
    implementation("androidx.camera:camera-core:1.3.1")
    implementation("androidx.camera:camera-camera2:1.3.1")
    implementation("androidx.camera:camera-lifecycle:1.3.1")
    implementation("androidx.camera:camera-view:1.3.1")
}
```

---

### Bước 3: Cấu hình noCompress cho Asset Resource
Nếu SDK đi kèm file AI model/weights (`.bic`, `.tflite`, `.onnx`, `.bin`), cần vô hiệu hóa nén file trong APK để SDK có thể load trực tiếp từ bộ nhớ:

📍 `android/app/build.gradle.kts`:
```kotlin
android {
    // ...
    androidResources {
        noCompress += ["bic", "tflite", "onnx", "bin"]
    }
}
```

---

## V. Native Package Trong SuperApp
### Bước 1: Khởi tạo Package bằng CLI

Chúng ta sẽ sử dụng công cụ create-react-native-library để tự động sinh ra các cấu hình chuẩn xác nhất cho Native Module.

Mở Terminal tại thư mục gốc (root) của dự án Monorepo và chạy lệnh sau (Ví dụ tạo module tên là ekyc-core):
```cmd
npx create-react-native-library@latest packages/ekyc-core
```

Cấu trúc thư mục được tạo ra:
```
packages/ekyc-core/
├── android/                  # Mã nguồn Kotlin/Java cho Android
│   ├── build.gradle          # File cấu hình thư viện (Đã bàn ở bài trước)
│   └── src/main/java/...     # File code Kotlin chính
├── ios/                      # Mã nguồn Swift/Objective-C cho iOS
│   ├── NativeEkycCore.swift 
│   └── NativeEkycCore.podspec # Bản đồ liên kết cho iOS
├── src/                      # Thế giới JavaScript/TypeScript
│   └── index.tsx             # Nơi export các hàm ra cho React Native dùng
├── package.json              # Chứa tên "@superapp/native-device-core"
└── react-native.config.js    # Báo cho RN biết đây là một Native Module
```
### Bước 2: Viết Logic Native & Export ra TypeScript
```ts
import EkycCore from './NativeEkycCore';

export function startEkyc(): Promise<string> {
  return EkycCore.startEkyc();
}

export function getResult(): Promise<string> {
  return EkycCore.getResult();
}

```

### Bước 3:  Tích hợp vào Host App 
```js
"dependencies": {
  "@superapp/ekyc-core": "workspace:*"
}
```
### [Tiếp tục bước: 3. Chạy lệnh sinh Codegen Schema](#3-chạy-lệnh-sinh-codegen-schema)

> **LƯU Ý:** 
>
> Cách chuẩn để Dev Native Code trên Android Studio
> Để có đầy đủ Autocomplete (gợi ý code), kiểm tra lỗi, nhận diện NativeEkycCoreSpec, nhận diện SDK .aar và Debug trực tiếp:
>
> 👉 Mở thư mục Android của Host App: `apps/host-app/android`
>
>1. Trong Android Studio $\rightarrow$ Chọn File > Open...
>2. Trỏ đường dẫn đến thư mục:
>`D:\SourceCode\SuperAppShowcase\apps\host-app\android`
>3. Chờ Android Studio tiến hành Gradle Sync.



## VI. Giải Đáp Thắc Mắc & Best Practices (Q&A)

### 1. Cơ chế TurboReactPackage / BaseReactPackage tối ưu hiệu năng như thế nào?
- **Legacy `ReactPackage`**: Tất cả module trong danh sách `createNativeModules()` đều bị **khởi tạo đồng loạt (Eager Initialization)** ngay khi ứng dụng vừa khởi động, dù người dùng chưa sử dụng tính năng đó.
- **`BaseReactPackage` / `TurboReactPackage`**: Áp dụng cơ chế **Lazy Initialization**. 
  - Chỉ khi phía JavaScript thực sự gọi `TurboModuleRegistry.get('EkycModule')`, method `getModule("EkycModule", reactContext)` mới được kích hoạt để cấp phát bộ nhớ và khởi tạo class Native.
  - `needsEagerInit = false`: Tránh làm nghẽn Main Thread, giúp giảm **TBT (Total Blocking Time)** và tăng đáng kể tốc độ khởi động ứng dụng (**Cold Start Time**).

---

### 2. Quy tắc đặt tên (Spec, Codegen, Module)

| Thành phần | Quy tắc đặt tên | Ví dụ |
| :--- | :--- | :--- |
| **Spec File (TS)** | Bắt buộc định dạng `Native<Name>.ts` | `NativeEkycModule.ts`, `NativeDeviceUtils.ts` |
| **Spec Interface (TS)** | Bắt buộc đặt tên `Spec` kế thừa `TurboModule` | `export interface Spec extends TurboModule { ... }` |
| **Export Registry (TS)** | `TurboModuleRegistry.getEnforcing<Spec>('<Name>')` | `TurboModuleRegistry.getEnforcing<Spec>('EkycModule')` |
| **Codegen Name (`package.json`)** | Khớp với tên module hoặc package spec | `"name": "EkycModuleSpec"` |
| **Class Kotlin Native Spec** | Tự động sinh ra dạng `Native<Name>Spec` | `class EkycModule : NativeEkycModuleSpec(reactContext)` |
| **Module Name (`getName()`)** | Trùng khớp 100% với tên truyền vào `getEnforcing('<Name>')` | `override fun getName(): String = "EkycModule"` |

---

### 3. Định nghĩa Interface & TypeScript Type an toàn

> [!IMPORTANT]
> TurboModule Codegen hỗ trợ các kiểu dữ liệu nghiêm ngặt. Cần tuân thủ bảng ánh xạ kiểu dữ liệu bên dưới:

| TypeScript Type | Kotlin / Java Type | C++ Type |
| :--- | :--- | :--- |
| `boolean` | `Boolean` | `bool` |
| `number` (Int) | `Double` / `Int` (nếu dùng `Int32`) | `double` / `int32_t` |
| `string` | `String` | `std::string` |
| `Object` / `Readonly<{ key: string }>` | `ReadableMap` | `folly::dynamic` |
| `Array<T>` / `ReadonlyArray<T>` | `ReadableArray` | `std::vector<T>` |
| `(res: string) => void` (Callback) | `Callback` | `std::function` |
| `Promise<T>` | `Promise` | `Promise<T>` |

**Ví dụ định nghĩa Spec phức tạp:**
```ts
import type { TurboModule } from 'react-native';
import { TurboModuleRegistry } from 'react-native';

export interface UserConfig {
  apiKey: string;
  timeoutMs?: number;
  enableDebug: boolean;
}

export interface EkycResult {
  sessionId: string;
  idNumber: string;
  fullName: string;
  confidenceScore: number;
}

export interface Spec extends TurboModule {
  initialize(config: UserConfig): Promise<boolean>;
  startVerification(idType: string): Promise<EkycResult>;
  cancel(): void;
}

export default TurboModuleRegistry.getEnforcing<Spec>('EkycModule');
```

### 4. Đảm bảo 100% Type-Safety & Validate Parameter (Best Practices)

Để đảm bảo **100% Type-Safety**, tránh lỗi gõ sai tên trường (Typo Magic Strings), và tránh crash do `null/missing key`, dưới đây là **3 giải pháp Best Practice** được sử dụng phổ biến nhất trong các thư viện React Native lớn:

**Fix lỗi `UnsupportedGenericParserError`**
- `UnsupportedGenericParserError: Module NativeFacePortrait: Unrecognized generic type 'FacePortraitFinalizeParams' in NativeModule spec.`
 ->  do giới hạn phân tích cú pháp tĩnh của React Native Codegen (static parser) nên đặt các file type (interface) trực tiếp vào trong file spec để codegen quét thay vì import từ file khác.

#### 🏆 Giải pháp 1: Tạo Kotlin `data class` + Factory `fromReadableMap` (Khuyên dùng nhất)

Cách này tạo một đối tượng Kotlin phản chiếu 1:1 với `VerifyCccdInput` của TypeScript, kèm theo việc gom các key vào hằng số `const` và kiểm tra hợp lệ ngay lập tức (*Fail-fast Validation*).

```kotlin
// 👉 FILE: VerifyCccdInput.kt (hoặc đặt chung trong package)
package com.ekyccore

import com.facebook.react.bridge.ReadableMap

data class VerifyCccdInput(
    val cccd: String
) {
    companion object {
        // Gom các field name vào constant để tránh gõ sai
        private const val FIELD_CCCD = "cccd"

        fun fromReadableMap(map: ReadableMap): VerifyCccdInput {
            val cccd = if (map.hasKey(FIELD_CCCD) && !map.isNull(FIELD_CCCD)) {
                map.getString(FIELD_CCCD)
            } else {
                null
            }

            // Bắt lỗi ngay nếu JS không truyền field bắt buộc
            require(!cccd.isNullOrBlank()) { 
                "Missing or invalid required field '$FIELD_CCCD' in VerifyCccdInput" 
            }

            return VerifyCccdInput(cccd = cccd)
        }
    }
}
```

---

#### 🛠️ Giải pháp 2: Viết Kotlin Extension Functions cho `ReadableMap`

Nếu trong dự án bạn có nhiều module hoặc nhiều Object phức tạp, hãy tạo một file `ReadableMapExt.kt` với các hàm `getRequiredString`, `getOptionalString` dùng chung:

```kotlin
// 👉 FILE: ReadableMapExt.kt
package com.ekyccore

import com.facebook.react.bridge.ReadableMap

fun ReadableMap.getRequiredString(key: String): String {
    if (!hasKey(key) || isNull(key)) {
        throw IllegalArgumentException("Field '$key' is required but was missing or null")
    }
    return getString(key) ?: throw IllegalArgumentException("Field '$key' cannot be null")
}

fun ReadableMap.getOptionalString(key: String, default: String? = null): String? {
    return if (hasKey(key) && !isNull(key)) getString(key) else default
}
```

---

#### 🎁 Áp dụng tương tự cho chiều Output (`VerifyCccdResult`)

Để đảm bảo chiều trả về (Resolve Promise) cũng đúng tên field `message` như đã khai báo trong TypeScript:

```kotlin
// 👉 FILE: VerifyCccdResult.kt
package com.ekyccore

import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.WritableMap

data class VerifyCccdResult(
    val message: String
) {
    companion object {
        private const val FIELD_MESSAGE = "message"
    }

    fun toWritableMap(): WritableMap = Arguments.createMap().apply {
        putString(FIELD_MESSAGE, message)
    }
}
```

---

#### 🚀 Cách sử dụng thực tế trong `EkycCoreModule.kt`

Khi kết hợp các Best Practice trên, code trong `EkycCoreModule` của bạn sẽ cực kỳ sạch sẽ, an toàn và dễ bảo trì:

```kotlin
class EkycCoreModule(reactContext: ReactApplicationContext) : NativeEkycCoreSpec(reactContext) {

  override fun startEkyc(inputMap: ReadableMap, promise: Promise) {
    try {
      // 1. Parse & Validate input an toàn kiểu
      val input = VerifyCccdInput.fromReadableMap(inputMap)
      
      // Lúc này bạn dùng input.cccd như một biến Kotlin thuần túy (Không lo null/sai key)
      val cccdNumber = input.cccd

      // 2. Logic xử lý eKYC ...
      val successResult = VerifyCccdResult(message = "Xác thực thành công cho CCCD: $cccdNumber")
      
      // 3. Trả kết quả về cho JS
      promise.resolve(successResult.toWritableMap())

    } catch (e: IllegalArgumentException) {
      promise.reject("INVALID_INPUT", e.message, e)
    } catch (e: Exception) {
      promise.reject("EKYC_ERROR", e.localizedMessage, e)
    }
  }
}
```

#### 💡 Lợi ích đạt được:
1. **Không còn Magic String:** Tất cả tên field được định nghĩa tại `const val`, nếu sau này đổi tên chỉ cần sửa tại 1 chỗ.
2. **Bắt lỗi từ sớm (Fail-Fast):** Nếu phía JS truyền thiếu trường hoặc truyền `null`, Native sẽ trả lỗi `INVALID_INPUT` rõ ràng thay vì bị crash NullPointerException ngầm.
3. **Clean Architecture:** Tách biệt hoàn toàn tầng DTO (Data Transfer Object) với logic nghiệp vụ của SDK.

### 5. Đối với kiến trúc viết trực tiếp native code vào trong host app thì ở mini app làm sao biết được native module tồn tại mà gọi? Nếu import chéo thì nó anti-pattern

### 6. Trong package native module có cần phải có android/app,android/app/build.gralde không

>**Câu trả lời là không.**
>
>Package Native module được tạo theo cấu trúc của một library, thay vì dạng app như thông thường

### 7. Package Native có thể dùng file aar bên ngoài không
Có , bạn có thể dùng file aar bên ngoài

### 8. Cơ chế Metro Bundler tự động chọn file 
Phụ thuộc vào nền tảng sử dụng Metro Bundler  quyết định  sẽ file  nạp file `.native.ts` hay `.ts` 
---

## VII. Bảng So Sánh Legacy Module vs TurboModule

| Tiêu chí | Legacy Native Module | Turbo Native Module |
| :--- | :--- | :--- |
| **Kiến trúc** | Old Architecture (Bridge) | New Architecture (JSI) |
| **Giao tiếp JS - Native** | JSON Async qua Bridge C++ Queue | Direct Binding (JSI, Không qua Bridge) |
| **Khởi tạo (Initialization)** | Eager (Khởi tạo cùng lúc khi mở app) | Lazy (Chỉ khởi tạo khi có lời gọi từ JS) |
| **Kiểm tra kiểu dữ liệu** | Không có contract, dễ runtime error | Type-Safe mạnh mẽ với Codegen & Specs |
| **Hỗ trợ gọi Đồng bộ (Sync)** | Hạn chế & dễ gây nghẽn UI Thread | Hỗ trợ tốt các hàm đồng bộ (Direct JSI Call) |
| **Độ phức tạp cài đặt** | Thấp | Trung bình (cần định nghĩa Spec & Codegen) |
| **Khuyến nghị sử dụng** | ⚠️ Dành cho dự án cũ | 🌟 Khuyên dùng cho React Native hiện đại (>= 0.74+) |
---
