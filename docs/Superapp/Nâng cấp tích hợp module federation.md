Để tiếp cận kiến trúc **SuperApp / Micro-frontend trên React Native** bài bản như một ứng dụng **FinSuperApp**, bạn có thể tham khảo **bộ từ khóa chuyên ngành** và **lộ trình nghiên cứu, thực hành từ cơ bản đến nâng cao** dưới đây.

---

## PHẦN 1: BỘ TỪ KHÓA TÌM KIẾM (KEYWORDS)

Chia theo 4 nhóm chuyên môn chính:

### 1. Bundler & Module Federation Runtime
* **`Callstack Re.Pack`**: Tool bundler chuẩn của cộng đồng React Native cho phép thay thế Metro bằng Webpack / Rspack.
* **`Rspack React Native`**: Bundler viết bằng Rust tốc độ cao tương thích Webpack, đang là xu hướng thay thế Webpack truyền thống trong Re.Pack 5+.
* **`Module Federation 2.0` / `@module-federation/runtime`**: Nền tảng chia sẻ và nạp code động từ xa.
* **`Re.Pack ScriptManager`**: Module của Callstack phụ trách tải script, xử lý sự kiện download, caching và resolve URL bundle trên mobile.
* **`mf-manifest.json` (Federation Manifest)**: File mô tả bundle đầu ra (entry, chunks, shared libraries) do build-tool tạo ra.

### 2. Thiết kế Kiến trúc (Architecture Patterns)
* **`SuperApp Architecture React Native` / `Mobile Micro-frontends (MFE)`**: Kiến trúc ứng dụng mẹ (Shell/Host) chứa các ứng dụng con (Mini-apps/Remotes).
* **`Universal Gateway Screen Pattern` / `Dynamic Remote Container`**: Mẫu thiết kế dùng **1 màn hình Host duy nhất** làm cổng nạp tham số hóa cho mọi remote miniapp.
* **`Data-Driven Remote Catalog`**: Quản lý danh sách miniapp thông qua file cấu hình tập trung thay vì code cứng từng màn hình.
* **`Two-Tier Routing / Delegated Routing Pattern`**: Mô hình phân cấp định tuyến 2 tầng (Host App phân giải Mini-app Gateway; Mini App tự xử lý nested routes nội bộ).
* **`Navigation Stack Reconstruction (Back-stack Synthesis)`**: Kỹ thuật tái tạo ngăn xếp lịch sử điều hướng khi mở màn hình sâu (deep link) nhằm tránh lỗi "Back trap" thoát app.

### 3. Tối ưu Runtime & Hiệu năng
* **`Filesystem Script Caching`**: Kỹ thuật lưu trữ bundle từ xa xuống bộ nhớ đĩa của máy (Documents/Library directory) để chạy offline hoặc tăng tốc mở lần 2.
* **`Download Progress Tracking Mobile Bundles`**: Hook vào luồng tải byte-stream của Re.Pack để đo tiến trình `0% -> 100%`.
* **`Prefetching / Prewarming Remotes`**: Tải trước và khởi tạo ngầm miniapp trong RAM (`globalThis`) lúc người dùng rảnh rỗi (idle).
* **`Host Factory / Shared Native Module Binding`**: Kỹ thuật đảm bảo host cung cấp sẵn factory cho các thư viện native (`react-native-webview`, `react-native-svg`) để remote không bị crash.

### 4. Vận hành & Bảo mật Enterprise
* **`Miniapp OTA (Over-The-Air) Hot Update`**: Cơ chế kiểm tra version mới từ backend và nạp lại bundle mới ngay tại runtime mà không cần cập nhật qua App Store / Google Play.
* **`Deeplink Dynamic Routing to Remotes`**: Bóc tách URL scheme (`myapp://miniapp/loan?...`) để điều hướng tự động vào đúng miniapp.
* **`Cross-app Event Bus` / `Shared UI Registry`**: Giao tiếp decoupled giữa Host và Miniapp mà không bị dính chặt mã nguồn.

---

