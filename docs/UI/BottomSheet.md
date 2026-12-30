# Cấu hình Bottom Sheet trong React Native

## Dependencies
```json
{
  "@gorhom/bottom-sheet": "^5.2.14",
  "react-native-gesture-handler": "^3.0.2"
}
```

---

## Setup Bắt Buộc

### 1. Import gesture handler trong index.js
```js
import 'react-native-gesture-handler';
```

### 2. Bọc App.tsx bằng GestureHandlerRootView
```tsx
import { GestureHandlerRootView } from 'react-native-gesture-handler';
import { SafeAreaProvider } from 'react-native-safe-area-context';

function App() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <SafeAreaProvider>
        <AppContainer />
      </SafeAreaProvider>
    </GestureHandlerRootView>
  );
}

export default App;
```

---

## Tạo Bottom Sheet Component

### Step 3: RegisterBottomSheet.tsx
```tsx
import React, { forwardRef, useCallback, useMemo } from 'react';
import { BottomSheetModal, BottomSheetBackdrop, BottomSheetView } from '@gorhom/bottom-sheet';

interface RegisterBottomSheetProps {
    onSelectRole: (role: 'agent' | 'collaborator') => void;
}

const RegisterBottomSheet = forwardRef<BottomSheetModal, RegisterBottomSheetProps>(
    ({ onSelectRole }, ref) => {
        const snapPoints = useMemo(() => ['48%'], []);

        const renderBackdrop = useCallback(
            (props: any) => (
                <BottomSheetBackdrop
                    {...props}
                    disappearsOnIndex={-1}
                    appearsOnIndex={0}
                    opacity={0.5}
                />
            ),
            []
        );

        return (
            <BottomSheetModal
                ref={ref}
                snapPoints={snapPoints}
                enablePanDownToClose={true}
                backdropComponent={renderBackdrop}
            >
                <BottomSheetView>
                    {/* Nội dung bottom sheet */}
                </BottomSheetView>
            </BottomSheetModal>
        );
    }
);

RegisterBottomSheet.displayName = 'RegisterBottomSheet';
export default RegisterBottomSheet;
```

---

## Sử Dụng Trong Screen

### Step 4: LoginPage
```tsx
import { useRef, useCallback } from 'react';
import { BottomSheetModal, BottomSheetModalProvider } from '@gorhom/bottom-sheet';
import RegisterBottomSheet from './components/RegisterBottomSheet';

const LoginPage = () => {
    const bottomSheetRef = useRef<BottomSheetModal>(null);

    const handleRegister = useCallback(() => {
        bottomSheetRef.current?.present();
    }, []);

    const handleSelectRole = (role: 'agent' | 'collaborator') => {
        console.log('Selected role:', role);
    };

    return (
        <BottomSheetModalProvider>
            {/* Nội dung screen */}
            
            <RegisterBottomSheet
                ref={bottomSheetRef}
                onSelectRole={handleSelectRole}
            />
        </BottomSheetModalProvider>
    );
};

export default LoginPage;
```

---

## Phương Thức Chính

```tsx
// Mở bottom sheet
bottomSheetRef.current?.present();

// Đóng bottom sheet
bottomSheetRef.current?.dismiss();

// Snap đến position cụ thể
bottomSheetRef.current?.snapToIndex(0);
```
