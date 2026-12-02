# YEJI MOON — GitHub Pages

현재 포트폴리오의 HTML, CSS, JavaScript, 이미지, SVG, 웹폰트를 포함한 정적 사이트입니다.
설치나 빌드 명령은 필요하지 않습니다.

## 업로드 방법

1. ZIP을 압축 해제합니다.
2. GitHub 저장소에서 **Add file → Upload files**를 선택합니다.
3. `index.html`, `style.css`, `app.js`, `assets` 폴더 및 `.nojekyll`을 저장소 루트에 올립니다.
   - 이 파일들을 감싸는 상위 폴더나 ZIP 파일 자체를 올리지 마세요.
   - `assets` 안의 폴더 구조와 파일 이름을 유지해 주세요.
   - `.nojekyll`이 숨김 파일이라 선택되지 않아도, 이 사이트는 일반 정적 파일로 구성되어 동작합니다.
4. 업로드한 파일을 `main` 브랜치에 커밋합니다.
5. **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택합니다.
6. 브랜치를 **main**, 폴더를 **/(root)**로 지정하고 저장합니다.
7. 배포가 끝나면 Pages 화면에 표시되는 사이트 주소를 엽니다.

## 포함된 기능

- 히어로 Yeji Moon 타이포그래피 및 그리드
- 스크롤 안내와 상하 움직임
- 작업 카테고리 필터 및 썸네일 호버 확대
- 각 작업 상세, 결과물 갤러리, About 및 연락 영역
- 뒤로가기와 스크롤 위치에 따라 표시되는 TOP 버튼
- 모바일 반응형 레이아웃

## 파일 구성

- `index.html`: 시작 페이지
- `style.css`: 레이아웃과 애니메이션
- `app.js`: 페이지 이동과 인터랙션
- `assets/`: 모든 작업 이미지와 SVG 그래픽
- `assets/fonts/`: 나눔명조 및 프리텐다드 웹폰트와 라이선스

## 참고

페이지 전환은 `#work`, `#about` 등의 해시 주소를 사용하므로 GitHub Pages에서 별도 라우팅 설정이 필요하지 않습니다.
이미지와 웹폰트는 로컬 파일을 사용합니다. Georgia, Times New Roman, Arial 등 시스템 글꼴은 기존 사이트와 동일한 방식으로 사용됩니다.
메인 타이틀의 나눔명조 글자는 벡터로 포함되어 있습니다.
비핸스 버튼은 외부 프로필로 연결됩니다.
작업 보러가기 버튼은 현재 사이트 내부 결과물 갤러리로 연결됩니다.
