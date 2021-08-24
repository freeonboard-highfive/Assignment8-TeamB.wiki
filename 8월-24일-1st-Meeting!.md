# 1st Meeting

- 회의 시간 10:00~ 11:20 (약 1시간반 진행)
- 참여: 전원

<br/>

## 회의 내용:

### 1. Convention
> const 에도 type 지정
>
> Default eslint 사용
>
> Style 은 component 아래에 작성, emotion 사용할 것!

<br/>

### 2. Pull Request
- 3명인 관계로 1명이 pr 을 하면 나머지 2명이 리뷰를 진행.
- 1번째로 pr 확인한 사람이 확인 댓글, 2번째로 확인한 사람이 merge.

<br/>

### 2. Todo Data & Status
```js
const task = {
 id: ,
 taskName: ,
 status: ,
 isImportant: ,
 createdAt: ,
 updatedAt: 
}

const status = {
   FINISHED = '완료',
   ONGOING = '진행중',
   NOT_STARTED = '시작안함'
},
```

<br/>

### 3. Folder Tree

```html
 📦src
 ┣ 📂components
 ┃ ┗ 📜Todo.tsx
 ┣ 📂hooks
 ┣ 📂style
 ┃ ┗ 📜GlobalStyles.tsx
 ┣ 📂utils
 ┣ 📜App.tsx
 ┣ 📜config.ts
 ┗ 📜index.tsx
```

<br/>

### 4. 기능단위로 요약해 역할 분담 (추후 feature, Issue 생성에 용이!)

>**이가은**
>- Layout, Style
>- 조건별 필터링 (중요도, 생성일)

>**서희영**
>- Item task 상태 변경, 생성 및 제거
>- Todo 목록 조회

>**장명진**
>- Custom hooks (useInput, useLocalStorage)
>- Drag & Drop

---

