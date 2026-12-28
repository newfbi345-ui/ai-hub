# AI 협업 채팅방 (폰 홈 화면 설치 + PC 웹앱)

## 바로 올리는 방법 (GitHub Pages / Vercel)

### 방법 1: GitHub Pages (무료, 가장 간단)
1. GitHub에 새 공개 저장소 생성 (예: `ai-hub`)
2. 이 폴더 안의 파일 전부 업로드 (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`)
3. 저장소 `Settings → Pages → Branch: main / (root)` 저장
4. 생성된 `https://<아이디>.github.io/ai-hub/` 주소 접속

### 방법 2: Vercel (무료)
1. Vercel에 저장소 연결 후 배포 (별도 빌드 설정 없음, 정적 HTML)

## 안드로이드 폰에 앱처럼 설치하기
1. 위 주소를 **크롬(Chrome)**으로 열기
2. 오른쪽 위 `⋮` → **`홈 화면에 추가`** (또는 **`앱 설치`**) 누르기
3. 홈 화면 아이콘으로 전체화면 앱처럼 사용 가능

## 참고
- 별도 서버나 API 키 없이 브라우저 안에서 바로 작동합니다.
- 저장된 대화와 답변은 각 기기의 브라우저에 남습니다.
