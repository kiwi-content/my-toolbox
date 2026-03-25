# 🧰 내 툴박스

Claude로 만든 HTML 도구들을 관리하는 개인 대시보드입니다.

## 📁 폴더 구조

```
toolbox/
├── index.html        ← 대시보드 (이게 메인)
├── README.md
└── tools/
    ├── tweet-to-notes.html
    └── (새 도구들...)
```

## 🚀 GitHub Pages 배포 방법

1. GitHub에서 새 저장소 생성 (예: `my-toolbox`)
2. 이 폴더 전체를 업로드 (drag & drop으로도 가능)
3. 저장소 → **Settings** → **Pages** → Source: `main` 브랜치 → **Save**
4. 잠시 후 `https://[내아이디].github.io/my-toolbox` 로 접근 가능!

## ➕ 새 도구 추가하는 법

1. Claude에게 새 도구 만들어달라고 요청
2. 받은 `.html` 파일을 `tools/` 폴더에 저장
3. GitHub에 업로드
4. 대시보드에서 **"도구 추가"** 버튼 클릭 → 파일 경로 입력: `tools/파일명.html`

## 💾 백업 & 복원

도구 목록은 브라우저 localStorage에 저장됩니다.
- **내보내기** 버튼 → JSON 파일로 백업
- **가져오기** 버튼 → JSON 파일로 복원

## 📱 iPhone 홈 화면에 추가

GitHub Pages URL을 Safari로 접속 후:
공유 버튼(□↑) → **홈 화면에 추가** → 앱처럼 사용 가능!
