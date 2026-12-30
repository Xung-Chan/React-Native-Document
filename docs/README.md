# React Native CLI Notes

## I. Kiến thức
### 1. Debug 
- Can't find View Manager 
  -> rebuild metro and apk
- filename longer than 260 characters 
  -> cài đặt [nija](https://github.com/ninja-build/ninja/releases) bản mới nhất và thay thế ninja trong SDK/Cmake( ```C:\Users\<Tên_User_Của_Bạn>\AppData\Local\Android\Sdk\cmake```
), sau đó chạy lệnh 
```powershell admintrator
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force
```
- Shared module is not available for eager consumption 
  -> Setup lại rspack.config.mjs theo tài liệu callback
- [runtime not ready]: Error: [ Federation Runtime ]: Invalid loadShareSync function call from runtime #RUNTIME-006
  -> Kiểm tra lại shared trong rspack.config.mjs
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
- Bọc Provider ở đâu để dùng được store trong mini app 
  -> Bọc bên ngoài Stack.Navigator của mini app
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

### 2. Gradle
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

### 3. Tạo project
```cmd
npx @react-native-community/cli@latest init <Name>
```

### 4. Run project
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

### 5. Mở DevMenu
```cmd
adb shell input keyevent 82
```

### 6. Trigger re-render 
1. State change
2. Props change
3. Parent re-render

### 7. Hook
- **useState:** lưu trạng thái state component, tạo signal để React biết khi cần re-render.
- **useEffect:** Thực thi side effect ```sau khi component render``` và return về clean up (khi component unmount) -> (xử lý đồng bộ, call api, timer, event) 
1.  Chạy một lần 
```js
useEffect(() => {
  fetchData();
}, []);
```

2. Chạy khi dependencies thay đổi
```js
useEffect(() => {
  console.log(count);
}, [count]);
```
3. Chạy mỗi lần render 
```js
useEffect(() => {
  console.log("always");
});
```
- **useFocusEffect:**: thực thi khi màn  hình được focus (trong navigation) 
- **useMemo:** lưu lại cache giá trị đã tính toán, khi dependencies (props) thay đổi thì re-render còn không thì trả lại dữ liệu đã cache -> dùng cho cache, filter list, sorting
- **useQuery:** giống useMemo nhưng dùng cho server state -> Fetch GET api

- **useCallback:** lưu cache function, khi dependencies thay đổi thì tạo lại function  (cache lại địa chỉ function)
- **useMutation:** (POST/PUT/DELETE)
```js
const mutation = useMutation({
  mutationFn: createUser,

  onSuccess: (data) => {
    // success handler
  },

  onError: (error) => {
    // error handler
  },

  onSettled: () => {
    // always run
  }
});
```
- **useQueryClient:** trung tâm kiểm soát cache

useQueryClient.invalidateQueries =
    không fetch trực tiếp
    mà là signal cho hệ thống:
        "data này đã lỗi thời, hãy sync lại khi cần (khi data tương ứng đang được component sử dụng)"

Example:
```js
// hooks/useTodos.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { fetchTodos, createTodo } from '../api/todoApi';

export const useTodos = () => {
  const queryClient = useQueryClient();

  // 1. Fetch todos
  const todosQuery = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  });

  // 2. Create todo (mutation)
  const createTodoMutation = useMutation({
    mutationFn: createTodo,

    // 🔥 Optimistic update
    onMutate: async (newTodo) => {
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      const previousTodos = queryClient.getQueryData(['todos']);

      queryClient.setQueryData(['todos'], (old: any[] = []) => [
        ...old,
        { id: Date.now(), ...newTodo, optimistic: true },
      ]);

      return { previousTodos };
    },

    // ❌ rollback nếu lỗi
    onError: (err, newTodo, context) => {
      queryClient.setQueryData(['todos'], context?.previousTodos);
    },

    // ✅ luôn sync lại server
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  return {
    todosQuery,
    createTodoMutation,
  };
};
```
- **useNavigate:** navigation
- **useParams:** Lấy params từ URL
```js
const { id } = useParams();
-> /products/123 → id = 123
```
- **useRef**: truy cập element trong dom 
- **forwardRef** : truyền ref từ component cha xuống component con
- **useSharedValue**: (Reanimated) Lưu trữ giá trị có thể chia sẻ giữa JS Thread và UI Thread (Native). Thay đổi giá trị mà **KHÔNG gây re-render component**, nhưng vẫn cập nhật trực tiếp Native View mượt mà 60/120 FPS.

#### 7.1 So sánh chi tiết: useState vs useRef vs useSharedValue

