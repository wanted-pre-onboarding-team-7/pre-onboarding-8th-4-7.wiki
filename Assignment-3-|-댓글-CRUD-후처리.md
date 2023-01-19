## 📝 Assignment 3) 클래스를 활용한 form 양식 처리
- 🙋🏻‍♀️ 담당자 : 유서경, 임수진

- 동일한 `IForm`을 구현한 클래스 2 개 
    - `NewEmptyForm`: comment create 시 사용
    - `EditForm`: 기존 comment edit 시 사용

```ts
export interface IForm {
  id?: number;
  profile_url: string;
  author: string;
  content: string;
  createdAt: string;
  getCommentObject: () => IFormComment;
}

export class NewEmptyForm implements IForm {
  profile_url;
  author;
  content;
  createdAt;
  constructor() {
    this.profile_url = '';
    this.author = '';
    this.content = '';
    this.createdAt = '';
  }

  getCommentObject() {
    return {
      profile_url: this.profile_url,
      author: this.author,
      content: this.content,
      createdAt: this.createdAt,
    };
  }
}

export class EditForm implements IForm {
  id;
  profile_url;
  author;
  content;
  createdAt;
  constructor(formdata: IComment) {
    this.id = formdata.id;
    this.profile_url = formdata.profile_url;
    this.author = formdata.author;
    this.content = formdata.content;
    this.createdAt = formdata.createdAt;
  }

  getCommentObject() {
    return {
      id: this.id,
      profile_url: this.profile_url,
      author: this.author,
      content: this.content,
      createdAt: this.createdAt,
    };
  }
}
```

**컴포넌트에서 사용**

- `isEditMode.mode = false`일 때 `NewEmptyForm` 인스턴스 사용
```tsx
  const [commentData, setCommentData] = useState<IForm>(new NewEmptyForm());

```

- `isEditMode.mode = true`일 때 `EditForm` 인스턴스 생성
```tsx
  useEffect(() => {
    if (isEditMode.mode) {
      const editComment: IComment =
        commentList.find((e) => e.id === isEditMode.id) || ({} as IComment);
      setCommentData(new EditForm(editComment));
    }
  }, [isEditMode]);

```

- Form이 제출된 뒤에 `NewEmptyForm` 인스턴스로 comment 초기화
```tsx
 const onSubmitComment = async (event: FormEvent<HTMLFormElement>) => {
   
    ...
    setCommentData(new NewEmptyForm()); // comment 초기화
  };
```