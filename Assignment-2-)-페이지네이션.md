## 📝 Assignment 2-1 ) 세부 부제목 여기에 작성해주세요
- 🙋🏻‍♀️ 담당자 : 경지윤, 차지환
- 🔑 Best-Practice : 경지윤


1. 페이지네이션 관련 slice 작성
- 페이지네이션 slice 에 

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

