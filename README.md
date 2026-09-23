# Content Portfolio v12 — GitHub Pages 배포용

## 이번 변경
- 하단 PDF 버튼은 **포트폴리오 PDF 다운로드** 하나로 정리했습니다.
- GitHub raw PDF를 브라우저에서 가져와 실제 파일 다운로드를 시작합니다. 브라우저 보안 정책으로 직접 다운로드할 수 없는 경우 PDF 원본을 새 탭에서 여는 대체 동작이 있습니다.
- YouTube 153 오류 완화를 위해 문서와 iframe의 Referrer-Policy를 `strict-origin-when-cross-origin`으로 설정했습니다. 사이트 URL(Origin)도 iframe URL에 전달합니다.
- `file://`로 HTML을 직접 열었을 때는 작동하지 않을 가능성이 높은 YouTube iframe을 아예 생성하지 않고 안내와 원본 링크를 표시합니다.

## 꼭 확인해주세요
- **GitHub Pages에 배포한 실제 HTTPS URL에서** 영상 재생을 테스트하세요. 로컬 파일 더블클릭(`file://`)이나 ChatGPT의 HTML 미리보기에서는 YouTube 153 오류가 날 수 있습니다.
- 로컬 테스트는 이 폴더에서 `python3 -m http.server 8000` 실행 후 `http://localhost:8000` 접속으로 진행하세요.
- 배포된 페이지에서도 오류 153이 유지되면 실제 배포 URL과 테스트 브라우저를 알려 주세요. YouTube는 Referer가 정상이어도 일부 브라우저/영상 설정에서 재생을 거부할 수 있으므로, 항상 **YouTube에서 열기**를 대체 버튼으로 남겼습니다.
- 현재 PDF는 GitHub raw 링크에서 불러옵니다. PDF를 홈페이지 저장소에 복사할 경우, 버튼 주소를 같은 사이트의 상대 경로로 바꾸면 외부 요청 없이 안정적으로 다운로드할 수 있습니다.

## 파일 구성
- `index.html`: 페이지
- `styles.css`: 디자인
- `script.js`: 영상 갤러리·팝업·PDF 다운로드
- `assets/`: 임시 영상 썸네일