## PHẦN 2: LỘ TRÌNH NGHIÊN CỨU & THỬ NGHIỆM (ROADMAP)

Dưới đây là 5 giai đoạn thực hành từ mức độ tạo POC đơn giản cho đến việc xây dựng kiến trúc hoàn thiện như **FinSuperApp**.

```mermaid
flowchart LR
    A[Giai đoạn 1<br/>POC Cơ bản] --> B[Giai đoạn 2<br/>Dynamic Container & Catalog]
    B --> C[Giai đoạn 3<br/>Deeplink Nâng cao & Deep Screen]
    C --> D[Giai đoạn 4<br/>Progress UX & Disk Caching]
    D --> E[Giai đoạn 5<br/>OTA Update & Security Scope]
```

---

### 🟢 Giai đoạn 1: POC Cơ bản (Static/Inline Federation)
**Mục tiêu:** Cho chạy thành công 1 Host App và 1 Mini App độc lập bằng Re.Pack/Rspack.

1. **Khởi tạo môi trường:**
   - Dùng Re.Pack template hoặc setup 1 Host App (Port 8081) và 1 Mini App (Port 8082).
   - Trong `rspack.config.mjs` của Mini App: cấu hình `ModuleFederationPlugin` để expose `'./App'`.
   - Trong `rspack.config.mjs` của Host App: cấu hình danh sách `shared` (`react`, `react-native` với `{ singleton: true, eager: true }`).
2. **Thử nghiệm tải cơ bản:**
   - Sử dụng cách tiếp cận `React.lazy` kết hợp `loadRemote`:
     ```tsx
     const MiniAppA = React.lazy(async () => {
       registerRemotes([{ name: 'mini_app_a', entry: 'http://localhost:8082/android/mf-manifest.json' }]);
       return loadRemote('mini_app_a/App');
     });
     ```
   - Chạy đồng thời 2 server và render `<Suspense fallback={<Loading />}><MiniAppA /></Suspense>`.
3. **Bài học rút ra ở giai đoạn này:** Hiểu về cách chia sẻ `singleton`, cơ chế `initSharing` và giới hạn của việc hardcode từng screen.

---

### 🟡 Giai đoạn 2: Tách biệt Động & Cấu trúc hóa (Dynamic Container & Catalog)
**Mục tiêu:** Chuyển sang mô hình cổng vào tập trung với một màn hình Host duy nhất (ví dụ: `RemoteAppScreen.tsx`).

1. **Xây dựng Data-driven Catalog:**
   - Tạo file `remoteAppList.ts` quản lý metadata của các miniapp:
     ```ts
     export const REMOTE_APPS = {
       mini_a: { name: 'mini_a', displayName: 'App A', port: 8082, mode: 'develop' },
       mini_b: { name: 'mini_b', displayName: 'App B', port: 8083, mode: 'develop' },
     };
     ```
2. **Tạo Universal Gateway Screen:**
   - Tạo màn hình `RemoteAppScreen.tsx` lấy `appKey` từ route params:
     ```tsx
     const RemoteAppScreen = () => {
       const route = useRoute();
       const { appKey } = route.params;
       const config = REMOTE_APPS[appKey];
       return <WrapperRSPack remoteConfig={config} moduleExpose="App" />;
     };
     ```
   - Đăng ký **duy nhất** màn hình này vào `RootNavigator` với tên `RemoteApp`.
3. **Ghép nối Deeplink cơ bản (Mở Root Mini App):**
   - Viết parser nhận `superapp://miniapp?appKey=mini_a` và điều hướng về `navigation.navigate('RemoteApp', { appKey: 'mini_a' })`.

---

### 🔵 Giai đoạn 3: Cấu hình Deeplink Nâng cao & Điều hướng Màn hình Sâu (Two-Tier Routing & Deep Screen Navigation)
**Mục tiêu:** Hiểu rõ bản chất cơ chế điều hướng URL trong React Navigation, áp dụng mô hình định tuyến 2 tầng (**Two-Tier Routing**) và custom `getStateFromPath` để Host App có thể mở thẳng vào một màn hình sâu bên trong Mini App (ví dụ: `superapp://remote-app/mini_a?path=/post/101`), đồng thời cho phép Mini App giao tiếp ngược lại với Host App qua cơ chế Decoupled Bridge.

