# MVVM + Redux + Saga Pattern

## Tổng quan 
```cmd
src/
├── core/
│   └── store/
│       ├── store.ts
│       ├── rootReducer.ts
│       └── hooks.ts
└── features/<feature>/
    ├── presentation/
    │   ├── screens/
    │   ├── viewmodels/
    │   └── state/
    │       ├── <feature>Slice.ts
    │       ├── <feature>Selectors.ts
    │       └── <feature>.saga.ts 
```

## Ý nghĩa các thành phần 
### 1. Store
 *Khởi tạo kho lưu trữ tổng (Redux Store), tích hợp Saga Middleware vào hệ thống, và cấp quyền cho phép Saga bắt đầu lắng nghe các hành động (actions).*&
 Cấu hình:
    - Khởi tạo middleware bằng createSagaMiddleware().
    - Khai báo các reducers
    - Nạp middleware này vào hàm configureStore của Redux Toolkit.
    - Gọi lệnh sagaMiddleware.run(rootSaga) ở cuối cùng để khởi động hệ thống ngầm.
```ts store.ts
const sagaMiddleware = createSagaMiddleware();

export const store = configureStore({
    reducer: rootReducers,
    middleware: (getDefaultMiddleware) =>
        getDefaultMiddleware({ thunk: false }).concat(sagaMiddleware),
});

// Chạy saga middleware sau khi store đã được tạo
sagaMiddleware.run(rootSaga);
export type RootState = ReturnType<typeof store.getState>;
```
### 2. rootSaga:
*Công dụng: Tập hợp tất cả các Saga của từng tính năng lẻ (auth, cart, user...) lại thành một tiến trình duy nhất để chạy song song.*
Cách cấu hình:Sử dụng hàm all() và fork() của Redux Saga để khai báo danh sách các Saga cần chạy. Ví dụ: yield all([fork(authSaga), fork(cartSaga)]).
```ts rootSaga.ts
import { postSaga } from "@post/presentation/state/post.saga";
import { all, fork } from "redux-saga/effects";

function* rootSaga() {
    yield all([
        fork(postSaga)
    ]);
}

export default rootSaga;
```
### 3. rootReducer.ts:
 *Gom tất cả các reducer từ các Slice lại thành một Cây Trạng Thái (State Tree) duy nhất.*

Cách cấu hình: Dùng hàm combineReducers của Redux.
```ts rootReducer.ts
import { postReducer } from "@post/presentation/state/post.slice";
import { combineReducers } from "@reduxjs/toolkit";
import { RootState } from "..";


const rootReducers = (state: any, action: any) => {
  if (action.type === 'RESET_APP') {
    state = {} as RootState;
  }
  return allReducers(state, action);
};


const postReducers = {
  postReducer
};

const allReducers = combineReducers({
  ...postReducers
});

export type RootReducerType = ReturnType<typeof rootReducers>;

export default rootReducers;
```

### 4. <feature>Slice.ts:
*Công dụng: Khai báo cấu trúc dữ liệu (State như user, loading, error), các hành động (Actions) và export selector các state. Một số actions dùng để thay đổi state (như loginSuccess), một số khác CHỈ dùng để "đánh thức" Saga (như loginRequest).*

Cách cấu hình:

- Dùng createSlice của RTK.
- Export các actions để UI và Saga có thể gọi.
- Export reducer mặc định để đưa vào store.ts.

```ts 
import { CommentEntity, CreateCommentInput } from "@post/domain/entities/CommentEntity";
import { PostEntity } from "@post/domain/entities/PostEntity";
import { PayloadAction, createSlice } from "@reduxjs/toolkit";
import { RootReducerType } from "src/core/store/reducers";

export interface PostState {
    loading: boolean;
    error: string | null;
    list: PostEntity[];
}


const initialState: PostState = {
    loading: false,
    error: null,
    list: [],
}


const postSlice = createSlice({
    name: "post",
    initialState,
    reducers: {
        getListPostRequested(state) {
            state.loading = true;
            state.error = null
        },

        getListPostSuccess(state, action: PayloadAction<PostEntity[]>) {
            state.loading = false;
            state.error = null;
            state.list = action.payload;
        },

        getListPostFailure(state, action: PayloadAction<string>) {
            state.loading = false;
            state.error = action.payload;
        },
    }
})

export const {
    getListPostRequested,
    getListPostSuccess,
    getListPostFailure,
} = postSlice.actions;

export default postSlice.reducer;


export const postReducer = postSlice.reducer;


export const selectPostReducer = (state: RootReducerType) => state.postReducer

export const selectPostLoading = (state: RootReducerType) => selectPostReducer(state).loading

export const selectPostError = (state: RootReducerType) => selectPostReducer(state).error

export const selectPostList = (state: RootReducerType) => selectPostReducer(state).list


```

