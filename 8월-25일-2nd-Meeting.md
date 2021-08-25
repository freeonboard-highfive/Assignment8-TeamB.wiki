# 2nd Meeting

- 회의 시간 10:30~ 11:30 (약 1시간 진행)
- 참여: 전원

<br/>

## 회의 내용:

### 1. Convention
> prettier 설정이 달라 파일마다 change 일어나는 문제 👉 `.prettierrc` 파일 추가해 singleQuote 로 사용하고, 일반적인 양식으로 통일 
>
> 더욱 클린한 코드를 위해 index.ts 적극 사용해 import 구문 축소
>
> 서로 다른 import 순서 👉 `Library (react, emotion) > Style > Config > Utils > Hooks > Component` 순서로 통일

<br/>

### 2. 기능 관련
#### Filter
- 상태, 중요도 별로 체크박스를 이용해 필터
- 모달 이용하기

#### Modal
- useModal 훅을 사용한다
- 자식으로 component 를 전달한다

#### TodoCreate.tsx

- validation 필요
- 할 일을 추가하세요! 삭제


<br/>

### 3. 오늘 할 일
>**이가은**
>- 조건별 필터링 (중요도, task status)

>**서희영**
>- 아이템 별로 task 상태변경,
>- 중요도 변경 및 조회 기능 보완

>**장명진**
>- Drag and Drop
>- useModal

---