| Tiêu chí | `useState` | `useRef` | `useSharedValue` (Reanimated) |
| :--- | :--- | :--- | :--- |
| **Gây Re-render Component?** | ✅ **CÓ** (Chạy lại hàm component từ đầu) | ❌ **KHÔNG** | ❌ **KHÔNG** (Component đứng yên) |
| **Bị re-assign / reset khi Re-render?** | ❌ **KHÔNG** (Bảo tồn state, không bị reset về ban đầu như biến thường) | ❌ **KHÔNG** (Bảo tồn `ref.current` xuyên suốt các lần render) | ❌ **KHÔNG** (Bảo tồn `sv.value` xuyên suốt các lần render) |
| **Cập nhật Giao diện (UI)?** | ✅ **CÓ** (Qua React Virtual DOM) | ❌ **KHÔNG** | ✅ **CÓ** (C++ / UI Thread tự vẽ lại trực tiếp Native View) |
| **Nơi lưu trữ giá trị** | Chỉ ở **JS Thread** | Chỉ ở **JS Thread** | **Đồng bộ cả JS Thread & UI Thread** |
| **Tốc độ / Tần số thay đổi** | Phù hợp thay đổi rời rạc (nếu gọi 60 lần/s sẽ nghẽn JS thread) | Tức thì trên JS Heap (không dính dáng đến UI) | Siêu nhanh, mượt mà ở tần số 60–120 FPS (Native C++) |
| **Mục đích chính** | Dữ liệu hiển thị nghiệp vụ (text, list, modal...) | Lưu biến phụ, timer ID, cờ logic nội bộ | Animation, cử chỉ ngón tay (Drag, Swipe, Pinch...) |
| **Cách đọc / ghi** | `val` / `setVal(newVal)` | `ref.current` / `ref.current = newVal` | `sv.value` / `sv.value = withSpring(...)` |

> ⚠️ **Hiểu lầm phổ biến cần tránh:**
> Khi thấy animation chuyển động mượt mà trên màn hình, nhiều người lầm tưởng component đang re-render ➔ **SAI**. Khi dùng `useSharedValue` + `useAnimatedStyle`, hàm Component **không hề bị gọi lại**. Giao diện chuyển động là do UI Thread (C++) vẽ thẳng lên GPU / Native View, bỏ qua hoàn toàn chu kỳ render của React JS.
>
> 💡 **Khả năng giữ giá trị (không bị re-assign khi re-render):**
> - **Biến thường (`let x = 0`)**: Sẽ bị **re-assign / khởi tạo lại** mỗi khi component re-render.
> - **`useState`, `useRef`, `useSharedValue`**: Đều **KHÔNG bị reset** khi re-render, giá trị được giữ nguyên qua các chu kỳ render.
> - **Về gán lại (re-assign) trực tiếp:** `useRef` (`ref.current = ...`) và `useSharedValue` (`sv.value = ...`) có thể gán lại giá trị trực tiếp mà không kích hoạt render lại, trong khi `useState` không thể gán trực tiếp (`val = ...` bị cấm/vô nghĩa) mà phải thông qua setter `setVal(...)`.

##### Tóm tắt nguyên tắc lựa chọn:
1. **Dùng `useState` khi:** Dữ liệu cần hiển thị ra JSX (ví dụ `<Text>{userName}</Text>`, danh sách đơn hàng, cờ bật tắt modal). Tần suất thay đổi rời rạc, không liên tục.
2. **Dùng `useRef` khi:** Cần lưu một giá trị logic nội bộ xuyên suốt các lần render mà **không muốn vẽ lại màn hình** (ví dụ lưu `timerId = setTimeout(...)`, cờ `isFirstMounted.current`, giữ tham chiếu Native component).
3. **Dùng `useSharedValue` khi:** Cần điều khiển thuộc tính chuyển động (scale, x, y, opacity, rotation...) hoặc lưu tọa độ ngón tay khi vuốt / kéo thả (PanGesture). Giá trị biến thiên liên tục 60–120 lần/giây.
---

#### 7.2 Phân biệt JS Thread vs UI Thread (Native Thread)

Trong React Native, **JS Thread** và **UI Thread** là hai luồng độc lập chạy song song:

- **JS Thread (JavaScript Thread - "Bộ não logic"):**
  - Chạy toàn bộ mã JavaScript / TypeScript (Hermes runtime), quản lý React Lifecycle, Hooks, gọi API mạng, xử lý dữ liệu và tính toán nghiệp vụ.
  - Chạy thuật toán Reconciliation (so sánh Virtual DOM để tìm ra thay đổi).
  - Là **đơn luồng (single-threaded)**: nếu có tác vụ nặng (vòng lặp lớn, render cây component quá to), luồng này sẽ bị **nghẽn (blocking)**.

