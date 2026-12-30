# Publish Library lên Npm

## I. Mục lục 


## II. Quy trình
### 1. Tạo Template  
```cmd
npx create-react-native-library@latest packages/ekyc-sdk
```

Sẽ tạo được cấu trúc library như sau:

```
react-native-awesome-module/
├── android/          # Mã nguồn Kotlin/Java & build.gradle cho Android
├── ios/              # Mã nguồn Swift/Obj-C & Podspec cho iOS
├── src/              # Mã nguồn TypeScript/JavaScript (Bridge)
├── example/          # Ứng dụng React Native mẫu để test thư viện cục bộ
├── package.json      # File cấu hình của thư viện
└── bob.config.js     # Cấu hình compiler (Builder Bob)
```
### 2. Chỉnh cấu hình publish sang public  
```
"publishConfig": {
    ...
    "access": "public"
}

```
### 3. Code module & viết REAME.md
Tiến hành code và viết `README.md` hướng dẫn người sử dụng về library

### 4. Kiểm thử trong example
Tiến hành kiểm thử các `function` được export trong ứng dụng `example`


### 5. Kiểm tra lại 

```cmd
yarn typecheck
yarn lint --fix
yarn prepare
npm pack --dry-run

```
### 6. Publish lên npm
>**Nếu chưa login**:
```
npm login
npm whoami
```

#### Cách 1: Publish trực tiếp (Đơn giản & Nhanh)
```bash
# 1. Build thư viện
yarn prepare

# 2. Publish (bắt buộc cờ --access public vì là scoped package)
npm publish --access public
```

---

#### Cách 2: Sử dụng `release-it` (Khuyên dùng - Đã cấu hình sẵn trong project)
Project của bạn đã cài sẵn `release-it` và `@release-it/conventional-changelog`. Công cụ này sẽ tự động:
- Hỏi bạn phiên bản version mới (patch / minor / major).
- Tự động chạy build (`yarn prepare`).
- Tạo Git commit, Git tag và Release trên GitHub.
- Publish package lên npm.

```bash
# Đảm bảo bạn đã commit toàn bộ code trước khi chạy
git add .
git commit -m "feat: complete ekyc sdk core implementation"

# Chạy release
yarn release
# hoặc:
npx release-it
```

>**Nếu bị lỗi**
```cmd
npm error code E403
npm error 403 403 Forbidden - PUT https://registry.npmjs.org/@xungchan%2fekyc-core - Two-factor authentication or granular access token with bypass 2fa enabled is required to publish packages.
npm error 403 In most cases, you or one of your dependencies are requesting a package version that is forbidden by your security policy, or on a server you do not have access to.
npm error A complete log of this run can be found in: C:\Users\truongnmd2\AppData\Local\npm-cache\_logs\2026-08-11T08_41_08_072Z-debug-0.log
ERROR Process exited with code 1
```
**Giải pháp**:
- Tạo access token   npmjs.com
- Dán token vừa tạo vào `C:\Users\truongnmd2\.npmrc`

---

### 4. Kiểm tra sau khi Publish

1. Truy cập đường dẫn: `https://www.npmjs.com/package/@xungchan/ekyc-core` để kiểm tra package đã hiển thị.
2. Thử cài đặt vào một project React Native độc lập để kiểm tra hoạt động:
   ```bash
   npm install @xungchan/ekyc-core
   ```


# Thắc mắc
## 1. Làm sao `example` có thể hiểu được import từ thư viện cha mà không cần khai báo trong `package.json`
-> toàn bộ hệ thống build đã được cấu hình để trỏ trực tiếp @xungchan/ekyc-core về mã nguồn của thư mục cha (..), giúp lập trình viên có thể test và hot-reload mã nguồn của thư viện ngay lập tức mà không cần build hay publish lên npm.
Các file cấu hình: 
```json root/tsconfig.json
"compilerOptions": {
  "paths": {
    "@xungchan/ekyc-core": ["./src/index"]
  }
}

```

```json root/package
"name": "@xungchan/ekyc-core",
"exports": {
    ".": {
        "xungchan-ekyc-core-source": "./src/index.tsx",
    ...
  }
}
```
```js root/example/metro.config.js
const root = path.resolve(__dirname, '..');

const config = withMetroConfig(getDefaultConfig(__dirname), {
    root,
  dirname: __dirname,
  conditions: ['xungchan-ekyc-core-source'],
});

```
```js root/example/label.config.js
const { getConfig } = require('react-native-builder-bob/babel-config');
const pkg = require('../package.json');
const root = path.resolve(__dirname, '..');

module.exports = getConfig(..., { root, pkg });

```

