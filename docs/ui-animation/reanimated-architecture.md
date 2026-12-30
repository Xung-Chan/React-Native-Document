# Chuẩn Hóa Mindset & Dòng Chảy Kiến Trúc Reanimated

> Tài liệu liên quan: [So sánh useState vs useRef vs useSharedValue & JS/UI Thread](../core/react-hooks-and-rendering.md)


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
