# 맑은의원 홈페이지 (정적 사이트)

HTML/CSS만으로 만든 사이트라서 빌드 과정 없이 GitHub Pages에 그대로 올릴 수 있습니다.

## 구조
```
index.html                         메인
prices/index.html                  가격 안내
philosophy/index.html              진료 철학 (병원 소개 1~4번 상세)
treatments/<분류>/index.html       시술 안내 상세 (가격 안내 분류와 동일)
assets/style.css                   공통 스타일
assets/img/                        원장 사진, 약도
```

| 폴더 | 분류 |
|---|---|
| totalcare | 토탈 관리 프로그램 |
| pigment | 색소 관리 (잡티, 검버섯, 문신) |
| acne | 여드름 토탈 관리 프로그램 |
| acne-scar | 여드름 흉터 (서브시전, 펀치) |
| hair-removal | 레이저 제모 |
| botox | 보톡스 (바디 보톡스 포함) |
| filler | 필러 |
| contour | 윤곽주사 |
| thread-lifting | 실리프팅 |
| skinbooster | 스킨부스터 (본원 배합, 리쥬란 포함) |
| allograft | 동종진피 조직 스킨부스터 (리투오, 레이시아) |
| other-care | 피부질환, 비만클리닉 (알레르기·무좀·가려움증·습진 등 피부 질환 진료, 비만약 처방) |

## 나중에 수정할 곳 찾기
확인이 필요한 문구는 노란 배경(`<mark class="todo">`)으로 표시했습니다.
```
grep -rn 'class="todo"' .
```
수정을 마친 문구는 `<mark class="todo">`와 `</mark>`만 지우면 됩니다.

## 올리기 (GitHub Pages)
1. 저장소 만들고 이 폴더의 파일을 모두 올립니다.
2. Settings → Pages → Branch: main / root 선택.
3. canonical, sitemap.xml, robots.txt는 cleanclinic-dj.com 기준으로 설정되어 있습니다.

## 새 시술 페이지 추가
`treatments/botox/index.html`을 폴더째 복사해 내용만 바꾸고, 메인 `index.html`의 시술 안내 목록에 링크를 추가합니다.

## 새소식 · 원장 칼럼
- /news/ , /column/ 목록 페이지와 글별 폴더(예: /news/글주소/index.html)로 구성
- 새 글은 기존 글 폴더를 복사해 내용을 바꾸고, 목록 페이지·홈 화면(#news)·sitemap.xml에 항목을 추가
- 홈 화면 원장 인사말 위 "새소식" 한 줄(#news)은 가장 최근 새소식 2건을 표시하므로, 새소식을 올릴 때마다 제목·날짜·주소를 갱신(오래된 1건은 제외)
- 현재 칼럼: /column/totalcare-program/ (2026.12.07, 토탈 관리 프로그램)
