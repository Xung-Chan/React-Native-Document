# Quy Trình Build & Deploy Mini App Lên GitHub Pages

Tài liệu này tổng hợp toàn bộ kiến trúc, cấu hình và quy trình tự động hóa (CI/CD) để đóng gói và phát hành bundle của **Mini App A** lên **GitHub Pages CDN**, đồng thời nạp động (Dynamic Remote Loading) vào **Host App** thông qua **Module Federation (Re.Pack / Rspack)**.

---

## 1. Sơ Đồ Kiến Trúc Hoạt Động

```mermaid
flowchart TD
    subgraph Repo["Super-App-Showcase Monorepo"]
        submodule["apps/mini-app-a (Git Submodule)"]
        workflow[".github/workflows/jekyll-gh-pages.yml"]
    end

    subgraph CI["GitHub Actions (Ubuntu Runner)"]
        step1["1. Checkout with submodules: recursive"]
        step2["2. Setup Node 22 & Yarn Berry (v4.18.0)"]
        step3["3. Build Bundle Android + iOS (Rspack Production)"]
        step4["4. Deploy dist/ to branch gh-pages"]
    end

    subgraph CDN["GitHub Pages Hosting (CDN)"]
        dist["Branch: gh-pages"]
        manifest["/android/mf-manifest.json\n/ios/mf-manifest.json\nchunks & .nojekyll"]
    end

    subgraph HostApp["Host App (React Native)"]
        screen["MiniAppScreenA.tsx"]
        mf["registerRemotes() -> loadRemote('mini_app_a/App')"]
    end

    submodule -->|Push code / Trigger| workflow
    workflow --> step1 --> step2 --> step3 --> step4
    step4 -->|Publish| dist
    dist --> manifest
    manifest -->|Fetch Manifest & JS Chunks| mf
    mf --> screen
```

---

## 2. Các Thành Phần Cấu Hình Cốt Lõi

### 2.1. Cấu hình Bundler của Mini App A `apps/mini-app-a/rspack.config.mjs`

Để Host App có thể tải các file chunks từ GitHub Pages mà không bị lỗi sai đường dẫn (Public Path), `rspack.config.mjs` của Mini App đã được cấu hình đường dẫn tuyệt đối:

```javascript
const GITHUB_REPO_NAME = 'Super-App-Showcase';
const GITHUB_USER_OR_ORG = 'xung-chan';

export default Repack.defineRspackConfig(env => {
  const publicPath = env.dev
    ? `http://localhost:8082/${env.platform}/`
    : `https://${GITHUB_USER_OR_ORG}.github.io/${GITHUB_REPO_NAME}/${env.platform}/`;

  return {
    output: {
      uniqueName: 'mini_app_a',
      clean: true,
      path: path.resolve(__dirname, `dist/${env.platform}`),
      publicPath, // Đảm bảo các chunk con được tải đúng từ CDN
    },
    plugins: [
      new Repack.plugins.ModuleFederationPluginV2({
        name: 'mini_app_a',
        filename: 'mini_app_a.container.bundle',
        exposes: {
          './App': './App',
        },
        shared: getSharedDependencies({ eager: false }),
      }),
    ],
  };
});
```

### 2.2. Lệnh Build trong `apps/mini-app-a/package.json`

```json
"scripts": {
  "build:android": "react-native webpack-bundle --platform android --dev false --config rspack.config.mjs",
  "build:ios": "react-native webpack-bundle --platform ios --dev false --config rspack.config.mjs",
  "build:gh-pages": "yarn build:android && yarn build:ios && touch dist/.nojekyll"
}
```

> [!IMPORTANT]
> **File `.nojekyll`**: GitHub Pages mặc định xử lý nội dung qua trình phân tích Jekyll. Jekyll sẽ tự động bỏ qua các file/thư mục bắt đầu bằng dấu gạch dưới (`_`) hoặc các file bundle đặc biệt. File `dist/.nojekyll` là bắt buộc để GitHub Pages phục vụ nguyên vẹn toàn bộ bundle tĩnh.

---

### 2.3. Workflow CI/CD `.github/workflows/jekyll-gh-pages.yml`

Workflow tự động chạy khi push lên nhánh `main` hoặc kích hoạt thủ công từ tab **Actions**:

```yaml
name: Build and Deploy Mini App to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      # 1. Kéo toàn bộ code bao gồm cả Git Submodule
      - name: 1. Checkout source code
        uses: actions/checkout@v4
        with:
          submodules: recursive

      # 2. Cài đặt Node 22 (LTS)
      - name: 2. Setup Node.js (v22)
        uses: actions/setup-node@v4
        with:
          node-version: 22

      # 3. Kích hoạt Corepack cho Yarn Berry (v4.18.0)
      - name: 3. Enable Corepack & Setup Yarn Berry
        run: |
          corepack enable
          corepack prepare yarn@4.18.0 --activate

      # 4. Cài đặt Dependencies đảm bảo tính toàn vẹn của lockfile
      - name: 4. Install Dependencies
        run: yarn install --immutable

      # 5. Build Mini App A cho cả Android và iOS
      - name: 5. Build Mini App for Android & iOS
        env:
          NODE_ENV: production
        run: |
          yarn workspace mini_app_a build:gh-pages

      # 6. Đảm bảo file .nojekyll luôn có mặt
      - name: 6. Đảm bảo file .nojekyll tồn tại
        run: |
          touch apps/mini-app-a/dist/.nojekyll

      # 7. Đẩy thư mục dist lên nhánh gh-pages
      - name: 7. Deploy to GitHub Pages Branch
        uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./apps/mini-app-a/dist
          publish_branch: gh-pages
          force_orphan: true
          commit_message: "Auto-deploy mini app bundle [skip ci]"
