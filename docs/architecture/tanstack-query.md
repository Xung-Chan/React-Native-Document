# Cấu hình TanStack Query (Server State)

> Tài liệu liên quan:
> - [MVVM + Redux + Saga Pattern (Client State)](./mvvm-redux-saga.md)
> - [React Hooks & Rendering](../core/react-hooks-and-rendering.md)

## 1. Cấu hình TanStack Query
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
