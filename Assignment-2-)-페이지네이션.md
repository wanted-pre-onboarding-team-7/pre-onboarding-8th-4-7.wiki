## 📝 Assignment 2-1 ) 세부 부제목 여기에 작성해주세요
- 🙋🏻‍♀️ 담당자 : 경지윤, 차지환
- 🔑 Best-Practice : 경지윤


### 1. 페이지네이션 관련 slice 작성

- `pageSlice.ts`
  - 전체 댓글 데이터를 받아오지 않고 json-server 제공 paginate 쿼리를 사용
    - 매번 버튼을 누를때마다 전체데이터를 가져오기보다는 4개씩 가져와 데이터가 많아질 경우를 대비
  - `createAsyncThunk` 로 비동기처리 액션을 생성
  - extraReducer 로 해당 액션에 대한 리듀서를 처리합니다. 

```tsx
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

- 위에서 작성한 reducer를 dispatch하기위해 `useAction.ts` 파일에 등록
  - (`useDispatch()` 를 발생시킬때 반복된 코드를 피하기 위해 useAction.ts 파일에 모든 reducer 를 dispatch 하는 코드를 작성)
```tsx
  const loadFirstPage = useCallback(() => {
    dispatch(fetchCommentByPage(1));
  }, [dispatch]);
```