#### 1. Bản chất cốt lõi: `navigation.navigate` vs `Linking.openURL` & `getStateFromPath`
Trong kiến trúc Super App, việc hiểu rõ sự khác biệt giữa hai cơ chế điều hướng này là điều kiện tiên quyết:

| Đặc điểm | `navigation.navigate('ScreenName', params)` | `Linking.openURL('superapp://...')` / Deeplink |
| :--- | :--- | :--- |
| **Đầu vào** | Tên màn hình (`ScreenName`) & Object tham số (`params`) | Chuỗi URL dạng text (`string`) |
| **Cơ chế xử lý** | Tạo trực tiếp Action (`NAVIGATE`) bắn thẳng vào **Reducer** của Navigator | Phải đi qua **bộ giải mã URL** để dịch từ chuỗi URL $\rightarrow$ `NavigationState` |
| **Có gọi `getStateFromPath` không?** | **TUYỆT ĐỐI KHÔNG.** Bỏ qua hoàn toàn bộ giải mã URL. | **CÓ.** Bắt buộc phải gọi `getStateFromPath` để bóc tách URL thành route. |
| **Phạm vi sử dụng** | Dùng nội bộ trong cùng 1 cây Navigator (Component có giữ `navigation` prop). | Dùng khi kích hoạt từ bên ngoài, hoặc **giao tiếp giữa các Mini App với Host App**. |

> **Khi nào `getStateFromPath` ĐƯỢC GỌI?**
> `getStateFromPath` chỉ được kích hoạt khi có một **chuỗi đường dẫn (string path)** cần chuyển đổi thành trạng thái màn hình (`NavigationState`), bao gồm **4 trường hợp**:
> 1. **Deeplink từ bên ngoài mở vào:** Người dùng click vào link từ Zalo, Facebook, Browser, Push Notification, hoặc qua CLI `npx uri-scheme open`.
> 2. **Gọi `Linking.openURL('superapp://...')` từ trong code:** Hệ điều hành Native phát sự kiện `url`, `NavigationContainer` bắt được và chuyển path vào `getStateFromPath`.
> 3. **Khi dùng hook `useLinkTo()` của React Navigation.**
> 4. **Môi trường React Native for Web:** Người dùng gõ URL trên trình duyệt web hoặc bấm Back/Forward.

#### 2. Tại sao Super App dùng `Linking.openURL` làm Decoupled Bridge?
Trong Super App / Micro-frontend:
* Mini App được đóng gói **hoàn toàn độc lập**, **không sở hữu** instance `navigation` của Host App, cũng không biết Host App có những màn hình nào (`Home`, `Settings`,...).
* **`Linking.openURL` chính là chiếc cầu nối chuẩn (Decoupled Bridge)**:
  * **Mini App muốn quay về Trang chủ Host:** Gọi `Linking.openURL('superapp://')`. Chuỗi rỗng `""` khớp với `Home: ''` trong `linkingConfig.screens`, Host tự đưa user về Home.
  * **Mini App A muốn mở Mini App B:** Gọi `Linking.openURL('superapp://remote-app/mini_b')` mà không cần import bất kỳ code nào của Mini App B.

#### 3. Triển khai Custom `getStateFromPath` tại Host App (Tầng 1 - Gateway)
Để hỗ trợ mở màn hình sâu bên trong Mini App (ví dụ: `superapp://remote-app/mini_a?path=/post/101`), Host App cấu hình Native Scheme và custom `getStateFromPath`:

1. **Khai báo Native Scheme (`AndroidManifest.xml`):**
   ```xml
   <intent-filter>
       <action android:name="android.intent.action.VIEW" />
       <category android:name="android.intent.category.DEFAULT" />
       <category android:name="android.intent.category.BROWSABLE" />
       <!-- Khai báo scheme mà app sẽ đón nhận -->
       <data android:scheme="superapp" />
   </intent-filter>
   ```