- **UI Thread (Native / Main Thread - "Họa sĩ vẽ giao diện"):**
  - Là luồng chính của hệ điều hành (Android Native / iOS Native).
  - Chịu trách nhiệm trực tiếp **vẽ pixel lên màn hình với tần số 60 FPS hoặc 120 FPS** (mỗi frame có đúng 16.6ms ở màn hình 60Hz).
  - Tiếp nhận các sự kiện phần cứng đầu tiên: chạm cảm ứng (touch events), cuộn (scroll), vuốt (gestures).
  - Quản lý các Native View thực tế (`UIView` trên iOS, `android.view.View` trên Android).
  - Nếu UI Thread bị nghẽn, app sẽ bị **đơ cứng (ANR trên Android hoặc đóng băng giao diện trên iOS)**.

| Tiêu chí | JS Thread (JavaScript) | UI Thread (Native / Main) |
| :--- | :--- | :--- |
| **Ngôn ngữ thực thi** | JavaScript / TypeScript (Hermes) | Java / Kotlin (Android), Swift / Obj-C (iOS), C++ |
| **Vai trò chính** | Logic nghiệp vụ, state, API, Virtual DOM | Render pixel, hiển thị Native View, nhận touch/scroll |
| **Tần số mục tiêu** | Không cố định (xử lý xong việc thì nghỉ) | **Cố định 60 FPS hoặc 120 FPS** |
| **Khi bị nghẽn (Block)** | Bấm nút không phản hồi logic, state cập nhật trễ | **Màn hình đơ cứng, không thể cuộn hay thao tác chạm** |
| **Theo dõi trong Dev Menu** | Cột **JS FPS** (Perf Monitor) | Cột **UI FPS** (Perf Monitor) |

> 💡 **Tại sao Animation cần chạy trên UI Thread (như Reanimated)?**
> - **Nếu animation chạy trên JS Thread:** Khi người dùng thao tác gây `setState` re-render màn hình hoặc gọi API, JS Thread bị quá tải ➔ không kịp gửi frame vẽ tiếp theo ➔ **JS FPS tụt dốc (ví dụ từ 60 xuống 15)** làm animation bị khựng, giật cục.
> - **Khi animation chạy trên UI Thread (`useSharedValue` + `useAnimatedStyle`):** Toàn bộ chuyển động được ủy quyền trực tiếp cho C++ / GPU native vẽ. Kể cả khi JS Thread đang bận re-render component cha hay xử lý dữ liệu nặng thì **UI FPS vẫn duy trì mượt mà 60/120 FPS**.
---

#### 7.3 Chuẩn Hóa Mindset & Dòng Chảy Kiến Trúc Reanimated

##### 1. Bản chất dòng chảy dữ liệu (Data Flow)
Kiến trúc Reanimated hoạt động theo chiều:  
**Tầng Dữ liệu (State) ➔ Tầng Động cơ (Driver) ➔ Tầng Ánh xạ (Style Mapping) ➔ Tầng Kết xuất (Native Render)**

##### 2. Dây chuyền 4 mắt xích độc lập (The 4-Layer Pipeline)

```
[1. VÙNG CHỨA DỮ LIỆU]      useSharedValue(0)
         │                   (Sống cố định trên UI Thread, không làm React re-render)
         ▼
[2. ĐỘNG CƠ BIẾN THIÊN]     withSpring(1) / withTiming(1)
         │                   (Lực đẩy: Tính toán số học ở mỗi frame 16.6ms / 8.33ms)
         ▼
[3. BỘ ÁNH XẠ GIAO DIỆN]    useAnimatedStyle(() => ({ ... }))
         │                   (Worklet: Nhận số liệu từ [1] để tạo ra Style Descriptor)
         ▼
[4. THỤ THỂ ĐẦU RA]         <Animated.View style={...} />
                             (Can thiệp trực tiếp vào Native Layer, bypass React Virtual DOM)
```

- **Mắt xích 1: `useSharedValue` — "Bình chứa dữ liệu trên UI Thread"**
  - Là **Single Source of Truth** của animation, lưu trữ con trỏ bộ nhớ chia sẻ giữa JS và C++ runtime mà không làm React re-render.
- **Mắt xích 2: `withSpring` / `withTiming` — "Động cơ tạo đà nội suy"**
  - `useSharedValue` không tự chuyển động. Gán `sv.value = 100` sẽ nhảy cóc trong 1 frame duy nhất.
  - `withSpring` (mô phỏng lò xo vật lý) hoặc `withTiming` (đường cong bezier) chia nhỏ quãng đường từ 0 ➔ 100 thành các bước nhỏ ở mỗi frame ($0 \rightarrow 12.4 \rightarrow 35.8 \rightarrow \dots \rightarrow 100$).
