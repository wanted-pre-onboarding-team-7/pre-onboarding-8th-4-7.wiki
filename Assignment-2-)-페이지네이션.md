## 📝 Assignment 2-1 ) 페이지네이션 관련 redux 코드 작성
- 🙋🏻‍♀️ 담당자 : 경지윤, 차지환
- 🔑 Best-Practice : 경지윤


### 🏁 페이지네이션 관련 slice 작성

- `pageSlice.ts`
  - state 값으로 관리되는 데이터
    - 현재페이지의 넘버 :`currentPage`
    - 페이지별 댓글데이터(4개씩) : `commentsByPage`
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

## 📝 Assignment 2-2 ) 페이지네이션 구현
- 🙋🏻‍♀️ 담당자 : 경지윤
- 🔑 Best-Practice : 유서경

### 🏁 페이지네이션 컴포넌트
- `PageList.tsx` 파일
   - currentPage 를 받아와 현재 index 값과 일치하는지 여부로 클릭한 버튼의 active 를 활성화
   - 페이지 버튼 클릭시
      - 1. currentPage 를 변화시키는 dispatch 를 호출
      - 2. 해당 dispatch 호출로 currentPage 와 4개씩 불러온 댓글 데이터가 최선 데이터로 반영 
```tsx
function PageList() {
  const dispatch = useAppDispatch();
  const { currentPage } = useAppSelector(({ pagination }) => pagination.value);
  const commentsList = useAppSelector(({ comments }) => comments.value);

  const onClickPageNum = (pageNum: number) => {
    // 페이지버튼을 클릭할때마다 매개변수로 받아오는 페이지로 다시 등록
    dispatch(fetchCommentByPage(pageNum));
  };

  return (
    <PageListStyle>
      {commentsList
        .slice(0, Math.ceil(commentsList.length / 4))
        .map((v, idx) => (
          <Page
            key={idx}
            onClick={() => onClickPageNum(idx + 1)}
            
            // 현재 페이지와 index 번호와 일치하는 확인 (일치하면 true )
            active={currentPage === idx + 1}
          >
            {idx + 1}
          </Page>
        ))}
    </PageListStyle>
  );
}
```