2. **Custom `getStateFromPath` (`deeplinkConfig.ts`):**
   Thay vì để React Navigation parse tĩnh, ta chặn tại `getStateFromPath` để phân tích `scope`, `appKey` và trích xuất sub-path `path` truyền vào params của màn hình `RemoteApp`:
   ```ts
   import { getStateFromPath as getStateFromPathDefault } from '@react-navigation/native';
   import { REMOTE_APPS } from '../../constants/remoteAppList';

   export const getStateFromPath: typeof getStateFromPathDefault = (path, options) => {
     // path nhận vào ví dụ: "remote-app/mini_a?path=/post/101"
     const [hostPart, queryString] = path.split('?');
     const [scope, appKey] = hostPart.split('/');

     if (scope === 'remote-app' && appKey && REMOTE_APPS[appKey]) {
       // Trích xuất sub-path từ query string
       const queryParams = new URLSearchParams(queryString || '');
       const subPath = queryParams.get('path') || undefined;

       return {
         routes: [
           {
             name: 'RemoteApp',
             params: {
               appKey,
               path: subPath ? decodeURIComponent(subPath) : undefined,
             },
           },
         ],
       };
     }

     return getStateFromPathDefault(path, options);
   };
   ```

3. **Gắn vào `NavigationContainer` qua `linkingConfig` (`deeplinkHandler.ts`):**
   ```ts
   export const linkingConfig: LinkingOptions<RootStackParamList> = {
     prefixes: ['superapp://'],
     config: {
       screens: {
         Home: '',
         RemoteApp: 'remote-app/:appKey',
       },
     },
     getStateFromPath,
   };
   ```

4. **Chuyển tiếp `path` từ `RemoteAppScreen` xuống Mini App:**
   ```tsx
   export const RemoteAppScreen = () => {
     const route = useRoute();
     const { appKey, path } = route.params;
     const remoteConfig = REMOTE_APPS[appKey];
     return <WrapperRSPack remoteConfig={remoteConfig} moduleExpose="App" initialRoute={path} />;
   };
   ```
#### 4. Phân giải Route & Tái tạo Ngăn xếp tại Mini App (Tầng 2 - Internal Resolver) 
Mini App nhận `path` từ Host App chuyển giao và thực hiện định tuyến nội bộ:

1. **Xử lý Cold Start & Warm Start:**
   * **Cold Start (Khởi tạo lần đầu):** Mini App nhận prop `initialRoute={path}` từ Wrapper, xác định màn hình đích cần mở khi stack được dựng.
   * **Warm Start (Mini App đang mở nền):** Lắng nghe sự kiện URL qua `Linking.addEventListener('url', ...)` hoặc qua Cross-app Event Bus (`miniappDeeplinkEvents` trên `globalThis`) để `navigate` ngay tới màn hình mới mà không cần re-mount bundle:
     ```ts
     useEffect(() => {
       const sub = Linking.addEventListener('url', ({ url }) => {
         const { subPath } = parseMiniAppUrl(url);
         if (subPath) navigateToInternalRoute(subPath);
       });
       return () => sub.remove();
     }, []);
     ```

2. **Tái tạo Ngăn xếp Lịch sử (Navigation Stack Reconstruction - Tránh Back Trap):**
   * **Vấn đề "Back Trap":** Nếu nhảy thẳng vào màn hình sâu (ví dụ: `PostDetailScreen`), ngăn xếp điều hướng chỉ có 1 màn hình. Khi người dùng nhấn nút Back (hoặc vuốt cử chỉ quay lại), ứng dụng sẽ văng thẳng ra ngoài Host App.
   * **Giải pháp:** Sử dụng `navigationRef.resetRoot()` để dựng sẵn cây lịch sử có `HomeScreen` nằm dưới đáy:
     ```tsx
     navigationRef.resetRoot({
       index: 1,
       routes: [
         { name: 'PostManagementScreen' }, // Màn hình gốc Mini App
         { name: 'PostDetailScreen', params: { postId: '101' } }, // Màn hình sâu đích
       ],
     });
     ```
   * Nhờ đó, người dùng nhấn Back sẽ quay về danh sách bài viết trong Mini App trước khi nhấn Back lần nữa để về Host App.