```

---

### 2.4. Cấu hình Nạp Remote tại Host App `apps/host-app/src/screens/MiniAppScreenA.tsx`

Trong Host App, sử dụng hàm `registerRemotes` và `loadRemote` của Module Federation Enhanced Runtime:

```typescript
const GITHUB_REPO_NAME = 'Super-App-Showcase';
const GITHUB_USER_OR_ORG = 'xung-chan';

const FederatedMiniAppA = React.lazy(async () => {
  // Cờ cho phép ép tải từ GitHub Pages CDN ngay cả khi đang chạy Dev Server
  const USE_REMOTE_CDN = true; 

  const mini_app_a_port = 8082;
  const mini_app_a_url =
    __DEV__ && !USE_REMOTE_CDN
      ? `http://localhost:${mini_app_a_port}/${Platform.OS}/mf-manifest.json`
      : `https://${GITHUB_USER_OR_ORG}.github.io/${GITHUB_REPO_NAME}/${Platform.OS}/mf-manifest.json`;

  registerRemotes([
    {
      name: 'mini_app_a',
      entry: mini_app_a_url,
    },
  ]);

  return loadRemote('mini_app_a/App') as Promise<{
    default: React.ComponentType<any>;
  }>;
});
```

---

## 3. Các Bước Thao Tác Triển Khai (Step-by-Step)

### Bước 1: Cấu hình GitHub Repository một lần đầu
1. Vào repository GitHub: **Settings** > **Pages**.
2. Tại mục **Build and deployment**:
   - **Source**: Chọn `Deploy from a branch`.
   - **Branch**: Chọn `gh-pages` / thư mục `/(root)`.
   - Nhấn **Save**.

### Bước 2: Thực hiện thay đổi và Push code
Mỗi khi có cập nhật trong Mini App hoặc Host App:
```powershell
# 1. Kiểm tra trạng thái thay đổi
git status

# 2. Add và commit
git add .
git commit -m "feat: update mini-app-a feature and remote configs"

# 3. Đẩy lên nhánh main
git push origin main
```

### Bước 3: Kiểm tra tiến trình trên GitHub Actions
1. Vào tab **Actions** trên GitHub.
2. Kiểm tra workflow **Build and Deploy Mini App to GitHub Pages** chạy qua 7 bước màu xanh lá.
3. Sau khi hoàn thành, truy cập kiểm tra link manifest trên trình duyệt:
   - Mini App A (Android): `https://xung-chan.github.io/Super-App-Showcase/mini_app_a/android/mf-manifest.json`
   - Mini App A (iOS): `https://xung-chan.github.io/Super-App-Showcase/mini_app_a/ios/mf-manifest.json`
   - Mini App B (Android): `https://xung-chan.github.io/Super-App-Showcase/mini_app_b/android/mf-manifest.json`
   - Mini App B (iOS): `https://xung-chan.github.io/Super-App-Showcase/mini_app_b/ios/mf-manifest.json`

---

## 4. Hướng Dẫn Kiểm Thử Trên Máy Local

| Chế độ | Cấu hình trong `MiniAppScreenA.tsx` | Điều kiện môi trường |
| :--- | :--- | :--- |
| **Test Localhost (Dev)** | `USE_REMOTE_CDN = false` | Bật cả 2 dev server: Host (8081) và Mini App (8082). <br>Chạy: `adb reverse tcp:8081 tcp:8081` & `adb reverse tcp:8082 tcp:8082`. |
| **Test GitHub Pages (CDN)** | `USE_REMOTE_CDN = true` | Chỉ cần bật Host App Dev Server (`npm start`). Mini App sẽ được nạp trực tiếp qua Internet từ GitHub Pages. |
| **Production APK** | Mặc định (Tự động ăn nhánh CDN) | Build file APK Release (`./gradlew assembleRelease`). Ứng dụng chạy độc lập không phụ thuộc máy tính. |

---

## 5. Những Điểm Cần Lưu Ý & Khắc Phục Lỗi Thường Gặp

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
