# Setup Superapp sử dụng Yarn, Turporepo & Repack

## 1. Root Workspace & Turborepo
### 1.Khởi tạo file package.json của Root:
```cmd
yarn init -y
```
### 2.Cấu hình Workspace & Cài Turborepo:
Mở file package.json vừa tạo, thêm cấu hình workspaces và cài đặt turbo làm thư viện phát triển (devDependencies):
```json

{
  "name": "SuperAppShowcase",
  "private": true,
  "version": "1.0.0",
  "main": "index.js",
  "repository": "https://github.com/Xung-Chan/Super-App-Showcase.git",
  "author": "Nguyễn Mai Duy Trường <115866921+Xung-Chan@users.noreply.github.com>",
  "license": "MIT",
  "workspaces": [
    "apps/*",
    "packages/*"
  ],
  "scripts": {
    "dev": "turbo run start --parallel",
    "build": "turbo run build",
    "start": "turbo run start",
    "lint": "turbo run lint",
    "clean": "turbo run clean",
    "format": "prettier --write \"**/*.{js,ts,tsx,json}\""
  },
  "devDependencies": {
    "turbo": "latest",
    "prettier": "^3.0.0"
  },
  "packageManager": "yarn@1.22.22" //update to v4
}
```
### 3. Tạo file turbo.json ở thư mục gốc:
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["build/**", "dist/**", "android/app/build/**", "ios/build/**"]
    },
    "start": {
      "cache": false,
      "persistent": true
    },
    "lint": {
      "dependsOn": ["^lint"]
    },
    "clean": {
      "cache": false
    }
  }
}

```

## 2. Shared Packages
### 1. Tạo cấu trúc 
```cmd

mkdir packages
mkdir packages/shared-ui
cd packages/shared-ui
yarn init -y

```
### 2. Cấu hình ```package.json``` của shared-ui: Đổi tên thành @superapp/shared-ui 
```json
{
  "name": "@superapp/shared-ui",
  "version": "1.0.0",
  "main": "index.ts",
  "peerDependencies": {
    "react": "*",
    "react-native": "*"
  }
}
```
**Lưu ý:**
`peerDependencies` có tác dụng:
1. báo cho Yarn biết ủy quyền phiên bản nó sử dụng cho app nào sử dụng nó (trong trường hợp này là app nào cần shared-ui) và 
2. Sử dụng chung phiên bản trong `node_modules`
## 3. Tạo các Ứng dụng (Apps) 
### 1. Khởi tạo React Native CLI cho host-app và các mini-app:
```cmd
cd ../../ # Quay lại thư mục gốc (superapp-workspace)
mkdir apps
cd apps

npx react-native@latest init HostApp --directory host-app
npx react-native@latest init MiniAppA --directory mini-app-a
npx react-native@latest init MiniAppB --directory mini-app-b
```
### 2. Dọn các file rác không cần trong thư mục host-app và mini-app
- node_modules
- .bundle
- .git
### 3. Cài đặt lại toàn bộ từ thư mục Gốc (Root):
```cmd 
cd .. # Quay lại thư mục superapp-workspace
yarn install
```
## 4. Kết nối Shared UI vào các Apps
### 1. Mở ```package.json``` của host-app, mini-app-a, mini-app-b và thêm dòng này vào phần dependencies:
```json
"@superapp/shared-ui": "workspace:*"
```
### 2. Chạy lại yarn install ở thư mục gốc để cập nhật liên kết (symlinks).

## 4. Thay thế Metro  bằng RePack
### 1. Cài RePack cho từng Apps:
(Lưu ý: Tên workspace là trường "name" bên trong file package.json của app đó)
```cmd
yarn workspace HostApp add -D @callstack/repack
yarn workspace MiniAppA add -D @callstack/repack
yarn workspace MiniAppB add -D @callstack/repack
```
### 2. Sửa Scripts trong package.json của TỪNG APP:
Thay đổi lệnh khởi động mặc định của React Native:
```json
"scripts": {
    "start": "react-native webpack-start --config rspack.config.mjs",
  // Thay vì "react-native start" (metro)
}
```
### 3. Tạo react-native.config.js cho TỪNG APP: 
```react-native.config.js
const webpackCommands = require('@callstack/repack/commands/rspack');

module.exports = {
  commands: webpackCommands,
};

