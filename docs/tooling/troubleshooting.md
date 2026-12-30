# Tổng hợp Troubleshooting & Debug (React Native)

File duy nhất tập hợp toàn bộ các lỗi thường gặp, nguyên nhân gốc rễ và cách khắc phục từ tất cả tài liệu trong `docs/` để dễ dàng tra cứu bằng `Ctrl + F`.

## Mục lục
- [1. Lỗi chung (React Native, Android, Gradle & Windows)](#1-lỗi-chung-react-native-android-gradle--windows)
- [2. Multi-Environment (`react-native-config`)](#2-multi-environment-react-native-config)
- [3. Superapp (Re.Pack & Module Federation)](#3-superapp-repack--module-federation)
- [4. CI/CD, Submodule & Deploy GitHub Pages](#4-cicd-submodule--deploy-github-pages)
- [5. Native Modules, Codegen & Tích hợp SDK `.aar`](#5-native-modules-codegen--tích-hợp-sdk-aar)
- [6. Build & Publish NPM Library](#6-build--publish-npm-library)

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

---

## 2. Multi-Environment (`react-native-config`)

> Tài liệu gốc: [multi-environment-config.md](../architecture/multi-environment-config.md)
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

---

## 3. Superapp (Re.Pack & Module Federation)

> Tài liệu gốc: [setup-monorepo-repack.md](../superapp/setup-monorepo-repack.md)
- Shared module is not available for eager consumption 
  -> Setup lại rspack.config.mjs theo tài liệu callback
- [runtime not ready]: Error: [ Federation Runtime ]: Invalid loadShareSync function call from runtime #RUNTIME-006
  -> Kiểm tra lại shared trong rspack.config.mjs
- Bọc Provider ở đâu để dùng được store trong mini app 
  -> Bọc bên ngoài Stack.Navigator của mini app

---

## 4. CI/CD, Submodule & Deploy GitHub Pages

> Tài liệu gốc: [deploy-github-pages.md](../superapp/deploy-github-pages.md)
### 1. Lỗi `Unrecognized configuration: approvedGitRepositories`
- **Nguyên nhân**: Không đồng bộ phiên bản Yarn Berry giữa máy local và CI.
- **Khắc phục**: Luôn đảm bảo đồng bộ phiên bản Yarn trong `package.json` (`"packageManager": "yarn@4.18.0"`) và workflow CI (`corepack prepare yarn@4.18.0`).

### 2. Lỗi `submodule` bị rỗng trên CI
- **Nguyên nhân**: `actions/checkout@v4` mặc định không tự động clone submodule.
- **Khắc phục**: Thêm tham số `submodules: recursive` vào bước checkout.

### 3. Lỗi `The lockfile would have been modified by this install (--immutable)`
- **Nguyên nhân**: Thêm/bớt dependency nhưng chưa cập nhật `yarn.lock`.
- **Khắc phục**: Phải chạy `yarn install` ở máy local trước để cập nhật `yarn.lock`, sau đó commit cả `yarn.lock`.

### 4. Lỗi `jlink.exe does not exist` khi build Android
- **Khắc phục**: Đảm bảo trong `apps/host-app/android/gradle.properties` đã cấu hình `org.gradle.java.installations.auto-detect=false` và trỏ đúng đường dẫn JBR của Android Studio.

### 5. Đẩy code lên submodule mini-app thì workspace repo cha có tự động build không?
- **Câu trả lời**: **Không**.
- **Nguyên nhân**: Repo cha chỉ lưu con trỏ commit hash của repo con. Khi push code lên repo con, repo cha không có commit/push mới nào trên nhánh `main`.
- **Khắc phục**: Ở repo con commit & push xong, tại repo cha cập nhật con trỏ submodule rồi push lên `main`:
  ```powershell
  # Tại repo cha
  git add apps/mini-app-a
  git commit -m "chore: update mini-app-a to latest version"
  git push origin main
  ```

### 6. Có thể deploy nhiều branch trên GitHub Pages không? Cấu trúc gom nhiều Mini App thế nào?
- **Câu trả lời**: **Không** (Mỗi repo GitHub chỉ kích hoạt được 1 branch duy nhất cho GitHub Pages, thường là `gh-pages`).
- **Giải pháp**: Gom chung tất cả các mini-app vào cùng 1 branch `gh-pages` theo cấu trúc thư mục con:
  ```text
  gh-pages/ (Root nhánh GitHub Pages)
  ├── .nojekyll
  ├── mini_app_a/
  │   ├── android/ (chứa mf-manifest.json, *.chunk.bundle)
  │   └── ios/
  └── mini_app_b/
      ├── android/
      └── ios/
  ```

### 7. Lỗi `ChunkLoadError: Loading chunk __federation_expose_App failed` (HTTP 404 qua CDN)
- **Hiện tượng**: Host App tải được `mf-manifest.json` và `mini_app_a.container.bundle`, nhưng đến khi nạp màn hình mini-app thì văng lỗi `ChunkLoadError`.
- **Nguyên nhân 1 (Chính)**: File `.nojekyll` nằm sai vị trí (bị nhét vào trong `mini_app_a/.nojekyll` thay vì ở ngoài cùng `root` của nhánh `gh-pages`). Mặc định GitHub Pages bật Jekyll compiler; Jekyll sẽ **chặn và trả về 404** cho tất cả các file/thư mục có tên bắt đầu bằng dấu gạch dưới `_` (ở đây là file `__federation_expose_App.chunk.bundle`).
- **Nguyên nhân 2**: `publicPath` trong `rspack.config.mjs` lúc build cũ trỏ sai đường dẫn CDN (ví dụ trỏ về repo cũ `/mini-app-a/` thay vì `/Super-App-Showcase/mini_app_a/`).
- **Khắc phục**:
  - Tạo thư mục staging `./deploy-dist` trong workflow trước khi deploy để đảm bảo file `.nojekyll` luôn nằm ở root:
    ```yaml
    - name: 6. Chuẩn bị cấu trúc thư mục deploy
      run: |
        mkdir -p ./deploy-dist/mini_app_a
        cp -r ./apps/mini-app-a/dist/. ./deploy-dist/mini_app_a/
        touch ./deploy-dist/.nojekyll

    - name: 7. Deploy Mini App A to GitHub Pages Branch
      uses: peaceiris/actions-gh-pages@v4
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./deploy-dist
        publish_branch: gh-pages
        keep_files: true
        commit_message: "Auto-deploy mini_app_a bundle [skip ci]"
    ```
  - Cập nhật `publicPath` trong `rspack.config.mjs` trỏ đúng CDN subfolder.

### 8. Lỗi CI không tự động kích hoạt khi push commit cập nhật Submodule
- **Hiện tượng**: Đã commit thay đổi con trỏ submodule ở repo cha và push lên `main`, nhưng workflow deploy không chạy.
- **Nguyên nhân**: Trong workflow chỉ cấu hình `paths: ['apps/mini-app-a/**']`. Trong Git, submodule được lưu là một gitlink đơn lẻ `apps/mini-app-a` (không có dấu `/` hay file con). Bộ lọc `/**` chỉ khớp với file bên trong nên không khớp với bản thân submodule.
- **Khắc phục**: Thêm dòng `- 'apps/mini-app-a'` vào `paths`:
  ```yaml
  paths:
    - 'apps/mini-app-a'      # Bắt sự kiện cập nhật con trỏ Submodule
    - 'apps/mini-app-a/**'   # Bắt sự kiện file bên trong
    - '.github/workflows/deploy-mini-app-a.yml'
  ```

### 9. Lỗi deploy đè/xóa mất Mini App khác trên nhánh `gh-pages`
- **Nguyên nhân**: Dùng cờ `force_orphan: true` của `peaceiris/actions-gh-pages` làm xóa sạch lịch sử và toàn bộ file cũ trên nhánh `gh-pages`.
- **Khắc phục**: 
  - Bỏ `force_orphan: true`, bật `keep_files: true` để giữ nguyên các thư mục của app khác.
  - Thêm cấu hình `concurrency` để nếu cả 2 workflow cùng chạy một lúc thì xếp hàng chờ nhau, tránh lỗi conflict `git push rejected`:
    ```yaml
    concurrency:
      group: github-pages-deploy
      cancel-in-progress: false
    ```

### 10. Bản chất của `publicPath` và tại sao bắt buộc phải xét `env.dev` trong `rspack.config.mjs`
- **Thắc mắc**: Tại sao phải dùng `env.dev ? localhost : cdn_url`?
- **Bản chất**:
  - `rspack.config.mjs` dùng cho cả 2 lệnh: `npm start` (dev server local) và `yarn build:android/ios` (đóng gói deploy).
  - Khi `env.dev === true` (Dev server): `publicPath` trỏ về `http://localhost:<port>/<platform>/` để điện thoại kết nối với máy tính và thực hiện hot-reload.
  - Khi `env.dev === false` (Production build): Rspack **ghi cứng (hardcode)** chuỗi URL này vào bundle và `mf-manifest.json`. GitHub Pages chỉ là hosting file tĩnh, không thể tự sinh URL cho JavaScript. Nhờ có `publicPath` này, container bundle trên máy người dùng mới biết đường dẫn trên mạng để tải tiếp các chunk con (`*.chunk.bundle`).
  - Nếu bỏ kiểm tra `env.dev`:
    - Chỉ để `localhost`: Khi build đẩy lên GitHub Pages, điện thoại mở app sẽ bị lỗi mạng vì tìm `localhost` của điện thoại.
    - Chỉ để `GitHub Pages`: Lúc dev dưới local máy tính, app sẽ luôn tải code cũ từ CDN về chạy thay vì chạy code mới vừa gõ.

---

## 5. Native Modules, Codegen & Tích hợp SDK `.aar`

> Tài liệu gốc: [native-modules-and-turbomodules.md](../native/native-modules-and-turbomodules.md)

### 5.1. Lỗi `UnsupportedGenericParserError` (React Native Codegen)
- **Log lỗi:** `UnsupportedGenericParserError: Module NativeFacePortrait: Unrecognized generic type 'FacePortraitFinalizeParams' in NativeModule spec.`
- **Nguyên nhân:** Do giới hạn phân tích cú pháp tĩnh (static parser) của React Native Codegen.
- **Khắc phục:** Đặt các type (`interface`) trực tiếp vào trong file spec (`Native<Name>.ts`) để Codegen quét được thay vì import từ file khác.

### 5.2. Tích hợp SDK `.aar` (`noCompress` & `ViewBindings`)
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

## 6. Build & Publish NPM Library

> Tài liệu gốc: [publish-guide.md](../npm-publishing/publish-guide.md)

### 6.1. Lỗi `E403 Forbidden` (Two-factor authentication / granular access token)
```cmd
npm error code E403
npm error 403 403 Forbidden - PUT https://registry.npmjs.org/@xungchan%2fekyc-core - Two-factor authentication or granular access token with bypass 2fa enabled is required to publish packages.
npm error 403 In most cases, you or one of your dependencies are requesting a package version that is forbidden by your security policy, or on a server you do not have access to.
ERROR Process exited with code 1
```
- **Giải pháp:** Tạo granular access token (bật bypass 2FA) trên `npmjs.com`, sau đó dán token vào file `~/.npmrc` (Windows: `C:\Users\<User>\.npmrc`).

### 6.2. Lỗi `E403: You cannot publish over the previously published versions`
- **Nguyên nhân:** Publish lại bằng `npm publish` nhưng quên tăng số `version` trong `package.json`.
- **Giải pháp:** Bump `version` thủ công trước khi publish, hoặc dùng `yarn release` (`release-it`) để tự động hóa việc nâng version, commit, tag và publish.

### 6.3. Lỗi `react-native-strict-api` & `Frame Processor Error` (VisionCamera / `bob build`)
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
