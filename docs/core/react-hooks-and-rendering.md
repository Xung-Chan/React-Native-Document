# React Hooks, Rendering & Threading

> Tài liệu liên quan:
> - [Kiến trúc Reanimated](../ui-animation/reanimated-architecture.md)
> - [Cấu hình TanStack Query](../architecture/tanstack-query.md)

## 1. Trigger re-render
1. State change
2. Props change
3. Parent re-render


## 2. Hooks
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


### 2.1. So sánh chi tiết: useState vs useRef vs useSharedValue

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


### 2.2. Phân biệt JS Thread vs UI Thread (Native Thread)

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
