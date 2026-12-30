# 1. Quy trình phát triển

## Giai đoạn 1: SIT

### Giai đoạn 1.1: Dev (SIT DEBUG)
- **Overview:** là giai đoạn **các dev** thực hiện code trên máy local bằng data mock hoặc data từ api for dev
- **Nhánh:** các nhân của các thành viên tham gia dev hoặc nhánh theo feature, fix bug, chore
  - `dev_<username>/develop`
  - `feat/<version>/<name>`
  - `fix/<name>`
- **Ứng dụng chạy bằng:**
  - dev server (metro)
  - mode: `sitDebug`
  - Kết nối với mini-app: tuỳ vào mini-app có đang được phát triển mà sẽ được cấu hình kết nối bằng local server dev hay remote cdn mini-app bằng biến mode( develop/ production)

### Giai đoạn 1.2: Tích hợp phiên bản
- **Overview:** là giai đoạn **tech lead** merge các feat, fix bug, hay cập nhật từ các nhánh dev ở giai đoạn trước vào một nhánh duy nhất tổng hợp thành một phiên bản. Giai đoạn sau sẽ build dựa vào nhánh này. Dữ liệu và cách chạy ứng dụng sẽ i chang giai đoạn trước
- **Nhánh:** `integration/<version>`
  - Merge các nhánh feat, fix, chore... into `integration/<version>`

### Giai đoạn 1.3: Kiểm thử tích hợp hệ thống - SIT (System Integration Testing) - SIT RELEASE
- **Overview:**
  - Là giai đoạn các **Tech Lead** tạo merge request deploy ra output: APK( android), IPA( ios) cho tester tiến hành test. Quá trình deploy sẽ được tự động CI bằng Jenkin/ Git Action
  - Là giai đoạn các **Tester/QC/QC** kiểm tra ứng dụng bằng file APK được build cho Tester và tài khoản test được cấp trong môi trường SIT
- **Nhánh:** Merge Request từ **`integration/<version>`** -> **`build/sit`**
- **Ứng dụng chạy bằng:**
  - Mode: `sitRelease`
  - Host-app: APK/IPA
  - Mini-app: Gọi bằng phiên bản được deploy thành cách bundle và deploy lên server

---

## Giai đoạn 2: UAT
- **Overview:**
  - Là giai đoạn các **Tech Lead** tạo merge request deploy ra output: APK( android), IPA( ios) cho tester tiến hành test trong môi trường UAT. Quá trình deploy sẽ được tự động CI bằng Jenkin/ Git Action
  - Là giai đoạn các **Tester/QC/QC** kiểm tra ứng dụng bằng file APK được build cho Tester và tài khoản test được cấp trong môi trường UAT
- **Nhánh:** Merge Request từ **`integration/<version>`** -> **`build/uat`**
- **Ứng dụng chạy bằng:**
  - Mode: `uatRelease`
  - Host-app: APK/IPA
  - Mini-app: tương tự với giai đoạn trước
- **Dữ liệu:** api data được lấy từ DB for test nhưng data ở UAT ổn định hơn SIT và sát với dữ liệu thật hơn

---

## Giai đoạn 3: RC - Kiểm thử tiền phát hành
- **Overview:**
  - Là giai đoạn các **Tech Lead** tạo merge request deploy ra output: APK( android), IPA( ios) cho tester tiến hành test trong môi trường RC. Quá trình deploy sẽ được tự động CI bằng Jenkin/ Git Action
  - Là giai đoạn các **Tester/QC/QC** kiểm tra ứng dụng bằng file APK và tài khoản test được cấp trong môi trường RC một cách có kiểm soát và tuân thủ nghiêm ngặt do sử dụng DB thật.
- **Nhánh:**
  - Tạo nhánh `release/<version>` : đóng băng feature, không nhận thêm feature mới
  - Tạo MR từ `release/<version>` -> **`build/rc`** : CI ra APK for RC test
  - Nếu phát hiện bug ở giai đoạn RC: fix trực tiếp trên `release/<version>` (build lại `build/rc`), và sau khi release lên `main` cần **merge / cherry-pick ngược về `integration`** để tránh mất bugfix ở phiên bản sau.
- **Ứng dụng chạy bằng:**
  - Mode: `rcRelease`
  - Host-app: APK/IPA/Google Store nội bộ
  - Mini-app: tương tự với giai đoạn trước
- **Dữ liệu:** api data được lấy từ DB thật

---

## Giai đoạn 4: Production
- **Overview**
- **Nhánh:**
  - Khi bản RC đã được duyệt (RC Approved), tạo Release MR từ `release/<version>` -> **`main`**
- **Ứng dụng chạy bằng:**
  - Mode: `productionRelease`
  - Host-app: Google Play / App Store
  - Mini-app: tương tự với giai đoạn trước
- **Dữ liệu:** api data được lấy từ DB thật

---

## Lưu ý thực tế Git Flow: Xử lý bug ở giai đoạn Release / RC

Khi phát hiện lỗi trong quá trình kiểm thử **RC** (đã đóng băng feature trên `release/<version>`):

1. **Sửa lỗi trực tiếp trên `release/<version>`** *(hoặc tách nhánh `fix/*` từ `release/<version>` rồi merge ngược lại vào `release/<version>`)* — **không** nhận thêm feature mới từ `integration`.
2. **Build lại `build/rc`**: tạo MR từ `release/<version>` -> **`build/rc`** để QC kiểm thử lại trên môi trường RC (DB thật).
3. **Phát hành lên `main`**: chỉ tạo Release MR `release/<version>` -> **`main`** sau khi bản RC mới nhất đã **RC Approved**.
4. **Back-merge / Cherry-pick ngược về `integration` (hoặc `develop`)**: bắt buộc đồng bộ các commit fix từ `release/<version>` / `main` quay ngược về nhánh tích hợp để **tránh mất bugfix ở phiên bản sau (regression)**.