```

### 4. Tạo rspack.config.mjs cho TỪNG APP: 
```cmd
cd apps/HostApp
npx @callstack/repack-init
```

```cmd
yarn workspace host_app add @module-federation/enhanced
yarn workspace mini_app_a add @module-federation/enhanced

```
#### 1. Update the resolver configuration:

```rspack.config.mjs
output: {
  uniqueName: 'host_app',
},
resolve: {
  ...Repack.getResolveOptions(env.platform, {
    enablePackageExports: true,
    preferNativePlatform: true,
  }),
},
```
#### 2. Update the plugins  configuration:

##### 1. Host app
```mjs rspack.config.mjs
plugins: [
    new Repack.RepackPlugin(),

    new Repack.plugins.ModuleFederationPluginV2({
      name: 'host_app',
      dts: false,
      remotes: {
        mini_app_a: `mini_app_a@http://localhost:${MINI_APP_PORT}/${env.platform}/mf-manifest.json`,
      },
      shared: {
        react: {
          singleton: true,
          eager: true,
        },
        'react-native': {
          singleton: true,
          eager: true,
        },
        'react-native-safe-area-context': {
          singleton: true,
          eager: true,
        },
      },
    }),
  ],

```

##### 2. Mini app
```rspack.config.mjs
plugins: [
    new Repack.RepackPlugin(),

    new Repack.plugins.ModuleFederationPluginV2({
      name: 'mini_app_a',
      filename: "mini_app_a.container.bundle",
      dts: false,
      exposes: {
        './App': './App',
      },
      shared: {
        react: {
          singleton: true,
          eager: true,
        },
        'react-native': {
          singleton: true,
          eager: true,
        },
        'react-native-safe-area-context': {
          singleton: true,
          eager: true,
        },
      },
    }),
  ],
```
## 5. Xử lý Native Code
### 1. Đối với iOS: Trong file Podfile của cả 3 app, bạn phải sửa lại đường dẫn tìm kiếm React Native:
```cmd 
# Ví dụ sửa đường dẫn require React Native
require_relative '../../../node_modules/react-native/scripts/react_native_pods'

```
Sau đó chạy Pod install cho từng app:
```cmd
cd apps/host-app/ios && pod install

```
### 2. Đối với Android:
*File 1: android/settings.gradle (Xóa nội dung cũ và thay bằng đoạn này)*

```android/settings.gradle

