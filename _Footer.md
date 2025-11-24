# 7조 Promise: 브런치 스토리
<br>

![브런치 스토리](https://search.pstatic.net/common/?src=http%3A%2F%2Fblogfiles.naver.net%2FMjAyMzA4MTlfMjAw%2FMDAxNjkyNDI0ODUyNzYz.smYd3p6s6Hl2RYCT8BsbuNDUUPQwh84dIK-t_JAFRTgg.iSA8rE1iOotyForzf7X0D1aByMfBESV2PkySe6NH50cg.PNG.sanctacrux%2F%253F%258B%25A4%253F%259A%25B4%25EB%25A1%259C%25EB%2593%259C.png&type=l340_165)

<br>

## 🚀 프로젝트 개요  
“모바일 중심의 창작 경험을 혁신하는  
프리미엄 작가 글쓰기 플랫폼 개발”   

본 프로젝트는 브런치(Brunch) 플랫폼의 글쓰기 경험과 콘텐츠 생태계를 기반으로,  모바일 환경에서의 사용성·
접근성을 대폭 향상시키는 것을 목표로 한다.

<br>
<br>

## 🕖기간
2025.11.10 ~ 2025.11.21

<br>
<br>

## 🧑‍💻 팀원 역할 및소개

| <img src="https://github.com/user-attachments/assets/195ebe45-3b18-4285-ae05-0476f538d092" width="150"/> | <img src="https://github.com/user-attachments/assets/195f8051-bb99-48a6-8ef0-2c26110fc7aa" width="150"/> | <img src="https://github.com/user-attachments/assets/2529e66e-b59a-4b0d-932c-78fa90b33ca0" width="150"/> | <img src="https://github.com/user-attachments/assets/03f33f4a-2afa-4f51-bd7a-5964522483a7" width="150"/> |
|:--:|:--:|:--:|:--:|
| **김현주** | **이승규** | **김은재** | **윤소라** |
| 조장(PM) | PL | 서기 | 발표 |
| 로그인 및 글쓰기 | 발견 (관련 키워드 검색) | 메인 및 상세 페이지 | 작가 홈 및 내 서랍 페이지 |



<br>
<br>

## 🛠️ 기술스택  
![다이어그램](https://cdn.discordapp.com/attachments/1402552622879215727/1441691012031451156/aa334db4024033fc.png?ex=6922b6e2&is=69216562&hm=95743d768c541f71b2100d3a7e26133ccce1b5206afaff30afa429aab90b3a4c&)

<br>
<br>


## 🗂️폴더 구조

 ```
 📦 vanilla-07-promise              // 프로젝트 루트
│
├── 🗂️ .github                     // GitHub 워크플로우/Actions 등 자동화 설정
├── 🗂️ .vscode                     // VSCode 편집기 설정
│
├── 📁 api                         // 서버/DB 관련 유틸리티 및 테스트용 리소스
│   ├── 📁 bruno                   // Bruno API 테스트 파일
│   └── 📁 dbinit                  // DB 초기화 스크립트
│
├── 📁 dist                        // Vite 빌드 결과물(배포 파일)
├── 📁 node_modules                // npm 패키지들이 저장되는 폴더
│
├── 📁 public                      // 정적 리소스(빌드 없이 접근 가능)
│   ├── 📁 assets                  // 이미지, CSS, 컴포넌트 등 모든 정적 자원
│   │   ├── 🎨 components          // header, nav 등 공통 UI 컴포넌트 CSS
│   │   │   ├── header.css
│   │   │   └── nav.css
│   │   │
│   │   ├── 🎨 css                 // 전역 스타일 폴더
│   │   │   └── 🎨 base            // reset/variables/theme 등 기초 스타일 파일
│   │   │      ├── base.css
│   │   │      ├── global.css
│   │   │      ├── reset.css
│   │   │      ├── theme.css
│   │   │      └── variables.css
│   │   │
│   │   ├── 🖼️ images              // 모든 PNG/SVG 이미지 및 아이콘
│   │   │   ├── detail / login / mybox-icons / nav-icons ...
│   │   │   ├── trending-1.png ~ trending-10.png
│   │   │   └── 다양한 SVG, PNG 파일들
│   │   │
│   │   └── 🎨 common.css          // 공통 스타일
│   │
│   └── 🖼️ vite.svg                // Vite 기본 아이콘
│
├── 📁 src                         // 실제 애플리케이션 로직이 들어가는 핵심 폴더
│   ├── 📁 common                  // 공통 header/nav/토큰 관리/재사용 함수
│   │   ├── header.html
│   │   ├── header.ts
│   │   ├── like.ts
│   │   ├── nav.html
│   │   ├── nav.ts
│   │   ├── sub-section.ts
│   │   └── token.ts
│   │
│   ├── 📁 components              // 재사용 가능한 UI 컴포넌트
│   │   └── NoDataSearchPage.ts    // 검색에서 데이터 없을 때 보여줄 컴포넌트
│   │
│   ├── 📁 features                // 페이지(기능) 단위 모듈
│   │   ├── 📁 detail              // 상세보기 페이지
│   │   │   ├── detail.css
│   │   │   ├── detail.html
│   │   │   └── detail.ts
│   │   │
│   │   ├── 📁 home                // 홈 화면 기능
│   │   │   ├── home.html
│   │   │   ├── index.css
│   │   │   ├── index.ts
│   │   │   ├── top-author.css / top-author.html / top-author.ts
│   │   │   ├── trending-brunch.css / trending-brunch.html / trending-brunch.ts
│   │   │
│   │   ├── 📁 login               // 로그인 페이지
│   │   │   ├── login.css
│   │   │   ├── login.html
│   │   │   └── login.ts
│   │   │
│   │   ├── 📁 mybox               // 내보관함(My Box) 페이지
│   │   │   ├── mybox.css
│   │   │   ├── mybox.html
│   │   │   ├── mybox.ts
│   │   │   └── recent.ts
│   │   │
│   │   ├── 📁 mypage              // 마이페이지
│   │   │   ├── mypage.css
│   │   │   ├── mypage.html
│   │   │   └── mypage.ts
│   │   │
│   │   ├── 📁 search              // 검색 기능
│   │   │   ├── 📁 search-author   // 작가 검색
│   │   │   ├── 📁 search-nodata   // 검색 결과 없을 때
│   │   │   ├── 📁 search-result   // 검색 결과 페이지
│   │   │   ├── search.css
│   │   │   ├── search.html
│   │   │   └── search.ts
│   │   │
│   │   ├── 📁 signup              // 회원가입 페이지
│   │   │   ├── signup.css
│   │   │   ├── signup.html
│   │   │   └── signup.ts
│   │   │
│   │   ├── 📁 utils               // 공통 유틸리티 함수들
│   │   │   ├── pages              // 페이징 처리 관련
│   │   │   ├── auth.ts            // 인증 로직
│   │   │   ├── axios.ts           // axios 인스턴스 설정
│   │   │   ├── checklogin.ts      // 로그인 여부 확인
│   │   │   └── types.ts           // 공통 타입
│   │   │
│   │   ├── 📁 write               // 글쓰기 페이지
│   │   │   ├── write.css
│   │   │   ├── write.html
│   │   │   └── write.ts
│   │   │
│   │   └── 📁 writerhome          // 작가 홈(브런치 스타일)
│   │       ├── writerhome.css
│   │       ├── writerhome.html
│   │       └── writerhome.ts
│   │
│   ├── 📁 types                   // 전역 타입 정의
│   │   ├── mybox-type / mybox-type.ts
│   │   ├── search-author-type / search-author-type.ts
│   │   ├── search-result-type / search-result-type.ts
│   │   ├── writerhome-type / writerhome-type.ts
│   │   ├── apiClient.ts
│   │   ├── postApi.ts
│   │   └── upload.ts
│   │
│   ├── 💡 main.ts                 // 앱 진입 파일
│   ├── 💡 counter.ts              // 예제용 코드(템플릿)
│   ├── 🎨 style.css               // 전역 스타일
│   └── 🖼️ typescript.svg          // TS 로고 이미지
│
├── ⚙️ .gitignore                  // Git에 포함하지 않을 파일 목록
├── ⚙️ eslint.config.js            // ESLint 설정
├── 📄 index.html                  // 프로젝트 기본 HTML
├── 📦 package.json                // npm 패키지 설정 및 스크립트
├── 📦 package-lock.json           // 패키지 버전 고정 파일
├── ⚙️ prettier.config.js          // Prettier 코드 스타일 설정
├── 📄 [README.md](http://readme.md/)                   // 프로젝트 설명 문서
├── 📄 test.txt                    // 테스트 파일
├── ⚙️ tsconfig.json               // TypeScript 설정
└── ⚙️ vite.config.js              // Vite 번들 설정
```
