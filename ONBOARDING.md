# 김비서 프로젝트 - 완성 가이드

> **프로젝트 개요**: AI 업무 비서 시스템 (김비서)  
> **완성일**: 2026-05-14  
> **최종 구성**: 6개 HTML 페이지 + SVG 다이어그램 + 데이터 파일

---

## 📋 목차
1. [프로젝트 구조](#프로젝트-구조)
2. [페이지별 상세 내용](#페이지별-상세-내용)
3. [기술 스택](#기술-스택)
4. [단계별 구현 내역](#단계별-구현-내역)
5. [네비게이션 시스템](#네비게이션-시스템)
6. [GitHub 배포 가이드](#github-배포-가이드)
7. [주요 기능 및 특징](#주요-기능-및-특징)
8. [다음 프로젝트 체크리스트](#다음-프로젝트-체크리스트)

---

## 프로젝트 구조

```
김비서-데이터/
├── 📄 index.html              [메인 랜딩 페이지]
├── 📊 dashboard.html           [업무 대시보드]
├── 📋 meeting-result.html      [회의록 분석]
├── 📈 chart.html               [매출 차트 분석]
├── 📑 report.html              [GSC Coffee 분석]
├── 📶 diagram.svg              [프로세스 다이어그램]
├── 🔐 .env.local               [GitHub 토큰] ← .gitignore에 등록
├── 🚫 .gitignore               [Git 무시 파일]
├── 📄 .claude/
│   ├── launch.json
│   └── settings.local.json
└── 📊 데이터 파일들
    ├── 매출데이터.csv
    ├── 업무목록.csv
    ├── 주간일정.txt
    ├── 프로젝트현황.csv
    └── 회의록.txt
```

---

## 페이지별 상세 내용

### 1️⃣ **index.html** (메인 랜딩 페이지)

**목적**: 프로젝트 소개 및 대시보드 진입점

**구성**:
- 배경: 그라데이션 + 애니메이션 Orbs (3개)
- 콘텐츠:
  - 배지: "✦ AI 업무 비서"
  - 제목: "김비서를 소개합니다"
  - 부제: 기능 설명 문구
  - 3개 기능 카드:
    - ✅ 할 일 관리
    - 📅 주간 일정
    - 📊 프로젝트 & 매출

**기술 사항**:
- CSS: Glassmorphism (backdrop-filter blur)
- 테마: Dark/Light 모드 (localStorage 사용)
- 상단 우측: 테마 토글 버튼
- 하단: "내 대시보드 보기 →" CTA 버튼

**스타일 특징**:
```css
- 배경 그라데이션: #6950e8 → #9b44c8 → #e86fc7
- 카드 호버: translateY(-10px) + 그림자 강화
- 텍스트 그라데이션: #fce7ff → #c4b5fd → #f9a8d4
```

---

### 2️⃣ **dashboard.html** (업무 대시보드)

**목적**: 4가지 업무 정보를 한눈에 파악하는 대시보드

**4개 섹션**:

#### 📌 섹션 1: 할 일 목록 (10개)
- 우선순위: High(빨강) / Medium(주황) / Low(초록)
- 상태: 진행중(파랑) / 완료(초록) / 대기(회색)
- 담당자 및 마감일 표시
- 체크박스: 완료 시 취소선 표시

#### 📅 섹션 2: 이번 주 일정 (5일 레이아웃)
- 월~금 일정 칼럼 방식
- 시간 + 일정명 표시
- 호버 시 스케일 애니메이션

#### 📋 섹션 3: 프로젝트 진행률 (6개 프로젝트)
- 진행률 바 (SVG) + 애니메이션
- 상태 배지: 진행중 / 준비중 / 마무리 / 기획중
- 담당자, 예산 정보 포함

#### 💰 섹션 4: 매출 요약
- KPI 카드 4개 (합계, 1월, 2월, 최다판매)
- 카테고리별 매출 비중 막대 그래프

**상단 헤더**:
- "← 메인" 버튼 (index.html 링크)
- 제목: "김비서 대시보드"
- 날짜 범위: "2026년 3월 10일(월) – 3월 14일(금)"
- 다크 모드 토글

**네비게이션 메뉴** (새로 추가):
```
📋 회의록 → meeting-result.html
📊 매출 현황 → chart.html
🔄 업무 프로세스 → diagram.svg
📈 사이트 분석 → report.html
```

---

### 3️⃣ **meeting-result.html** (회의록 분석)

**목적**: 회의 기록 및 액션 아이템 정리

**구성**:

**상단 헤더**:
- 배경색: 그라데이션 보라색 (#3b3f8c → #5c4eb5)
- 제목: "마케팅팀 주간회의"
- 메타 정보: 일시, 참석자, 작성자

**본문 3개 섹션**:

1. **논의 내용 요약** (5개 항목)
   - 불릿 포인트
   - 중요 내용 굵게 강조
   
2. **액션 아이템** (담당자별 분류)
   - 김대리 (1개)
   - 이과장 (2개)
   - 박사원 (1개)
   - 정팀장 (4개)
   
   각 항목에:
   - 우선순위 배지: P1(빨강) / P2(주황)
   - 상태 배지
   - 담당자 아바타
   - 마감일

3. **다음 회의** (배너)
   - "📅 2026년 3월 17일 (월) 오전 10시"

**네비게이션 메뉴** (sticky top: 0):
```
📋 회의록 (현재 페이지 강조)
📊 대시보드
💹 매출 현황
🔄 업무 프로세스
📈 사이트 분석
```

---

### 4️⃣ **chart.html** (매출 차트)

**목적**: 판매 데이터 시각화 및 분석

**구성**:

**헤더**:
- 배지: "Sales Analytics"
- 제목: "매출 데이터 분석"
- 기간: "2026년 1월 5일 ~ 2월 10일"

**KPI 카드 3개**:
- 누적 총매출: 71,006,000원
- 1월 매출: 46,499,000원
- 2월 매출 (~2/10): 24,507,000원

**2개 SVG 차트**:

1. **라인 차트**: 날짜별 매출 추이
   - X축: 날짜 (1/05 ~ 2/05)
   - Y축: 매출액
   - 애니메이션: draw-on (경로 그려지기)
   - 호버: 원 + 툴팁으로 금액 표시

2. **바 차트**: 제품별 총 매출 비교
   - 높이순 정렬 (내림차순)
   - 애니메이션: 스태거 grow
   - 호버: 막대 확대 + 툴팁

**네비게이션 메뉴** (sticky top: 0):
```
📋 회의록
📊 대시보드
💹 매출 현황 (현재 페이지 강조)
🔄 업무 프로세스
📈 사이트 분석
```

---

### 5️⃣ **report.html** (GSC Coffee 분석)

**목적**: 경쟁사 웹사이트 분석 리포트

**배경**: 커피 테마
- 그라데이션: #8b5a2b → #cd853f → #daa520
- 애니메이션 Orbs: 갈색/주황색 계열

**헤더 + 네비게이션**:
- Header: "GSC Coffee 분석"
- 토글: 다크 모드
- Nav (sticky): 5개 메뉴

**콘텐츠 구성**:

1. **📍 사이트 개요** (3개 카드)
   - 회사 정보
   - 운영 시간
   - 사업 모델

2. **🗂️ 사이트 구조** (정보 박스)
   - 메인 카테고리
   - 원산지별 분류

3. **🎨 디자인 분석** (3개 카드)
   - 비주얼 특성
   - UX/UI 특징
   - 기술 스택

4. **✨ 주요 기능** (4개 카드)
   - 쇼핑 기능
   - 고객 리뷰
   - 회원 혜택
   - SNS 연동

5. **🌾 상품 분류** (정보 박스)
   - 품질 등급
   - 특수 상품

6. **💰 가격 분석** (테이블 + 예상가)
   - 등급별 가격 범위
   - 100g당 예상가

7. **💪 강점** (4개 카드)
   - 시장 포지셔닝
   - 풍부한 원산지
   - 커뮤니티 활성화
   - 사용자 편의성

8. **🔧 개선 사항** (6개 카드)
   - 모바일 경험
   - 검색 & 필터링
   - 교육 콘텐츠
   - 결제 옵션
   - 국제화
   - 데이터 분석

---

### 6️⃣ **diagram.svg** (프로세스 다이어그램)

**목적**: 5단계 업무 프로세스 시각화

**구성**:
```
[01 기획] → [02 제작] → [03 검토] → [04 배포] → [05 분석]
```

**스타일**:
- 각 단계 박스: 파스텔 색상 (블루→그린→옐로우→오렌지→퍼플)
- 박스 구성:
  - 상단 컬러 바
  - "STEP 01" 레이블 (작은 텍스트, 옅은 색)
  - 한글 단계명 (큰 텍스트, 진한 색)
  - 그라데이션 배경
  - 드롭 섀도우
  
- 화살표: 회색 (#94a3b8)
- 배경: 흰색

**SVG 기술**:
- linearGradient 5개
- marker (arrowhead)
- filter (drop shadow)
- 높이 200px, 폭 800px

---

## 기술 스택

### 🎨 프론트엔드
| 기술 | 용도 |
|------|------|
| **HTML5** | 마크업 구조 |
| **CSS3** | 스타일링 (Glassmorphism, Gradient) |
| **Vanilla JS** | 상호작용 (no 프레임워크) |
| **SVG** | 벡터 그래픽 |

### 🎯 CSS 주요 기법

#### Glassmorphism
```css
background: rgba(255,255,255,0.22);
border: 1px solid rgba(255,255,255,0.5);
backdrop-filter: blur(28px);
-webkit-backdrop-filter: blur(28px);
border-radius: 22px;
box-shadow: 0 12px 48px rgba(80,40,160,0.15);
```

#### 그라데이션 배경
```css
background: linear-gradient(135deg, #6950e8 0%, #9b44c8 45%, #e86fc7 100%);
```

#### 애니메이션 Orbs
```css
@keyframes drift {
  0%,100% { transform: translate(0,0) scale(1); }
  33%      { transform: translate(22px,-18px) scale(1.06); }
  66%      { transform: translate(-12px,12px) scale(0.96); }
}
```

#### 호버 애니메이션
```css
transition: transform 0.28s cubic-bezier(.34,1.56,.64,1), box-shadow 0.28s;
.card:hover { transform: translateY(-8px); }
```

### 🌓 Dark/Light 모드
- 방식: CSS 변수 + localStorage
- 키: `kim-theme`
- 값: `'light'` 또는 `'dark'`
- 적용: `[data-theme="dark"]` 선택자

```javascript
function toggleTheme() {
  const next = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', next);
  localStorage.setItem('kim-theme', next);
}
```

### 📊 SVG 차트 (Chart.html)
- **라인 차트**: 경로 애니메이션 + 점 호버
- **바 차트**: 스태거 애니메이션 + 호버 효과
- **툴팁**: Fixed positioning, 동적 생성
- 라이브러리: **없음** (순수 SVG + JavaScript)

---

## 단계별 구현 내역

### 🔄 Phase 1: 기초 페이지 구축

#### 1-1. index.html 생성
```
목표: 메인 랜딩 페이지 완성
- 배경: 그라데이션 + Orbs
- 콘텐츠: 배지, 제목, 부제, 기능 카드 3개
- 버튼: 대시보드 이동
- 토글: 다크 모드
시간: ~2시간
```

#### 1-2. dashboard.html 생성
```
목표: 4섹션 대시보드 완성
- 할 일 목록 (scrollable, 10개)
- 주간 일정 (5일 그리드)
- 프로젝트 진행률 (6개, 프로그레스 바)
- 매출 요약 (KPI + 카테고리 분석)
- 헤더: back 버튼, 제목, 날짜, 토글
시간: ~3시간
```

### 🔄 Phase 2: 프리미엄 디자인 업그레이드

#### 2-1. index.html + dashboard.html 개선
```
목표: Glassmorphism + Gradient 적용
- CSS 변수 시스템 구축 (색상, 그림자, 배경)
- 배경: 그라데이션 + Orbs
- 카드: Glassmorphism 스타일
- 호버 효과: translateY + box-shadow
- 다크 모드: [data-theme="dark"] 선택자
- localStorage: 테마 저장
- JavaScript: toggleTheme(), syncUI()
시간: ~2시간
```

### 🔄 Phase 3: 데이터 분석 페이지

#### 3-1. meeting-result.html 생성
```
목표: 회의록 분석 문서 완성
- 헤더: 그라데이션 배경 (보라색)
- 논의 내용 요약 (5개 불릿)
- 액션 아이템 (담당자별 4개 그룹)
  - 김대리 1개
  - 이과장 2개
  - 박사원 1개
  - 정팀장 4개
- 각 아이템: 우선순위 + 상태 + 담당자 + 마감일
- 다음 회의: 배너
- 인쇄 버튼: PDF 저장
시간: ~2시간
```

#### 3-2. chart.html 생성
```
목표: 매출 데이터 SVG 차트 분석
- 헤더: 배지 + 제목 + 기간
- KPI 카드 3개 (색상 다름)
- 라인 차트: 날짜별 매출 추이
  - SVG path 그리기
  - draw-on 애니메이션
  - 원 호버 + 툴팁
- 바 차트: 제품별 매출 비교
  - rect 높이 애니메이션
  - 호버 확대
  - 레이블 자동 정렬
- 데이터: JavaScript 배열
시간: ~3시간
```

#### 3-3. diagram.svg 생성
```
목표: 5단계 프로세스 다이어그램
- 배경: 흰색 + 라운드
- 5개 박스: 파스텔 색상 + 그라데이션
- 화살표: 박스 간 연결
- 드롭 섀도우: 깊이감
- 최종 크기: 800×200px
시간: ~1시간
```

### 🔄 Phase 4: 웹사이트 분석 리포트

#### 4-1. report.html 생성
```
목표: GSC Coffee 웹사이트 분석 리포트
- 배경: 커피 테마 그라데이션
- 헤더: sticky (토글 포함)
- 콘텐츠: 8개 섹션
  1. 사이트 개요 (3 카드)
  2. 사이트 구조 (정보 박스)
  3. 디자인 분석 (3 카드)
  4. 주요 기능 (4 카드)
  5. 상품 분류 (정보 박스)
  6. 가격 분석 (테이블)
  7. 강점 (4 카드)
  8. 개선 사항 (6 카드)
- 카드 그리드: auto-fit, minmax(280px, 1fr)
- 다크 모드: 커피 테마 색상 조정
시간: ~2시간
```

### 🔄 Phase 5: 네비게이션 시스템 통합

#### 5-1. 모든 페이지에 네비게이션 추가
```
목표: 5개 페이지 간 원활한 이동
- dashboard.html:
  - 위치: sticky top: 60px
  - 4개 버튼 (회의록, 매출, 프로세스, 분석)
  
- meeting-result.html:
  - 위치: sticky top: 0
  - 5개 버튼 (현재 페이지 강조)
  
- chart.html:
  - 위치: sticky top: 0
  - 5개 버튼 (현재 페이지 강조)
  
- report.html:
  - 위치: sticky top: 60px (header 아래)
  - 5개 버튼 (현재 페이지 강조)
  
JavaScript (모든 페이지):
function setActiveNav() {
  const currentPage = window.location.pathname.split('/').pop();
  document.querySelectorAll('.nav-item').forEach(item => {
    if (item.getAttribute('href') === currentPage) {
      item.classList.add('active');
    }
  });
}
setActiveNav();

시간: ~2시간
```

### 🔄 Phase 6: GitHub 배포

#### 6-1. 환경 설정
```
목표: GitHub 토큰 안전 저장 및 배포
- .env.local 생성
- .gitignore 생성 (.env.local 포함)
- Git 초기화
- 커밋 및 push
```

---

## 네비게이션 시스템

### 🎯 네비 메뉴 구조

**모든 HTML 페이지에 동일한 네비게이션**:
```html
<nav>
  <a href="meeting-result.html" class="nav-item">📋 회의록</a>
  <a href="dashboard.html" class="nav-item">📊 대시보드</a>
  <a href="chart.html" class="nav-item">💹 매출 현황</a>
  <a href="diagram.svg" class="nav-item">🔄 업무 프로세스</a>
  <a href="report.html" class="nav-item">📈 사이트 분석</a>
</nav>
```

### 🎨 네비 스타일

#### 기본 상태
```css
.nav-item {
  padding: 14px 24px;
  border-bottom: 3px solid transparent;
  text-decoration: none;
  font-size: 13.5px;
  font-weight: 600;
  color: var(--c-muted);
  transition: color 0.2s, border-color 0.2s;
}
```

#### 호버 상태
```css
.nav-item:hover {
  color: var(--c-text);  /* 강한 색상 */
}
```

#### 활성 상태 (현재 페이지)
```css
.nav-item.active {
  color: #818cf8;              /* dashboard */
  border-bottom-color: #818cf8;
}
```

**각 페이지별 활성 색상**:
- dashboard: #818cf8 (파랑)
- meeting-result: #5c4eb5 (보라)
- chart: #2563eb (파랑)
- report: #daa520 (금색)

### 🔧 활성 탭 감지 JavaScript

**모든 페이지에 동일하게 적용**:
```javascript
function setActiveNav() {
  const currentPage = window.location.pathname.split('/').pop() || 'dashboard.html';
  document.querySelectorAll('.nav-item').forEach(item => {
    const href = item.getAttribute('href');
    if (href === currentPage) {
      item.classList.add('active');
    } else {
      item.classList.remove('active');
    }
  });
}
setActiveNav();
```

**JavaScript 위치**: 각 HTML 파일의 `<script>` 마지막 부분

---

## GitHub 배포 가이드

### 🔐 Step 1: 환경 파일 설정

#### .env.local 생성
```
경로: 프로젝트 루트/
파일명: .env.local (정확하게)

내용:
# GitHub Token
GITHUB_TOKEN=ghp_your_actual_token_here
```

#### .gitignore 생성
```
경로: 프로젝트 루트/
파일명: .gitignore

필수 항목:
.env.local
.env.*.local
.env
node_modules/
.vscode/
.idea/
```

**중요**: .gitignore에 `.env.local` 반드시 포함
→ 토큰이 GitHub에 업로드되지 않음

### 🔑 Step 2: GitHub 토큰 생성

```
1. GitHub.com 로그인
2. Settings → Developer settings → Personal access tokens
3. "Generate new token" (classic)
4. 선택 항목:
   ☑ repo (전체)
   ☑ admin:repo_hook
   ☑ admin:org_hook
   ☐ (필요시 추가)
5. 토큰 복사 (한 번만 표시됨!)
6. .env.local에 저장
```

### 📦 Step 3: 프로젝트 초기화

```bash
# 프로젝트 폴더로 이동
cd "프로젝트 경로"

# Git 초기화
git init

# 사용자 정보 설정 (선택)
git config user.name "github_username"
git config user.email "email@example.com"
```

### 📝 Step 4: 파일 준비

```bash
# 모든 파일 staging
git add .

# 상태 확인 (.env.local이 제외됨을 확인)
git status
```

**중요**: `.env.local`이 "Untracked files"에 보이면 안 됨
→ 보이면 `.gitignore` 확인

### 💾 Step 5: 커밋

```bash
git commit -m "Initial commit: 프로젝트명 완성

- index.html: 메인 페이지
- dashboard.html: 대시보드
- meeting-result.html: 회의록
- chart.html: 매출 차트
- report.html: 분석 리포트
- diagram.svg: 프로세스 다이어그램
- 네비게이션 메뉴 통합
- 다크/라이트 모드 지원

Co-Authored-By: 이름 <email@example.com>"
```

### 🌐 Step 6: GitHub 연동

```bash
# 원격 저장소 추가
git remote add origin https://github.com/username/repo-name.git

# 브랜치명 변경 (main)
git branch -M main

# GitHub에 푸시
git push -u origin main
```

### ✅ Step 7: 배포 확인

```bash
# 현재 상태 확인
git status
# → "Your branch is up to date with 'origin/main'."

# 원격 저장소 확인
git remote -v
# → origin	https://github.com/username/repo-name.git (fetch)
# → origin	https://github.com/username/repo-name.git (push)
```

### 🔒 Step 8: 보안 점검

1. GitHub 설정 확인:
   ```
   Settings → Security → Secret scanning
   → 토큰 감지 여부 확인
   ```

2. 토큰이 노출된 경우:
   ```
   Settings → Developer settings → Tokens
   → 현재 토큰 삭제 (Delete)
   → 새 토큰 생성
   → .env.local 업데이트 (로컬에서만)
   → git add . 하지 말 것!
   ```

---

## 주요 기능 및 특징

### 🎯 1. Dark/Light 모드

**작동 원리**:
1. 페이지 로드 시 localStorage에서 theme 값 읽음
2. HTML의 `data-theme` 속성에 값 적용
3. CSS 변수가 자동으로 변경됨

**CSS 변수 구조**:
```css
:root {
  --card-bg: rgba(255,255,255,0.22);        /* 라이트 */
  --c-text: #1a1a2e;                        /* 라이트 */
  /* ... 30+ 변수 */
}

[data-theme="dark"] {
  --card-bg: rgba(255,255,255,0.07);        /* 다크 */
  --c-text: #e0e0e0;                        /* 다크 */
  /* ... 30+ 변수 */
}
```

**테마 토글**:
```javascript
function toggleTheme() {
  const next = document.documentElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
  document.documentElement.setAttribute('data-theme', next);
  localStorage.setItem('kim-theme', next);
  syncUI();  // 버튼 아이콘 업데이트
}
```

### 🎨 2. Glassmorphism 디자인

**정의**: 반투명 유리 효과의 UI 패턴

**핵심 CSS**:
```css
background: rgba(255,255,255,0.22);        /* 반투명 배경 */
border: 1px solid rgba(255,255,255,0.5);   /* 미묘한 보더 */
backdrop-filter: blur(28px);                /* 뒤 배경 블러 */
-webkit-backdrop-filter: blur(28px);        /* Safari 호환 */
```

**장점**:
- 현대적이고 세련된 느낌
- 배경과의 조화
- 레이어 구조 강조

### 🎬 3. 애니메이션

#### Orbs (배경 애니메이션)
```css
@keyframes drift {
  0%,100% { transform: translate(0,0) scale(1); }
  33%      { transform: translate(22px,-18px) scale(1.06); }
  66%      { transform: translate(-12px,12px) scale(0.96); }
}

.orb-1 { animation: drift 20s ease-in-out infinite; }
.orb-2 { animation: drift 26s ease-in-out infinite reverse; }
.orb-3 { animation: drift 18s ease-in-out infinite 6s; }
```

#### 호버 효과 (카드)
```javascript
// CSS cubic-bezier로 자연스러운 스프링 효과
transition: transform 0.28s cubic-bezier(.34,1.56,.64,1);
.card:hover { transform: translateY(-8px); }
```

#### SVG 차트 애니메이션
- **라인 차트**: stroke-dasharray 애니메이션 (경로가 그려짐)
- **바 차트**: height 애니메이션 + stagger (각각 지연)

### 📊 4. 반응형 디자인

**그리드 시스템**:
```css
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; }

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
}
```

**특징**:
- 모바일 (280px) ~ 데스크탑 (1360px+) 자동 조정
- 단축키: `gap: 20px`로 균일한 간격

### 🔍 5. 데이터 시각화

#### 프로그레스 바 (SVG)
```html
<div class="prog-track">
  <div class="prog-fill" style="width: 65%"></div>
</div>
```

**스타일**:
```css
.prog-fill {
  background: linear-gradient(90deg, #818cf8, #6366f1, #a78bfa);
  box-shadow: 0 0 8px rgba(99,102,241,0.5);  /* 글로우 */
}
```

#### SVG 차트 (JavaScript 생성)
```javascript
// 라인 차트: <path> 요소로 선 그리기
// 바 차트: <rect> 요소로 막대 그리기
// 모두 순수 DOM 조작, 차트 라이브러리 없음
```

### 🎭 6. 배지 & 상태 표시

**우선순위 배지**:
```css
.bp { font-size: 10.5px; font-weight: 700; padding: 3px 9px; border-radius: 50px; }
.bp-high   { background: rgba(248,113,113,0.18); color: #f87171; }
.bp-med    { background: rgba(251,146,60,0.18);  color: #fb923c; }
.bp-low    { background: rgba(74,222,128,0.18);  color: #4ade80; }
```

**상태 배지**:
```css
.bs-done { background: rgba(52,211,153,0.18); color: #34d399; }
.bs-ing  { background: rgba(99,102,241,0.18); color: #818cf8; }
.bs-wait { background: rgba(148,163,184,0.18); color: #94a3b8; }
```

**색상 체계**:
- 빨강: 높음 / 긴급 (#f87171)
- 주황: 중간 (#fb923c)
- 초록: 완료 / 낮음 (#4ade80)
- 파랑: 진행중 (#818cf8)
- 회색: 대기 (#94a3b8)

---

## 다음 프로젝트 체크리스트

### ✅ 프로젝트 시작 전 준비

- [ ] 프로젝트 폴더 생성
- [ ] 목표 및 페이지 구성 정의
- [ ] 데이터 구조 설계

### ✅ 페이지 구축 (1단계)

- [ ] index.html (메인 페이지) 생성
- [ ] 기본 스타일 및 레이아웃 구성
- [ ] 필요한 모든 HTML 페이지 생성

### ✅ 디자인 업그레이드 (2단계)

- [ ] Glassmorphism 스타일 적용
- [ ] CSS 변수 시스템 구축
- [ ] 그라데이션 배경 + Orbs 추가
- [ ] Dark/Light 모드 구현
  - [ ] CSS 변수 (라이트/다크)
  - [ ] JavaScript (toggleTheme, syncUI)
  - [ ] localStorage 연동

### ✅ 콘텐츠 추가 (3단계)

- [ ] 필수 데이터 및 정보 입력
- [ ] SVG 그래픽 생성 (필요시)
- [ ] 차트/다이어그램 구현

### ✅ 네비게이션 시스템 (4단계)

- [ ] 모든 페이지에 네비 메뉴 추가
- [ ] 네비 스타일 적용
- [ ] setActiveNav() 함수 구현
- [ ] 현재 페이지 강조 기능 테스트

### ✅ 최적화 및 검증 (5단계)

- [ ] 반응형 디자인 테스트 (모바일/데스크탑)
- [ ] 다크 모드 전환 테스트
- [ ] 모든 링크 및 버튼 동작 확인
- [ ] 브라우저 호환성 확인 (Chrome, Safari, Edge)

### ✅ GitHub 배포 (6단계)

- [ ] .env.local 파일 생성 (토큰 저장)
- [ ] .gitignore 파일 생성 (.env.local 포함)
- [ ] GitHub 계정 및 레포 생성
- [ ] Git 초기화 및 커밋
- [ ] GitHub에 push
- [ ] 배포 상태 확인
- [ ] 토큰 보안 점검

### 📝 문서화

- [ ] ONBOARDING.md 작성
- [ ] README.md 작성 (선택)
- [ ] 주석 추가 (복잡한 로직)

---

## 💡 팁 & 주의사항

### 🎨 디자인 일관성 유지

1. **색상 팔레트 정하기**:
   - 배경 그라데이션: 프로젝트 테마에 맞게
   - Orbs: 그라데이션과 조화되는 색상
   - 텍스트: 충분한 명도 차이 (접근성)

2. **간격 (Spacing) 규칙**:
   - gap: 16px, 20px, 22px (일관성)
   - padding: 20px ~ 44px (컨텐츠 영역)
   - margin: auto 또는 특정 값

3. **보더 반경 (Border Radius)**:
   - 카드: 20px ~ 24px
   - 버튼: 50px (필 모양)
   - 입력창: 10px ~ 16px

### ⚡ 성능 최적화

1. **CSS**:
   - 변수 사용으로 중복 코드 최소화
   - `will-change` 애니메이션 힌트 (선택)

2. **JavaScript**:
   - 불필요한 DOM 접근 최소화
   - 이벤트 위임 활용
   - 메모리 누수 방지 (특히 addEventListener)

3. **이미지**:
   - SVG 사용 (확대해도 깨지지 않음)
   - WebP 형식 (지원 브라우저)

### 🔒 보안

1. **토큰 관리**:
   - `.env.local`은 절대 커밋 금지
   - `.gitignore` 필수 등록
   - 토큰 노출 시 즉시 revoke

2. **입력 검증**:
   - 사용자 입력 sanitize (XSS 방지)
   - API 요청 검증

3. **HTTPS**:
   - GitHub Pages 자동 HTTPS
   - 로컬 개발: localhost 사용

### 📱 크로스 브라우저 호환성

| 기능 | Chrome | Firefox | Safari | Edge |
|------|--------|---------|--------|------|
| backdrop-filter | ✓ | ✓ | ✓ (10.1+) | ✓ |
| -webkit- prefix | 필요 | 불필요 | 필수 | 필요 |
| SVG | ✓ | ✓ | ✓ | ✓ |
| CSS Grid | ✓ | ✓ | ✓ | ✓ |
| localStorage | ✓ | ✓ | ✓ | ✓ |

**Safari 호환성**:
```css
/* backdrop-filter는 -webkit 필수 */
-webkit-backdrop-filter: blur(28px);
backdrop-filter: blur(28px);
```

---

## 📚 참고 리소스

### CSS 참고
- MDN Web Docs (CSS Grid, Flexbox)
- Cubic Bezier Generator (easing functions)
- CSS Tricks (Glassmorphism, Gradients)

### JavaScript
- MDN (DOM, localStorage, Events)
- JavaScript.info (JavaScript 기본)

### 디자인 영감
- Dribbble (UI/UX 트렌드)
- Behance (포트폴리오)
- CodePen (실시간 예제)

### 배포
- GitHub Pages (무료 호스팅)
- Netlify (자동 배포)
- Vercel (Next.js, 정적 사이트)

---

## 🎓 학습 경로

이 프로젝트를 통해 학습한 기술:

1. **CSS 심화**
   - Flexbox, Grid
   - Glassmorphism
   - CSS 변수 (Custom Properties)
   - 애니메이션 & 트랜지션

2. **Vanilla JavaScript**
   - DOM 조작
   - 이벤트 핸들링
   - localStorage API
   - 동적 요소 생성 (SVG)

3. **SVG**
   - 벡터 그래픽
   - 경로 (path), 도형 (rect, circle)
   - 필터 & 그라데이션
   - 애니메이션

4. **Git & GitHub**
   - 버전 관리
   - 환경 변수 보안
   - 배포 자동화

5. **UI/UX 원칙**
   - 접근성 (Accessibility)
   - 반응형 디자인
   - 사용자 상호작용 피드백
   - 색상 심리학

---

## 🎯 마지막 체크리스트

프로젝트 완료 전 확인 사항:

- [ ] 모든 링크 동작 확인
- [ ] 다크/라이트 모드 전환 테스트
- [ ] 모바일 화면 크기에서 테스트 (375px, 768px, 1024px)
- [ ] 이미지/SVG 로딩 확인
- [ ] 텍스트 가독성 (명도, 크기)
- [ ] 버튼/입력창 호버 효과 확인
- [ ] 콘솔 오류 메시지 없음
- [ ] .gitignore에 민감 정보 포함
- [ ] 커밋 메시지 명확 (무엇을, 왜)
- [ ] GitHub 배포 성공

---

**문서 작성일**: 2026-05-14  
**버전**: 1.0 (완성)  
**다음 업데이트**: 필요시
