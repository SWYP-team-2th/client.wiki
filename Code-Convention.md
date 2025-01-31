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