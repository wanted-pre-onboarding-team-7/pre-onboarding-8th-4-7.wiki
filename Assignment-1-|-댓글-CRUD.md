## 📝 Assignment 1-1 ) Redux toolkit 사용한 전역 상태 관리
- 페이지네이션, 댓글 각각의 상태를 나누어 관리 
- 또한 입력 폼이 수정 모드인지 작성 모드인지에 대한 분기 처리를 위한 state를 구현
### commentSlice.ts(comment 전역 상태 관리)
```ts
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';
import { delComment, postComment, putComment } from '../api/api';
import { CommentsState, IComment, IUpdateData } from '../type';
import { getComments } from '../api/api';
const INIT_STATE: CommentsState = {
  value: [],
};

export const fetchCommentsThunk = createAsyncThunk(
  'comments/fetchComments', // 액션타입 생성
  async () => {
    const commentsList = await getComments();
    return commentsList;
  },
);

export const addCommentThunk = createAsyncThunk(
  'comments/addComment',
  async (commentData: IComment) => {
    return await postComment(commentData);
  },
);
export const deleteCommentThunk = createAsyncThunk(
  'comment/deleteComment',
  async (commentId: number) => {
    await delComment(commentId);
    return commentId;
  },
);

export const updateCommentThunk = createAsyncThunk(
  'comment/updateComment',
  async (updateData: IUpdateData) => {
    await putComment(updateData.commentId, updateData.commentData);
    return updateData;
  },
);

export const commentSlice = createSlice({
  name: 'comments',
  initialState: INIT_STATE,
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchCommentsThunk.fulfilled, (state, { payload }: any) => {
        state.value = [...payload];
      })
      .addCase(addCommentThunk.fulfilled, (state, { payload }: any) => {
        state.value = [...state.value, payload];
      })
      .addCase(deleteCommentThunk.fulfilled, (state, { payload }: any) => {
        state.value = state.value.filter((ele) => ele.id !== payload);
      })
      .addCase(updateCommentThunk.fulfilled, (state, { payload }: any) => {
        state.value = state.value.map((ele) => {
          if (ele.id === payload.commentId) {
            return { ...payload.commentData };
          }
          return ele;
        });
      });
  },
});

export default commentSlice.reducer;
```
- 댓글에 대한 action을 선언한 후 액션에 대한 생성함수와 리듀서를 구현함
- api 통신은 createAsyncThunk를 활용함
### pageSlice.ts
```ts
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';
import { getCommentsByPage } from '../api/api';
import { IComment } from '../type';

const INIT_STATE = {
  value: {
    commentsByPage: [] as IComment[],
    currentPage: 1,
  },
};

export const fetchCommentByPage = createAsyncThunk(
  'page/fetchCommentByPage',
  async (pageNum: number) => {
    const commentsList: any = await getCommentsByPage(pageNum);
    return { commentsList, pageNum };
  },
);

export const pageSlice = createSlice({
  name: 'page',
  initialState: INIT_STATE,
  reducers: {},
  extraReducers: (builder) => {
    builder.addCase(fetchCommentByPage.fulfilled, (state, { payload }: any) => {
      state.value.commentsByPage = [...payload.commentsList];
      state.value.currentPage = payload.pageNum;
    });
  },
});
export default pageSlice.reducer;
```
- pagination을 활용하기 위한 상태 관리
- 현재의 page를 나타내는 currentPage, 각 페이지마다의 댓글을 보여주는 commentsByPage를 state로 지정
- 페이지를 이동할 때마다 currentPage와 commentsByPage에 대한 action을 변경시킴

### editModeSlice.ts (작성모드와 수정모드에 대한 분기를 위한 상태관리)
```ts
import { createSlice } from '@reduxjs/toolkit';

export const EditModeSlice = createSlice({
  name: 'EditMode',
  initialState: { value: { mode: false, id: 0 } },
  reducers: {
    editMode: (state, { payload }) => {
      state.value = { mode: true, id: payload };
    },
    cancelEditMode: (state) => {
      state.value = { ...state.value, mode: false };
    },
  },
});
export const { editMode, cancelEditMode } = EditModeSlice.actions;
export default EditModeSlice.reducer;
```
- 댓글을 클릭할 때 입력 폼에서 해당 댓글에 대한 value들을 나타내기 위해 해당 댓글의 id값과 mode의 boolean형을 주어 구현함

## 📝 Assignment 1-2 ) Axios를 사용한 api 통신
- 🙋🏻‍♀️ 담당자 : 이수창, 김수진
- 🔑 Best-Practice : 경지윤
### axiosClient.ts
 * 서버에 데이터를 요청하고 받아올때 공통으로 작성하는 코드를 줄이기 위해 `interceptors`메소드 사용

```ts
import axios from 'axios';

const BASE_URL = 'http://localhost:4000/comments';
export const axiosClient = axios.create({ baseURL: BASE_URL });

axiosClient.interceptors.response.use((response) => {
  return response.data;
});

```

### api.ts 
 * 페이지네이션의 목적을 분명히 하기위해 url에 옵션을 추가해 전체 댓글이 아닌 페이지마다 4개의 Comment만 `get`요청을 통해 받아옴
* 받아오는 데이터의 타입을 interface로 설정해 코드의 생산성 향상
```ts
import { IComment } from '../type';
import { axiosClient } from './axiosClient';

export const getComments = () => {
  return axiosClient.get('/');
};

export const getCommentsByPage = (pageNum: number) => {
  return axiosClient.get(`?_page=${pageNum}&_limit=4&_order=desc&_sort=id
  `);
};
export const postComment = (comment: IComment) => {
  return axiosClient.post('/', comment);
};

export const delComment = (commentId: number) => {
  return axiosClient.delete(`/${commentId}`);
};

export const putComment = (commentId: number, comment: IComment) => {
  return axiosClient.put(`/${commentId}`, comment);
};

```
