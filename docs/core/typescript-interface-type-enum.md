# Phân biệt Interface, Enum và Type

## I. Kiến thức

### 1. Interface
- Dùng cho **Props** (`Component Props`) do `interface` có thêm đặc tính có thể **`extend`** (kế thừa) interface khác.

```tsx
// Chuẩn mực: Dùng interface cho Component Props
interface ButtonProps {
  title: string;
  onPress: () => void;
}

interface PrimaryButtonProps extends ButtonProps {
  color: string;
}
```

---

### 2. Type & Enum
- Dùng cho một property có dạng giống **enum**.
- **Tuy nhiên:** Nên **ưu tiên `Type` hơn `Enum`** vì `Enum` trong **runtime sẽ tốn bộ nhớ** để tạo các phần tử trong enum, còn `Type` (Union Type) thì **không phát sinh code khi runtime** (hoàn toàn ở compile-time).

#### 2.1. Trường hợp nên dùng Type
- Thường dùng cho các thuộc tính dạng `variant` (Union string):

```tsx
const MyButton = ({ variant }: { variant: 'primary' | 'secondary' }) => { ... }

// ✅ IDE tự gợi ý 'primary', bạn không cần phải import thêm gì cả.
<MyButton variant="primary" /> 

// ❌ NẾU DÙNG ENUM: Bạn sẽ phải import cục Enum đó vào từng file rất phiền phức.
import { ButtonVariant } from './types';
<MyButton variant={ButtonVariant.PRIMARY} /> // Quá dài dòng!
```

#### 2.2. Trường hợp sử dụng Enum
- Dùng khi cần định danh giá trị rõ nghĩa (ví dụ: **Status Code / Mã trạng thái** từ Backend):

```tsx
enum OrderStatusCode {
  NEW = 10,
  PROCESSING = 20,
  SHIPPING = 30,
  DONE = 40
}
// Nếu Backend trả về số 20, bạn dùng OrderStatusCode.PROCESSING để so sánh cho dễ đọc.
```

---

## II. Thắc mắc