### 5. <feature>.saga.ts:
*Công dụng:*
- lắng nghe action từ UI/Redux
- gọi usecases (ở domain/usecases),
- usecase gọi Repository (ở data/repositories),
- Repository gọi datasource/API (gets DTO),
- Repository uses Mapper (transforms DTO → Entity),
- saga nhận Entity và put() action thành công/thất bại về reducer.
```ts saga.ts
import { postApi } from "@post/data/datasources/postApi";
import { call, put, takeLatest } from "redux-saga/effects";
import { createCommentFailure, createCommentRequested, createCommentSuccess, filterByUserId, getCommentsFailure, getCommentsRequested, getCommentsSuccess, getPostDetailFailure, getPostDetailRequested, getPostDetailSuccess, getListPostFailure, getListPostRequested, getListPostSuccess } from "./post.slice";

function* getListPostSaga(_action: ReturnType<typeof getListPostRequested>): Generator<any, void, any> {
    try {
        const response = yield call(postApi.getListPost)
        yield put(getListPostSuccess(response))
    } catch (error: any) {
        yield put(getListPostFailure(error?.message ?? "Get Post Failed"))
    }
}
function* filterByUserIdSaga(action: ReturnType<typeof filterByUserId>): Generator<any, void, any> {
    try {
        const response = yield call(postApi.getListPost, { userId: action.payload.userId })
        yield put(getListPostSuccess(response))
    } catch (error: any) {
        yield put(getListPostFailure(error?.message ?? "Get Post Failed"))
    }
}

function* getCommentsRequestedSaga(action: ReturnType<typeof getCommentsRequested>): Generator<any, void, any> {
    try {
        const response = yield call(postApi.getCommentByPost, { postId: action.payload.postId })
        yield put(getCommentsSuccess(response))
    } catch (error: any) {
        yield put(getCommentsFailure(error?.message ?? "Get Comment Failed"))
    }
}

function* createCommentsRequestedSaga(action: ReturnType<typeof createCommentRequested>): Generator<any, void, any> {
    try {
        const response = yield call(postApi.createComment, action.payload)
        yield put(createCommentSuccess(response))
    } catch (error: any) {
        yield put(createCommentFailure(error?.message ?? "Get Comment Failed"))
    }
}

function* getPostDetailRequestedSaga(action: ReturnType<typeof getPostDetailRequested>): Generator<any, void, any> {
    try {
        const response = yield call(postApi.getPostDetail, { id: action.payload.id })
        yield put(getPostDetailSuccess(response))
    } catch (error: any) {
        yield put(getPostDetailFailure(error?.message ?? "Get Post Detail Failed"))
    }
}






export function* postSaga() {
    // takeLatest: Nếu người dùng bấm login liên tục, chỉ lấy lần bấm cuối cùng
    yield takeLatest(getListPostRequested.type, getListPostSaga);
    yield takeLatest(filterByUserId.type, filterByUserIdSaga);
    yield takeLatest(getCommentsRequested.type, getCommentsRequestedSaga)
    yield takeLatest(createCommentRequested.type, createCommentsRequestedSaga)
    yield takeLatest(getPostDetailRequested.type, getPostDetailRequestedSaga)
}
```

> 🚨 Quan trọng:
>
> - **Saga KHÔNG BAO GIỜ import từ data layer** (repositories, api, dto)
> - **Saga CHỈ import từ domain layer** (usecases, entities)
> - **Domain** không biết gì về Saga.
> - Saga **phụ thuộc Domain**, không được làm ngược lại.
> - **Xem 09-DATA-TRANSFORMATION-GUIDE.md để hiểu data flow chi tiết**

### 6.ViewModel:
*Công dụng:* 
- Là cầu nối thuần UI và Redux.
- Không chứa Logic nghiệp vụ nặng.
- Thường chỉ có các hàm đơn giản:Dispatch action, nhận state từ Redux và xử lý hiển thị (format số liệu, validate UI).
- Export state được lấy từ selector và các callback function gửi event đển saga (UI sẽ gọi các function này thay vì gọi trực tiếp saga)

```ts viewModel.ts
import { useCallback, useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";
import { 
    createCommentRequested, 
    getCommentsRequested, 
    getPostDetailRequested, 
    selectComments, 
    selectPost, 
    selectPostError, 
    selectPostLoading 
} from "../state/post.slice";

export const usePostDetailVM = (postId: number) => {
    const dispatch = useDispatch();

    const loading = useSelector(selectPostLoading);
    const error = useSelector(selectPostError);
    const listComment = useSelector(selectComments);
    const post = useSelector(selectPost);

    const fetchCommentsAndDetail = useCallback(() => {
        if (!postId) return;
        dispatch(getPostDetailRequested({ id: postId }));
        dispatch(getCommentsRequested({ postId }));
    }, [dispatch, postId]);

    useEffect(() => {
        fetchCommentsAndDetail();
    }, [fetchCommentsAndDetail]);

    const handleCreateComment = useCallback((body: string) => {
        if (!postId) return;
        dispatch(createCommentRequested({
            postId,
            name: "User Me",
            email: "me@example.com",
            body,
        }));
    }, [dispatch, postId]);

    return {
        listComment,
        loading,
        error,
        post,
        handleCreateComment,
        fetchComments: fetchCommentsAndDetail
    };
};
```


## Thắc mắc