```js root/example/react-native.config.js
dependencies: {
  [pkg.name]: { // '@xungchan/ekyc-core'
    root: path.join(__dirname, '..'),
    platforms: {
      ios: {},
      android: {},
    },
  },
}

```


## 2. Những field cấu hình publish npm


## 3. So sánh 2 kiểu publish
Sự khác nhau giữa **Cách 1 (`npm publish`)** và **Cách 2 (`yarn release` / `release-it`)** nằm ở mức độ **tự động hóa** và **quản lý vòng đời phiên bản (Release Lifecycle)**:

---

### 📊 Bảng so sánh chi tiết

| Tiêu chí | Cách 1: `npm publish --access public` | Cách 2: `yarn release` (`release-it`) |
| :--- | :--- | :--- |
| **Bản chất** | Lệnh gốc của `npm` để đẩy package lên registry | Bộ công cụ tự động hóa toàn bộ quy trình phát hành |
| **Tăng version (`package.json`)** | ❌ **Thủ công**: Bạn phải tự sửa `"version": "0.1.1"` bằng tay | ✅ **Tự động**: Hỏi và tự nâng version (patch, minor, major) |
| **Build mã nguồn (`bob build`)** | ⚠️ Cần nhớ chạy `yarn prepare` trước khi publish | ✅ **Tự động**: Tự kích hoạt script build trước khi đóng gói |
| **Tạo Git Commit & Tag** | ❌ Không tạo (bạn phải tự `git commit` & `git tag`) | ✅ **Tự động**: Tạo commit `chore: release v0.1.1` và tag `vv0.1.1` |
| **Tạo GitHub Release & Changelog** | ❌ Không có | ✅ **Tự động**: Tạo Release trên GitHub + trích xuất Changelog từ commit |
| **Đẩy package lên npm** | ✅ Có | ✅ Có (tự động chạy sau khi các bước trên hoàn tất) |

---

### 🔍 Chi tiết từng cách hoạt động:

#### 1. Cách 1: `npm publish --access public`
- **Cách hoạt động**: Lệnh này chỉ làm **duy nhất một việc**: nén các file trong project và upload trực tiếp lên registry `npmjs.com`.
- **Hạn chế**:
  - Nếu bạn publish lại mà quên tăng số `version` trong `package.json`, npm sẽ báo lỗi `E403: You cannot publish over the previously published versions`.
  - Không đồng bộ lịch sử phiên bản giữa mã nguồn trên GitHub/Git và gói trên npm.
- **Khi nào nên dùng**:
  - Khi bạn vừa sửa nhanh một lỗi khẩn cấp mà không muốn tạo commit release/tag Git.
  - Khi bạn cấu hình CI/CD (GitHub Actions) tự động publish khi có sự kiện đẩy code.

---

#### 2. Cách 2: `yarn release` (Khuyên dùng cho thư viện mã nguồn mở)
- **Cách hoạt động**: `release-it` (được cấu hình trong [package.json](file:///d:/SourceCode/SuperAppShowcase/packages/ekyc-sdk/package.json#L152-L170)) thực hiện chuỗi hành động chuẩn của một thư viện chuyên nghiệp:
  1. Hỏi bạn muốn bump version nào (vd: `0.1.0` ➔ `0.1.1` hoặc `0.2.0`).
  2. Tự động chạy `bob build` (`prepare`).
  3. Cập nhật `version` vào `package.json`.
  4. Tạo Git commit và gán Git Tag (vd: `v0.1.0`).
  5. Đẩy Git commit/tag lên GitHub repo.
  6. Tạo GitHub Release.
  7. Thực hiện lệnh publish gói lên npm.
- **Lợi ích**: Giúp repo Git và gói trên npm luôn đồng bộ 100%, không bị quên bất kỳ bước nào.

---

### 💡 Gợi ý thực hiện lúc này:
Vì tài khoản npm **`xungchan`** của bạn đã đăng nhập thành công (`npm whoami` ra `xungchan`), nếu đây là lần đầu tiên phát hành phiên bản `0.1.0`:
- **Nhanh nhất**: Chạy `npm publish --access public`
- **Chuẩn quy trình**: Chạy `yarn release` hoặc `npx release-it`