```bash
# Ví dụ sau khi fix bug trên release/v1.2.0 và phát hành lên main
git checkout integration/v1.2.0
git merge release/v1.2.0
# Hoặc chỉ lấy đúng commit bugfix:
# git cherry-pick <commit-hash>
git push origin integration/v1.2.0
```


---

# 2. Nguyên tắc hoạt động của Môi trường (`.env`) và Chế độ Build (`Debug` / `Release`)

1. **File `.env` quyết định loại Database được sử dụng:**
   - Thông qua các biến cấu hình URL trong `.env` (tương ứng với các môi trường `sit`, `uat`, `rc`, `production`), ứng dụng sẽ quyết định kết nối tới **Database / API Server** nào (DB dev/SIT, DB UAT hay DB Production) cũng như địa chỉ **Remote CDN** của môi trường đó.

2. **Chế độ Build (`Debug` / `Release` - biến `__DEV__`) quyết định cách chạy ứng dụng và Mini-app:**
   - **`Debug` (`__DEV__ === true`):** Cho phép ứng dụng chạy bằng **Local Dev Server** (Metro / Re.Pack bundler trên máy dev) hoặc kết hợp với điều kiện `mode` (`__DEV__ && mode === 'develop'`) để quyết định mini-app nào chạy qua Local Dev Server, mini-app nào tải từ Remote CDN.
   - **`Release` (`__DEV__ === false`):** Ứng dụng chạy độc lập bằng file **APK / IPA** và tải mini-app từ **Remote CDN**.

3. **Việc chạy bằng Dev Server không ảnh hưởng đến việc gọi đến DB UAT và Production:**
   - **Local Dev Server** chỉ đóng vai trò biên dịch và cung cấp mã nguồn giao diện/logic (JS bundle) để lập trình viên sửa code nóng (Hot Reload) và gỡ lỗi (Debug).
   - Luồng gọi dữ liệu về **DB Dev/SIT, DB UAT hay DB Production** hoàn toàn độc lập và chỉ phụ thuộc vào biến URL trong `.env` (ví dụ: khi chạy `uatDebug` bằng Dev Server, ứng dụng vẫn gọi thẳng đến DB UAT để tái hiện lỗi).

4. **Chế độ `Release` luôn sử dụng Mini-app qua Remote CDN:**
   - Khi Host-app được đóng gói ở chế độ `Release` (`sitRelease`, `uatRelease`, `rcRelease`, `productionRelease` $\rightarrow$ `__DEV__ === false`), bất kể cấu hình `mode` là `develop` hay `production`, ứng dụng sẽ **luôn luôn gọi đến các mini-app thông qua Remote CDN**.


## 2.1. Bảng tương quan lựa chọn kết nối Mini-app (Local Dev Server vs Remote CDN)

Công thức kiểm tra trong code: **`if (__DEV__ && mode === 'develop')`**

### A. Bảng ma trận nhanh (2 chiều)

| Cấu hình `mode` Mini-App \ Chế độ Build Host-App | `Debug` (`__DEV__ = true`)<br/>*(Chạy bằng Metro Dev Server)* | `Release` (`__DEV__ = false`)<br/>*(Đóng gói thành APK / IPA)* |
| :--- | :---: | :---: |
| **`mode = develop`**<br/>*(Đang phát triển)* | **Local Dev Server**<br/>*(VD: `http://localhost:9005`)* | **Remote CDN**<br/>*(Tải bundle từ Server CDN)* |
| **`mode = production / release`**<br/>*(Đã đóng gói)* | **Remote CDN**<br/>*(Tải bundle từ Server CDN)* | **Remote CDN**<br/>*(Tải bundle từ Server CDN)* |

### B. Bảng chi tiết từng trường hợp

| Chế độ Build Host-App | Giá trị `__DEV__` | Cấu hình `mode` của Mini-app | Kết quả `__DEV__ && mode === 'develop'` | Cách kết nối Mini-app | Ngữ cảnh sử dụng thực tế |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **`Debug`**<br/>*(vd: `sitDebug`)* | `true` | `develop` | **`true`** | **Local Dev Server**<br/>*(localhost:9005...)* | Dev đang trực tiếp viết code và sửa nóng (Hot Reload) cho chính Mini-app đó trên máy local. |
| **`Debug`**<br/>*(vd: `sitDebug`)* | `true` | `production` / `release` | **`false`** | **Remote CDN** | Dev đang chạy Host-app ở mode Debug, nhưng Mini-app này không cần sửa code nên lấy thẳng từ CDN để đỡ phải bật thêm terminal chạy server local. |
| **`Release`**<br/>*(vd: `sitRelease`, `uatRelease`)* | `false` | `develop` | **`false`** | **Remote CDN** | Bản APK/IPA xuất cho Tester kiểm thử (dù biến `mode` trong cấu hình đang để `develop`, nhưng vì đã đóng gói APK nên bắt buộc lấy từ CDN). |
| **`Release`**<br/>*(vd: `rcRelease`, `productionRelease`)* | `false` | `production` / `release` | **`false`** | **Remote CDN** | Bản APK/IPA phát hành cho UAT/RC/Production trên Store, 100% tải từ Remote CDN. |
