# 벽바둑 II 온라인 대전 - GitHub Pages 배포용

## 1. GitHub 저장소에 올리기
1. GitHub에 로그인하고 새 저장소(repository)를 만듭니다.
2. 저장소는 Public으로 설정하는 것이 GitHub Pages 무료 사용에 가장 간단합니다.
3. `Add file` → `Upload files`를 선택합니다.
4. 이 폴더 안의 `index.html`, `.nojekyll` 파일을 저장소 최상위(root)에 업로드하고 커밋합니다.

## 2. GitHub Pages 켜기
1. 저장소의 `Settings` → `Pages`로 이동합니다.
2. `Build and deployment`에서 `Deploy from a branch`를 선택합니다.
3. Branch는 `main`, Folder는 `/ (root)`로 선택하고 `Save`를 누릅니다.
4. 잠시 후 Pages 화면에 표시되는 `https://<사용자명>.github.io/<저장소명>/` 주소를 엽니다.

## 3. Firebase에 배포 도메인 허용하기
1. Firebase Console에서 프로젝트 `wallgo-ii`를 엽니다.
2. `Authentication` → `Settings` → `Authorized domains`로 이동합니다.
3. `Add domain`을 눌러 GitHub Pages의 호스트 도메인(예: `<사용자명>.github.io`)을 추가합니다.
   - `https://`와 저장소 경로(`/저장소명/`)는 빼고 도메인만 입력합니다.
4. `Authentication` → `Sign-in method`에서 `Anonymous`가 활성화되어 있는지 확인합니다.
5. Realtime Database가 생성되어 있고 데이터베이스 URL이 게임 설정과 일치하는지 확인합니다.

## 4. 게임 접속
1. PC와 모바일 양쪽에서 같은 GitHub Pages HTTPS 주소를 엽니다.
2. 온라인 2인 또는 3인 모드를 선택합니다.
3. Firebase 웹 앱 설정 JSON을 각 기기의 입력란에 붙여넣고 `Firebase 연결`을 누릅니다.
4. 한쪽에서 방을 만들고 표시된 6자리 코드를 다른 쪽에서 입력해 참가합니다.

## 참고
- `index.html`은 기존 게임 파일을 그대로 배포용 이름으로 복사한 것입니다. 게임 로직을 새로 변경하지 않았습니다.
- Firebase 웹 설정의 `apiKey`는 브라우저에 노출되는 공개 식별용 설정입니다. 보안은 Realtime Database Rules와 Firebase Authentication으로 관리해야 합니다. 데이터베이스 규칙을 무조건 공개 읽기/쓰기로 바꾸지 마세요.
- GitHub Pages 배포 직후에는 반영까지 몇 분 걸릴 수 있습니다. 페이지가 이전 버전으로 보이면 새로고침하거나 브라우저 캐시를 비우세요.
- GitHub Pages 주소를 Firebase Authorized domains에 추가한 뒤에도 인증이 안 되면 브라우저에서 표시되는 오류 문구를 확인해야 합니다.
