# 프로젝트 관리형 투두리스트 구현

### 웹사이트 : https://projecttodo.store (현재 도메인 대여기간 만료로 인한 접속 불가)

<br />

> 작업 진행도와 날짜에 따라서 프로젝트를 관리하는 웹사이트를 구현했습니다.
>
> 이 웹사이트는 작업 진행도 별 프로젝트 생성, 프로젝트 수정 및 삭제, 날짜 별 오름차순 및 내림차순 정렬, 검색, 프로젝트 안 투두리스트 뿐만 아니라 로그인, 회원가입등의 기능이 구현되어있습니다.
>
> nextjs의 서버컴포넌트와 react query의 하이드레이션을 사용해 빠르게 데이터를 불러올 수 있도록 하고 react-hook-form을 사용해 로그인 또는 프로젝트 생성 시 유효성 검사를 구현하는 컴포넌트를 구현 및 재사용하는 등, react와 next의 특징을 살리는 방향으로 프로젝트를 구현했습니다.
>
> 데이터베이스와 ORM은 postgresql, prisma를 사용했고 docker, nginx, aws ec2를 사용해 프로젝트를 배포했습니다.

## 사용 기술

- Next.js
- Auth.js
- Postgresql
- Prisma
- Tanstack Query
- Shadcn ui(tailwindcss)
- React-Hook-Form
- Docker
- Nginx
- Aws EC2

## 프로젝트 구조

(`.git`, `node_modules` 제외, 핵심만 요약)

```text
.
|-- prisma/               # Prisma schema & migrations / Prisma 스키마 & 마이그레이션
|   |-- migrations/
|   `-- schema.prisma
|-- public/               # Static assets / 정적 파일
|-- src/                  # App source / 애플리케이션 소스
|   |-- app/              # Next.js App Router
|   |   |-- [taskId]/
|   |   |   `-- page.tsx
|   |   |-- @signin/
|   |   |   |-- page.tsx
|   |   |   `-- register/
|   |   |       `-- page.tsx
|   |   |-- api/           # API routes / API 라우트
|   |   |   `-- auth/      # Auth.js 설정
|   |   |       `-- [...nextauth]/
|   |   |           `-- route.ts
|   |   |-- create/
|   |   |   `-- page.tsx
|   |   |-- layout.tsx
|   |   `-- page.tsx
|   |-- components/       # UI components / UI 컴포넌트
|   |   |-- CreateComponent/
|   |   |-- Forms/
|   |   |-- Header/
|   |   |-- Main/
|   |   |-- modals/
|   |   |-- Register/
|   |   |-- Signin/
|   |   |-- Task/
|   |   `-- ui/
|   |-- hooks/            # React hooks / 리액트 훅
|   |-- lib/              # Shared utils/prisma / 공용 유틸 & Prisma
|   |-- serverActions/    # Server actions / 서버 액션
|   |-- types/            # Type definitions / 타입 정의
|   |-- vars/             # Shared constants / 공용 상수
|   |-- auth.ts
|   `-- middleware.ts
|-- docker-compose.yml    # Local infra / 로컬 인프라
|-- Dockerfile
|-- nginx.conf
|-- next.config.ts
|-- package.json
|-- tailwind.config.ts
`-- tsconfig.json
```

## 사용 가이드

### 로그인 및 메인 페이지

웹사이트에 접속하면 로그인 페이지가 먼저 표시됩니다. (비인증 상태에서는 로그인 페이지로 고정)
![스크린샷 2025-02-20 234833](https://github.com/user-attachments/assets/096cbedd-f40e-4183-8094-1c0725f0fcd3)

- 기본 아이디/비밀번호로 로그인
- 인증 방식: Auth.js 기반 JWT

로그인 후 메인 페이지:
![스크린샷 2025-02-20 235241](https://github.com/user-attachments/assets/0394121c-b602-4e4e-b29c-87ced328db34)

- 진행도 카테고리별 프로젝트 카드 표시 (제목/설명/마감일)
- 기본 정렬: 날짜 오름차순
- 우측 상단 사용자 박스에서 로그아웃 가능

<br />

### 프로젝트 생성, 읽기, 수정, 삭제

프로젝트 생성 경로:

- 메인 페이지의 `새 프로젝트 생성` 버튼
- 진행도 카테고리 헤더의 `...` → 생성하기 메뉴
  ![스크린샷 2025-02-21 000349](https://github.com/user-attachments/assets/87a04c19-a3c8-4031-b854-37af90608e1d)

생성 페이지:
![스크린샷 2025-02-21 000618](https://github.com/user-attachments/assets/f5d2827c-301a-46f0-a659-385910dbdb91)

- 제목/설명 입력 (제목 필수)
- 체크리스트: 기본 항목 제공, 인라인 수정/추가/삭제
- 진행도 스텝: 진입 경로에 따라 기본값 자동 선택
- 달력: 마감일 선택 (기본 1주 후)
- 저장 버튼으로 생성

<br />

읽기/수정:

- 메인 페이지의 프로젝트 카드를 클릭
- 생성 페이지와 동일한 화면에서 내용이 채워진 상태로 표시

삭제:

- 프로젝트 카드의 `...` → `프로젝트 삭제` 메뉴

<br />

### 프로젝트 진행도 변경

진행도 변경:

- 상세 페이지에서 스텝 버튼으로 변경
- 메인 페이지 카드의 `...` → `프로젝트 상태 변경`
  ![스크린샷 2025-02-21 004254](https://github.com/user-attachments/assets/3b566092-f77f-44c0-91a7-16fea7206545)

<br />

### 프로젝트 정렬 및 검색

정렬:

- 기본 정렬: 날짜 오름차순
- 카테고리 헤더 `...` → `날짜 내림차순으로 정렬`
  ![스크린샷 2025-02-21 000349](https://github.com/user-attachments/assets/87a04c19-a3c8-4031-b854-37af90608e1d)
- 메뉴 토글로 오름차순/내림차순 전환

<br />

검색:

- 메인 페이지 검색 input 사용
  ![스크린샷 2025-02-20 235241](https://github.com/user-attachments/assets/0394121c-b602-4e4e-b29c-87ced328db34)
- 제목/설명에 해당 키워드가 포함된 프로젝트만 표시
- 입력 변경은 debounce 처리

<br />

## 개선하고 싶은 점

프로젝트 카드들을 버튼을 사용해서 진행도 간 이동을 쉽게 할 수도 있지만, 프로젝트 카드를 드래그 해서 바로 이동하고 싶은 카테고리로 드랍할 수 있다면 훨씬 완성도있는 프로젝트가 되겠다고 생각했습니다.

react에는 이러한 기능을 구현할 수 있는 라이브러리들이 있는데 아직 사용을 안해봤습니다. 이런 라이브러리들에 대한 공부를 하고 사용한다면 사용자에게 더 높은 만족감을 주는 웹사이트가 될 것입니다.

사실, 기회가 된다면 라이브러리를 사용하지 않고 이런 기능을 구현해보는 것도 좋은 공부가 될 것 같습니다.
