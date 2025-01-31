### Directory 구조

```bash
|- public
|- src
  |- assets
  |- pages
  |- routes
  |- components
    |- Button
      |- index.ts # export하는 파일
      |- Button.tsx # UI
      |- Button.stories.tsx # 스토리북 파일
      |- hooks.ts # 비즈니스 로직
      |- utils.ts
      |- types.ts
  |- api (useQuery, useMutation 반환하는 커스텀 훅)
    |- config.ts (fetch 하는 함수)
    |- useGetVoteList.ts
    |- usePostVote.ts (POST로 투표 만드는 커스텀 훅)
    |- useUploadImage.ts
    |- ...
  |- mocks # msw 세팅 디렉토리
    |- data
    |- browser.ts
    |- handlers.ts
  |- hooks (필요할 때 추가)
    |- useDebounce.ts
  |- utils
    |- twMerge.ts
    |- ...
  |- types # 스키마
    |- user.ts
    |- vote.ts
```

### Branch Rule
```bash
feature-{이슈번호}/{작업 내용} # 일반적인 개발
fix-{이슈번호}/{작업 내용} #QA, 로직 수정

브랜치
# 1 -> 버튼 컴포넌트 만들기
feature-1/button

# commit msg
PR 제목이 commit msg
```

### Storybook Code Convention

### Component Source Code 예시
```tsx
// components/Button/index.ts

export { default } from './Button';

// components/Button/Button.tsx

export default function CreateVoteButton() {
  const { onClick, buttonText } = useCreateVoteButton(); // Business Logic
   
  return (
    <button onClick={onClick}>{buttonText}</button>
  )
}

// components/Button/hooks.ts
export default function useCreateVoteButton() {
  const { mutate: postVote } = usePostVote();
  
  const handleClickVoteButton = () => {
    postVote();
  }
  
  return {
    handleClickVoteButton,
  }
}
```