# Tổng hợp Troubleshooting & Debug (React Native)

File tập hợp toàn bộ các lỗi thường gặp và cách debug để dễ dàng tra cứu bằng Ctrl + F.

## Mục lục
- [1. Lỗi chung (React Native, Android, Gradle & Windows)](#1-lỗi-chung-react-native-android-gradle--windows)
- [2. Superapp (Re.Pack & Module Federation)](#2-superapp-repack--module-federation)
- [3. Native Modules & Tích hợp SDK .aar](#3-native-modules--tích-hợp-sdk-aar)
- [4. Build & Publish NPM Library](#4-build--publish-npm-library)
- [5. Xem thêm lỗi theo từng bài hướng dẫn](#5-xem-thêm-lỗi-theo-từng-bài-hướng-dẫn)

---

## 1. Lỗi chung (React Native, Android, Gradle & Windows)

- Can't find View Manager 
  -> rebuild metro and apk
- filename longer than 260 characters 
  -> cài đặt [nija](https://github.com/ninja-build/ninja/releases) bản mới nhất và thay thế ninja trong SDK/Cmake( ```C:\Users\<Tên_User_Của_Bạn>\AppData\Local\Android\Sdk\cmake```
), sau đó chạy lệnh 
```powershell admintrator
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```
- Không nhận @alias 
  -> ```npx tsc --noEmit```
- Lỗi `Network request failed` / `Stream Closed` khi upload file (`FormData`) trên Android (React Native 0.85+ vs 0.78.2)
  - **1. Nhận dạng lỗi (Error Identification & Triệu chứng)**:
    - **Môi trường xảy ra**: Thường gặp trên **Android** ở chế độ **Debug** (`__DEV__ = true`) khi nâng cấp lên **React Native 0.85+** (hoặc các bản 0.8x có Modern DevTools). Khi downgrade xuống **React Native 0.78.2** hoặc khi build **Release APK**, lỗi này hoàn toàn biến mất.
    - **Nguồn gốc dữ liệu**: File ảnh/video được lấy từ camera hoặc bộ nhớ tạm (ví dụ output `photo.path` của thư viện `react-native-vision-camera`, `react-native-image-picker`) với đường dẫn bắt đầu bằng `file://`.
    - **Thông báo lỗi phía JavaScript**:
      ```text
      TypeError: Network request failed
      ```
    - **Logcat / Native OkHttp Exception**:
      ```text
      java.io.IOException: Stream Closed
         hoặc: java.io.IOException: closed
         hoặc: java.net.ProtocolException: unexpected end of stream
      at okio.RealBufferedSource.read(RealBufferedSource.kt)
      at okhttp3.internal.http1.Http1ExchangeCodec$KnownLengthSink.write(Http1ExchangeCodec.kt)
      ...
      at com.facebook.react.modules.network.NetworkingModule$sendRequest$2.onFailure(NetworkingModule.kt)
      ```

  - **2. Nguyên nhân kỹ thuật chuyên sâu (Root Cause Analysis)**:
    Lỗi bắt nguồn từ một **regression bug trong tầng Native Android Networking (`NetworkingModule.kt`)** khi Meta tích hợp tính năng DevTools Network Inspector mới:
    
    1. **Tự động đọc trước RequestBody trong Debug**:
       Trong `node_modules/react-native/ReactAndroid/src/main/java/com/facebook/react/modules/network/NetworkingModule.kt` (dòng 613):
       ```kotlin
       if (ReactBuildConfig.DEBUG) NetworkEventUtil.getRequestBodyPreview(request.body())
       ```
       Trước khi OkHttp kịp gửi request qua mạng, React Native tự động gọi `getRequestBodyPreview()` để tạo preview chuỗi body cho tab Network của Modern DevTools (CDP).
    
    2. **Thiếu khai báo `isOneShot()` trong `RequestBodyUtil.kt`**:
       Khi upload file `file://`, `NetworkingModule` mở `FileInputStream` qua `ContentResolver` và bọc vào một `RequestBody` ẩn danh trong `RequestBodyUtil.create(mediaType, inputStream)`:
       ```kotlin
       // RequestBodyUtil.kt
       fun create(mediaType: MediaType?, inputStream: InputStream): RequestBody {
         return object : RequestBody() {
           override fun contentType(): MediaType? = mediaType
           override fun contentLength(): Long = ...
           // ⚠️ BUG: KHÔNG override fun isOneShot(): Boolean = true!
           override fun writeTo(sink: BufferedSink) {
             var source: Source? = null
             try {
               source = Okio.source(inputStream)
               sink.writeAll(source)
             } finally {
               source?.let { closeQuietly(it) } // <-- ĐÓNG STREAM KHI ĐỌC XONG!
             }
           }
         }
       }
       ```
       Vì không override `isOneShot()`, OkHttp mặc định coi `isOneShot() == false` (báo hiệu body này có thể đọc lại được nhiều lần).
    
    3. **DevTools Preview đọc cạn và đóng luôn `FileInputStream`**:
       Trong `NetworkEventUtil.kt`, do `body.isOneShot()` trả về `false`, hàm `getRequestBodyPreview` liền gọi `body.writeTo(buffer)` để lấy preview. Quá trình này đọc sạch toàn bộ dữ liệu từ `FileInputStream`, và khối `finally { closeQuietly(...) }` **đã đóng hoàn toàn stream**.
    
    4. **OkHttp bị crash khi ghi dữ liệu ra Socket**:
       Ngay sau đó, OkHttp background thread bắt đầu gửi HTTP request thật và gọi lại `body.writeTo(networkSink)` lần thứ hai. Do `FileInputStream` đã bị đóng từ trước, OkHttp ném ra `IOException: Stream Closed`, kích hoạt callback `onFailure` và trả lỗi `Network request failed` về JS.
    
    > **Tại sao RN 0.78.2 lại không bị?**  
    > Ở React Native 0.78.2, cơ chế Modern DevTools Network Inspector (`NetworkEventUtil` / `getRequestBodyPreview`) chưa tồn tại. `body.writeTo()` chỉ được OkHttp gọi **đúng một lần duy nhất** khi truyền dữ liệu qua socket mạng, do đó file stream không bao giờ bị đọc trước hay đóng trước.

  - **3. Cách khắc phục (Solutions & Workarounds)**:

    - **Cách 1: Sử dụng thư viện upload chuyên dụng (Khuyên dùng cho Production & eKYC)**
      Bỏ qua `fetch` và `NetworkingModule` của React Native, sử dụng thư viện `react-native-blob-util` (đã có sẵn trong dự án) để upload file trực tiếp từ disk qua background thread riêng biệt:
      ```typescript
      import ReactNativeBlobUtil from 'react-native-blob-util';

      export async function uploadFileViaRNBU(url: string, filePath: string, additionalData: any) {
        // Chuẩn hóa path: bỏ prefix file:// nếu có
        const cleanPath = filePath.replace('file://', '');

        return await ReactNativeBlobUtil.fetch(
          'POST',
          url,
          {
            'Content-Type': 'multipart/form-data',
            'Authorization': 'Bearer ...',
          },
          [
            {
              name: 'file',
              filename: 'image.jpg',
              type: 'image/jpeg',
              data: ReactNativeBlobUtil.wrap(cleanPath),
            },
            {
              name: 'ekycRequest',
              data: JSON.stringify(additionalData),
            },
          ]
        );
      }
      ```

    - **Cách 2: Tự viết Custom Native Module Upload (Best Practice cho SDK độc lập)**
      Tạo một Native Module nhỏ riêng biệt (Android Kotlin + iOS Swift) sử dụng `OkHttpClient` độc lập với `RequestBody.create(File)`:
      - Trong OkHttp, `RequestBody.create(File, mediaType)` sẽ mở một `Source` mới từ `File` mỗi khi phương thức `writeTo()` được gọi, không bao giờ bị lỗi `Stream Closed` dù có retry hay inspect.
      - Xử lý hoàn toàn trên background thread (`Dispatchers.IO`), không chiếm dụng JS Thread, đảm bảo camera và UI luôn mượt mà.

    - **Cách 3: Patch React Native bằng `patch-package` (Nếu bắt buộc phải dùng `fetch`)**
      Can thiệp sửa trực tiếp file trong `node_modules` và lưu lại patch:
      Mở file `node_modules/react-native/ReactAndroid/src/main/java/com/facebook/react/modules/network/RequestBodyUtil.kt`, tại hàm `create(mediaType, inputStream)` thêm:
      ```kotlin
      @JvmStatic
      fun create(mediaType: MediaType?, inputStream: InputStream): RequestBody {
        return object : RequestBody() {
          override fun contentType(): MediaType? = mediaType

          override fun isOneShot(): Boolean = true // <-- THÊM DÒNG NÀY

          override fun contentLength(): Long {
            ...
      ```
      Sau đó chạy lệnh:
      ```bash
      npx patch-package react-native
      ```
      *Cơ chế*: Khi khai báo `isOneShot() = true`, `NetworkEventUtil.getRequestBodyPreview` sẽ kiểm tra thấy body là one-shot và lập tức bỏ qua việc đọc trước (`return "[Preview unavailable]"`), giữ nguyên `FileInputStream` cho OkHttp gửi qua mạng.

    - **Cách 4: Chuyển file thành Base64 / Data URI (Giải pháp tình thế ở tầng JS)**
      Nếu chỉ upload ảnh kích thước nhỏ và không muốn đổi thư viện native:
      ```typescript
      export async function toBase64DataUri(fileUri: string): Promise<string> {
        const response = await fetch(fileUri);
        const blob = await response.blob();
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onload = () => resolve(reader.result as string);
          reader.onerror = reject;
          reader.readAsDataURL(blob);
        });
      }
      // Dùng uri bắt đầu bằng data:image/jpeg;base64,... truyền vào FormData
      ```
      *(Lưu ý: Cách này gây tốn RAM do tải toàn bộ file vào JS heap, không khuyến nghị cho ảnh độ phân giải cao hoặc file lớn).*

    - **Lưu ý bổ sung khi làm việc với `FormData` trên Android**:
      - Luôn đảm bảo URI có tiền tố `file://` (ví dụ `file:///data/user/0/...`) khi đưa vào `fetch`, vì Android `ContentResolver` sẽ báo lỗi `Unknown URI` nếu không có scheme.
      - **Tuyệt đối không** tự ý set `'Content-Type': 'multipart/form-data'` thủ công trong header của `fetch` (hãy để `fetch` / `FormData` tự động sinh kèm chuỗi `boundary`).
      - Đối tượng file gắn vào `FormData` bắt buộc phải có đầy đủ 3 trường: `{ uri, name, type }` (ví dụ `type: 'image/jpeg'`).
- Build Gradle lỗi
  -> Xóa .gradle và build chạy lệnh 
  ```
  ./gradlew --stop
  ./gradlew clean
  ```
- Lỗi không hiện icon trong app 
  -> Build lại apk
  ```cmd
  ./gradlew clean
  ./gradlew assembleRelease
  ```

---

## 2. Superapp (Re.Pack & Module Federation)

- Shared module is not available for eager consumption 
  -> Setup lại rspack.config.mjs theo tài liệu callback
- [runtime not ready]: Error: [ Federation Runtime ]: Invalid loadShareSync function call from runtime #RUNTIME-006
  -> Kiểm tra lại shared trong rspack.config.mjs
- Bọc Provider ở đâu để dùng được store trong mini app 
  -> Bọc bên ngoài Stack.Navigator của mini app

---

## 3. Native Modules & Tích hợp SDK .aar

- `E  FD: Failed to open the model_data file descriptor.`
  -> Thêm noCompress vào `apps/host-app/android/app/build.gradle`
```groovy
android {
    ...
    androidResources {
        noCompress += ["bic", "tflite", "onnx", "bin"]
    }
}
```
- Log
```cmd
java.lang.NoClassDefFoundError: Failed resolution of: Landroidx/viewbinding/ViewBindings;
    at com.vnptit.idg.sdk.m1.onCreateView(SourceFile:2)
Caused by: java.lang.ClassNotFoundException: Didn't find class "androidx.viewbinding.ViewBindings"
```
-> Giao diện của VNPT eKYC SDK (ekyc_sdk-release-v3.6.6.aar) được phát triển bằng cơ chế Android ViewBinding và sử dụng một số thư viện AndroidX (như AppCompat, ConstraintLayout, Barcode Scanner ZXing, Bouncy Castle). Khi SDK cố gắng inflate layout qua ViewBindings.findChildViewById, ứng dụng bị crash do thiếu thư viện runtime androidx.databinding:viewbinding và các thư viện hỗ trợ liên quan.

```groovy
dependencies {
  ...
  // Thư viện phụ thuộc bắt buộc của VNPT eKYC SDK
  implementation "androidx.appcompat:appcompat:1.7.0"
  implementation "androidx.constraintlayout:constraintlayout:2.2.0"
  implementation "org.bouncycastle:bcpkix-jdk15on:1.70"
  implementation("me.dm7.barcodescanner:zxing:1.9.8") {
    exclude group: "com.android.support"
  }
  implementation "com.airbnb.android:lottie:6.4.0"
  implementation "androidx.core:core-ktx:1.13.1"
  implementation "androidx.databinding:viewbinding:8.7.2" // <-- ViewBinding
}
```

---

## 4. Build & Publish NPM Library

- ` Property 'create' does not exist on type 'typeof import("d:/SourceCode/SuperAppShowcase/packages/ekyc-sdk/example/node_modules/react-native/types_generated/Libraries/StyleSheet/StyleSheet")'.ts(2339)`
 ```diff tsconfig.json
  "customConditions": [
-      "xungchan-ekyc-core-source",
-      "react-native-strict-api"
+      "xungchan-ekyc-core-source"
  ],
  ```
- `Frame Processor Error: Regular javascript function '' cannot be shared. Try decorating the function with the 'worklet' keyword to allow the javascript function to be used as a worklet., js engine: VisionCamera`
  - **Hiện tượng**: Mở Camera / Frame Processor bị crash màn hình đỏ báo lỗi `Frame Processor Error` do JS function không thể chia sẻ sang VisionCamera Worklet thread.
  - **Nguyên nhân**:
    1. Hàm JS truyền vào `useFrameProcessor` hoặc `runAsync` chưa được gắn chỉ thị `'worklet';` ở đầu hàm.
    2. Nếu trong source code đã có `'worklet';` nhưng vẫn bị lỗi: Do khi build thư viện (`bob build` / `yarn prepare`), Babel chưa áp dụng plugin `react-native-worklets-core/plugin` (hoặc `react-native-reanimated/plugin`). Mặc định `react-native-builder-bob` bỏ qua file `babel.config.js` (`configFile: false`).
  - **Cách khắc phục**:
    - **Trường hợp 1 (Thiếu từ khóa)**: Khai báo `'worklet';` ngay dòng đầu tiên trong callback của `useFrameProcessor` và `runAsync`.
    - **Trường hợp 2 (Lỗi khi build thư viện NPM/Local)**: Cấu hình `package.json` của thư viện trong mục `react-native-builder-bob` để kích hoạt `configFile: true`:
      ```json
      "react-native-builder-bob": {
        "targets": [
          [
            "module",
            {
              "esm": true,
              "configFile": true
            }
          ]
        ]
      }
      ```
      Đồng thời khai báo plugin trong `babel.config.js` của thư viện:
      ```javascript
      module.exports = {
        presets: ['module:react-native-builder-bob/babel-preset'],
        plugins: [['react-native-worklets-core/plugin']],
      };
      ```
      Sau đó chạy lại `yarn prepare` (hoặc `bob build`) trước khi release / publish package.

---

## 5. Xem thêm lỗi theo từng bài hướng dẫn

- [Multi-Environment (eact-native-config)](../architecture/multi-environment-config.md#các-lưu-ý-quan-trọng--khắc-phục-sự-cố-troubleshooting)
- [Deploy Mini App lên GitHub Pages](../superapp/deploy-github-pages.md#5-những-điểm-cần-lưu-ý--khắc-phục-lỗi-thường-gặp)