---
//Đến đây rồi

### 🟠 Giai đoạn 4: Nâng cao UX & Quản lý Cache Đĩa (Progress UX & Disk Caching)
**Mục tiêu:** Loại bỏ màn hình loading xoay tròn mù quáng, hỗ trợ mở offline và tăng tốc độ nạp.

1. **Hook vào Re.Pack `ScriptManager` để đo tiến trình tải:**
   - Không dùng `loadRemote` mặc định của Webpack, sử dụng API cấp thấp của Callstack:
     ```ts
     import { ScriptManager } from '@callstack/repack/client';

     ScriptManager.shared.addResolver(async (scriptId, caller) => {
       // Tự động resolve URL dựa trên manifest và CDN
     });

     // Theo dõi tiến trình tải byte-stream
     ScriptManager.shared.on('loading', ({ scriptId }) => ...);
     ScriptManager.shared.on('loaded', ({ scriptId }) => ...);
     ```
   - Đưa tiến trình `percentComplete` ra UI thanh tiến trình (`0% -> 100%`).
2. **Quản lý Cache trên Ổ đĩa máy (Filesystem):**
   - Tích hợp `react-native-file-access` hoặc `react-native-fs`.
   - Lưu bundle tải về vào thư mục `${Dirs.DocumentDir}/scripts/`.
   - Cơ chế dọn rác: Xóa file script của version cũ khi có version mới (`removeOldBundle`).
3. **Bảo vệ Native Module (Host Factory Guard):**
   - Tạo hàm guard `ensureSharedNativeModules()` để require trước các thư viện như `react-native-webview`, tránh lỗi `undefined factory` khi miniapp chạy.

---

### 🔴 Giai đoạn 5: Chuyên sâu Enterprise (OTA Update, Prefetch & Security Boundaries)
**Mục tiêu:** Hoàn thiện vòng đời sản phẩm quy mô lớn chuẩn ngân hàng / tài chính.

1. **Xây dựng cơ chế OTA Hot-Update:**
   - Thiết lập một API Backend giả lập `GET /api/miniapp/get-latest-version`.
   - Viết hook `checkNewVersion()`: Khi mở miniapp, so sánh version trên máy với version từ API.
   - Nếu có version mới:
     - Hiển thị pop-up hỏi người dùng: *"Đã có bản cập nhật mới, bạn có muốn tải lại không?"*.
     - Gọi `reload()`: Xóa cache script hiện tại -> tải bundle mới -> nạp lại container.
2. **Tối ưu Prefetching (Tải ngầm 0ms latency):**
   - Viết hàm `prefetchMiniApps(['mini_a', 'mini_b'])`: Gọi nạp manifest và lưu component sẵn vào `globalThis` ngay khi ứng dụng Host vừa khởi động xong. Khi user click vào, app mở lên ngay lập tức.
3. **Session & Security Scoping:**
   - Tạo cơ chế kiểm tra Token Scope và Session Expiration trước khi render Remote component (ví dụ: thông qua hook `useMiniappFeatureSession` tại Host App).
   - Tự động ngắt kết nối và quay về `Home` nếu phiên của miniapp hết hạn.

---

### 📚 Tài liệu & Repositories đề xuất đọc đầu tiên:
1. **Callstack Re.Pack Documentation:** [https://re-pack.dev/](https://re-pack.dev/) (Đọc kỹ mục *Module Federation* và *ScriptManager API*).
2. **Module Federation Official Docs:** [https://module-federation.io/](https://module-federation.io/) (Nghiên cứu về Runtime API và Manifest).
3. **Callstack Re.Pack Examples Github:** Tìm repo `callstack/repack-examples` nhánh có project SuperApp / Module Federation để xem code mẫu thực tế.