pluginManagement { includeBuild("../../../node_modules/@react-native/gradle-plugin") }
plugins { id("com.facebook.react.settings") }
extensions.configure(com.facebook.react.ReactSettingsExtension){ ex -> ex.autolinkLibrariesFromCommand() }
rootProject.name = 'host_app'
include ':app'
includeBuild('../../../node_modules/@react-native/gradle-plugin')
```
*File 2: android/gradle.properties (Thêm 2 dòng này vào vị trí dưới cùng của file)*
```android/gradle.properties
REACT_NATIVE_DIR=../../../node_modules/react-native
reactNativeDir=../../../node_modules/react-native
```

*File 3: android/app/build.gradle (Tìm khối react { ... }, bỏ comment và sửa lại thành)*

```android/app/build.gradle 
react {
    root = file("../../")
    reactNativeDir = file("../../../../node_modules/react-native")
    codegenDir = file("../../../../node_modules/@react-native/codegen")
    cliFile = file("../../../../node_modules/react-native/cli.js")
}
```

## 6. Chạy ứng dụng 
```cmd
yarn dev
yarn workspace HostApp run android
```

## 7. Triển khai & Deploy Superapp (Production & OTA)

Trong kiến trúc Superapp với Re.Pack & Module Federation, quy trình triển khai được chia làm 2 phần độc lập:
1. **Mini Apps (Remotes)**: Đóng gói thành các JS Bundles + Assets và được deploy như một web - upload lên Cloud Storage / CDN (AWS S3, Cloudflare R2, Firebase Hosting, v.v.) để Host App tải từ xa (Over-The-Air Update - OTA) mà không cần chờ App Store phê duyệt.
2. **Host App (Shell)**: Đóng gói thành binary (`.apk` cho Android, `.ipa` cho iOS) và phát hành lên Google Play / App Store. Host App lúc này đóng vai trò như một trình duyệt web sẽ gọi lên các URL chứa thông tin của Mini App 

### 1. Đóng gói  Mini Apps (Production)
*Comming soon*
### 2. Đóng gói  Host App (Production)
*Comming soon*




## Knowledge:
### 1. Chunk:
Là một khối các mã nguồn của một mini app.

Sự khác biệt:
1. Đối với Metro, toàn bộ app bị nén thành một file index.bundle duy nhất
2. Đối với repack, mã nguồn được chia thành nhiều file nhỏ hơn. Mỗi file gọi là một *Chunk*

```Chunk là đoạn js được tải về dt```
### 2. URLResolver:
Vấn đề: Khi HostApp muốn chạy Mini app a thì nó chỉ biết sciptID: 'mini-app-a' chứ không bieté file chunk của mini app này được lấy ở đâu
*Giải pháp*: URLResolver là một function có nhiệm vụ: nhận vào một cái tên (scriptId) và trả về dịa chỉ tải (URL) của file chunk đó

*Ví dụ*:
- ng DEV (Máy tính):
Nó bảo: "À, mini_app_a à? Lên http://localhost:8082/mini_app_a.chunk.bundle mà lấy nhé!"

- Khi ở môi trường PROD (Phát hành thực tế):
Nó bảo: "mini_app_a phiên bản 1.0 à? Lên server AWS S3 https://my-domain.com/v1.0/mini_app_a.bundle mà tải!"

**Tóm lại: URLResolver là một cái bản đồ / danh bạ, giúp biến một cái tên trừu tượng thành một địa chỉ mạng cụ thể.*

### 3. ScriptManager :
Nó làm 3 việc chính:

- Nhận yêu cầu: Lắng nghe khi React cần render một Mini App.

- Tra cứu bản đồ: Nó gọi hàm URLResolver để hỏi xem địa chỉ lấy file ở đâu.

- Hành động: Nó kết nối internet, tải cái Chunk về, lưu vào cache (để lần sau không phải tải lại), và bơm trực tiếp đoạn code JS đó vào bộ máy (Hermes Engine) đang chạy để biến nó thành giao diện.

### 4. ScriptManager.shared.addResolver chạy khi nào
Khi người dùng mở một màn hình/ chức năng sử dụng Mini app (React.lazy() hoặc import)
### 5. Ví dụ ScriptId vs caller
![ScriptId vs Caller](assets/script-id-vs-caller.png)


### 6. Load Mini-App trong Main-App
#### 1. Dynamic import (Recommend)
- Không khai báo remotes trong rspack.config.mjs
- Không sử dụng ``` ScriptManager.shared.addResolver(async (scriptId, caller) => {``` trong mini app
=> Dùng ```registerRemotes``` và ```loadRemote```

```tsx
const FederatedMiniAppA = React.lazy(async () => {
  const mini_app_a_port = 8082;
  const mini_app_a_url = __DEV__
    ? `http://localhost:${mini_app_a_port}/${Platform.OS}/mf-manifest.json`
    : `https://your-cdn.example.com/mini_app_a/${Platform.OS}/mf-manifest.json`;

  registerRemotes([
    {
      name: 'mini_app_a',
      entry: mini_app_a_url,
    },
  ]);

  return loadRemote('mini_app_a/App') as Promise<{ default: React.ComponentType<any> }>;
});
```

*CAUTION*: Trong  ```ScriptManager.shared.addResolver(async (scriptId, caller) => {``` thêm vào đoạn mã ngăn tự phân giải URL của mini_app_a (và các chunk của nó) tại resolver cấp cao của Host App. 

```js host-app/index.js
ScriptManager.shared.addResolver(async (scriptId, caller) => {
  // Bỏ qua việc tự phân giải cho các remote/mini app động
  if (scriptId === 'mini_app_a' || caller === 'mini_app_a') {
    return;
  }

  if (__DEV__) {
    return {
      url: Script.getDevServerURL(scriptId),
      cache: false,
    };
  }

```
#### 2. Static import
```mjs rspack.config.mjs
remotes: {
  mini_app_a: `mini_app_a@http://localhost:${mini_app_a_port}/${env.platform}/mf-manifest.json`,
  mini_app_b: `mini_app_b@http://localhost:${mini_app_b_port}/${env.platform}/mf-manifest.json`,
},
```

```tsx
const FederatedMiniAppA = React.lazy(() => import('mini_app_a/App'));
```

## Thắc mắc