- **Mắt xích 3: `useAnimatedStyle` — "Bộ chuyển đổi số liệu sang thuộc tính Style"**
  - Là một Worklet tự động subscribe vào `useSharedValue`. Khi giá trị thô thay đổi từng frame, nó ánh xạ ra Style Object mới và gửi thẳng xuống C++ JSI mà không thông qua JS Thread.
- **Mắt xích 4: `Animated.View` — "Thụ thể Native bỏ qua React Virtual DOM"**
  - Lắng nghe trực tiếp từ `useAnimatedStyle` và dùng cơ chế Direct Manipulation để cập nhật trực tiếp thuộc tính `UIView` (iOS) / `android.view.View` (Android), hoàn toàn "tàng hình" đối với vòng đời render của React.

##### 3. Hai mảnh ghép ngoại lệ không cần đi đủ 4 bước

- **Ngoại lệ 1: Layout Animations (Không cần `useSharedValue` lẫn `useAnimatedStyle`)**
  - Dùng khi chỉ cần phần tử trượt/mờ dần khi xuất hiện (`entering`), biến mất (`exiting`), hoặc các phần tử tự dồn mượt mà khi xóa 1 item (`layout`):
    ```tsx
    import Animated, { FadeIn, FadeOut, LinearTransition } from 'react-native-reanimated';

    <Animated.View 
      entering={FadeIn.springify()} 
      exiting={FadeOut}
      layout={LinearTransition}
    />
    ```
- **Ngoại lệ 2: Cử chỉ vuốt chạm (Gestures) — Không cần `withSpring` khi đang di chuyển**
  - Khi kéo thẻ 1:1 theo ngón tay, `useSharedValue` nhận trực tiếp từ `onUpdate`. Chỉ khi buông tay (`onEnd`) mới dùng `withSpring` để đàn hồi về vị trí cũ:
    ```tsx
    const translateX = useSharedValue(0);

    const pan = Gesture.Pan()
      .onUpdate((e) => {
        translateX.value = e.translationX; // Chạy trực tiếp theo tay, không qua withSpring!
      })
      .onEnd(() => {
        translateX.value = withSpring(0); // Buông tay mới dùng withSpring để nảy về!
      });
    ```

##### 4. Bảng tra cứu quyết định kỹ thuật (Decision Cheatsheet)

| Nhu cầu bài toán | Công cụ cần sử dụng | Luồng thực thi |
| :--- | :--- | :--- |
| **Phần tử tự xuất hiện/biến mất khi có dữ liệu** | Layout Animations (`entering`, `exiting`, `layout`) | Gán thẳng vào `<Animated.View>` |
| **Nút bấm co nảy khi tương tác (State Transition)** | `useSharedValue` + `withSpring` + `useAnimatedStyle` | Đi đủ 4 bước chuẩn |
| **Animation chạy theo thời gian xác định (ví dụ Spinner 1.5s)** | `useSharedValue` + `withTiming` + `withRepeat` | Đi đủ 4 bước chuẩn |
| **Vuốt kéo theo cử chỉ ngón tay (Drag / Swipe)** | `Gesture` + `useSharedValue` + `useAnimatedStyle` | Kéo trực tiếp ➔ Buông tay mới dùng `withSpring` |
| **Dữ liệu tính toán toán học phức tạp trước khi gán style** | Đệm thêm `useDerivedValue` ở giữa Bước 1 và Bước 3 | Tách logic dữ liệu khỏi logic gán Style |
---

### 8. Cấu hình Tanstack
**Thứ tự config:**\
*1.  queryClient instane (nên là singleton)*
```js
const queryClient = new QueryClient({
    defaultOptions: {
        queries: { // cho GET method
            staleTime: 5 * 60 * 1000, // thời gian mỗi lần fetch

            gcTime: 10 * 60 * 1000,   //thời gian xóa cache

            retry: 3,

            retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),

            refetchOnWindowFocus: false, // có refectch lúc focus tab không

            refetchOnMount: false,

            refetchOnReconnect: true,
        },
        mutations: { //cho POST/PUT/DELETE method
            retry: 1,
            retryDelay: 1000,
        },
    },
});
```
*2.  Tạo QueryProvider*
```tsx
import { queryClient } from './queryClient';

function QueryProvider({ children }: QueryProviderProps) {
    return (
        <QueryClientProvider client={queryClient}>
            {children}
        </QueryClientProvider>
    );
}
```

### 9. Đồng bộ Clipboard 2 chiều giữa điện thoại Android và PC (`scrcpy`)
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

## II. Thắc mắc
-TurboReactPackage: chỉ gọi các native module cần thiết khi khởi động -> tăng tốc độ start ứng dụng