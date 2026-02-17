# PLANNER.KR — 배포 가이드

## 📁 프로젝트 구조
```
planner-app/
├── index.html
├── package.json
├── vite.config.js
├── public/
│   └── favicon.svg
└── src/
    ├── main.jsx
    └── App.jsx
```

---

## 🚀 Vercel 배포 (5분)

### 1단계 — Node.js 설치
https://nodejs.org 에서 LTS 버전 다운로드 후 설치

### 2단계 — GitHub 업로드
1. https://github.com 에서 계정 생성 (없으면)
2. 우측 상단 **+** → **New repository**
3. Repository 이름: `planner-kr` (Public 선택)
4. **Create repository** 클릭
5. 이 폴더 안의 파일들을 GitHub에 업로드:
   - **Upload an existing file** 클릭
   - 전체 폴더 드래그앤드롭
   - **Commit changes** 클릭

### 3단계 — Vercel 연동
1. https://vercel.com 에서 **Sign up with GitHub**
2. **Add New Project** → 방금 만든 `planner-kr` 선택
3. Framework: **Vite** (자동 감지됨)
4. **Deploy** 클릭
5. 1~2분 후 `https://planner-kr.vercel.app` 같은 URL 생성!

---

## 💻 로컬에서 먼저 테스트하기

```bash
# 이 폴더에서 터미널 열고:
npm install
npm run dev
# → http://localhost:5173 에서 확인
```

---

## 💾 데이터 저장 방식
- 브라우저의 **localStorage** 사용
- 같은 브라우저/기기에서는 데이터 영구 보존
- 다른 기기에서는 별도 저장됨 (기기마다 독립적)

---

## 🔄 코드 수정 후 재배포
GitHub에 파일을 다시 업로드하면 Vercel이 자동으로 재배포합니다.
