# Liquid Glass Links

[English](README.md) | [Bahasa Indonesia](README.id.md) | **한국어**

iOS의 Liquid Glass 디자인에서 영감을 받은 단일 파일 링크 인 바이오(link-in-bio) 랜딩 페이지입니다. 별도의 프레임워크나 빌드 과정, 외부 의존성이 필요하지 않습니다. 설정 객체 하나만 수정하고 정적 호스팅에 올리면 바로 사용할 수 있습니다.

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Single file](https://img.shields.io/badge/single-file-8a5bff)
![No build step](https://img.shields.io/badge/no-build-21d4c4)

## 미리보기

![미리보기](preview.png)

라이브 데모: `https://seozaeah.github.io/REPO`

## 주요 기능

- **Liquid Glass 인터페이스.** 반투명 유리 질감, 가장자리의 반사광, 커서나 터치 지점을 따라 움직이는 하이라이트를 제공하며, 데스크톱 Chromium 브라우저에서는 실제 렌즈 굴절 효과가 적용됩니다.
- **시작 화면(Splash).** "클릭하여 입장" 화면이 브라우저의 자동 재생 정책을 충족하여 배경 음악이 안정적으로 재생됩니다.
- **Dynamic Island 스타일 음악 플레이어.** 쉐브론 버튼을 누르면 스프링 애니메이션과 함께 음악 캡슐이 열립니다. 스와이프할 수 있는 카드 스택, 탐색 가능한 진행 바, 음소거 버튼, Media Session API 기반의 잠금 화면 컨트롤을 지원합니다. 8초 동안 조작이 없으면 캡슐이 자동으로 닫히며, 모바일에서는 컴팩트한 크기로 표시됩니다.
- **유연한 배경.** 이미지, GIF, 반복 재생 동영상을 사용하거나 기본 오로라 애니메이션을 그대로 사용할 수 있습니다.
- **설정 가능한 링크 카드.** 각 카드는 새 탭에서 URL을 열거나 텍스트를 클립보드에 복사할 수 있습니다. 아이콘은 기본 제공 아이콘, 사용자 SVG, URL 이미지 중에서 선택할 수 있습니다.
- **반응형 및 접근성.** 모바일 우선 레이아웃, 세이프 에어리어 지원, 전체 키보드 탐색, ARIA 레이블, `prefers-reduced-motion` 지원을 갖추고 있습니다.
- **의존성 없음.** 프레임워크와 빌드 과정 없이 HTML 파일 하나로 구성됩니다. 외부 요청은 Google Fonts 스타일시트(Plus Jakarta Sans)뿐입니다.

## 빠른 시작

1. 이 저장소를 클론하거나 다운로드합니다.
2. `index.html`을 열어 `CONFIG` 객체를 수정합니다.
3. `music.json` 파일을 만듭니다([음악 설정](#음악-설정) 참고).
4. 정적 호스팅에 배포합니다([배포](#배포) 참고).

최소 프로젝트 구조:

```
.
├── index.html
├── music.json
└── README.md
```

> **참고:** 브라우저는 `file://` 프로토콜에서의 `fetch` 요청을 차단하므로, 페이지를 디스크에서 직접 열면 `music.json`을 불러올 수 없습니다. `npx serve` 또는 `python -m http.server`로 로컬 서버를 실행한 뒤 `http://localhost:8000`에 접속하세요. 또는 `music.fallback`에 곡 목록을 직접 작성할 수도 있습니다.

## 설정

모든 설정은 `index.html` 안의 `CONFIG` 객체 하나에 있습니다.

```js
const CONFIG = {
  name:   '이름',
  handle: '@username',
  avatar: '',                       // 프로필 이미지 URL. 비어 있으면 이니셜 표시
  bio:    '소개 문구\n두 번째 줄.',      // \n 은 줄바꿈

  background: {
    src: '',                        // 'bg.mp4', 'bg.gif', 'bg.jpg' 또는 URL. 비어 있으면 오로라
    poster: '',                     // 동영상 로딩 중 표시할 이미지
    dim: 0.35,                      // 0~1. 텍스트 가독성을 위해 배경을 어둡게 처리
    blur: 0                         // 추가 블러(px)
  },

  splash: { enabled: true, text: '클릭하여 입장' },

  music: {
    autoplay: true,
    volume: 0.6,
    url: 'music.json',              // 로컬 파일 또는 GitHub raw URL
    fallback: []                    // music.json 로딩 실패 시 사용
  },

  links: [ /* 아래 참고 */ ]
};
```

### 링크 카드 추가하기

`links` 안의 블록 하나를 복사해 바로 아래에 붙여 넣고, 블록 사이는 쉼표로 구분합니다.

```js
{ label: 'TikTok', sub: '@username', action: 'open', value: 'https://tiktok.com/@username',
  icon: 'link', brand: 'linear-gradient(145deg,#25f4ee,#fe2c55)', glow: 'rgba(254,44,85,.5)' },
```

| 필드 | 설명 |
|------|------|
| `label`  | 카드 제목 |
| `sub`    | 제목 아래 보조 텍스트 |
| `action` | `'open'`은 새 탭에서 URL을 엽니다. `'copy'`는 `value`를 클립보드에 복사합니다 |
| `value`  | URL(`open`일 때) 또는 복사할 텍스트(`copy`일 때) |
| `icon`   | 기본 아이콘: `discord`, `github`, `instagram`, `heart`, `link` |
| `img`    | 선택 사항. 아이콘을 대체할 이미지 URL이며, 불러오지 못하면 `icon`을 사용합니다 |
| `brand`  | 아이콘 뒤에 적용할 CSS 색상 또는 그라데이션 |
| `glow`   | 카드에 마우스를 올리거나 터치했을 때의 빛 색상(`rgba`) |

사용자 SVG 아이콘을 추가하려면 `index.html`에서 `const ICON = {`를 찾아 `myicon: '<svg viewBox="0 0 24 24">…</svg>'`와 같은 항목을 추가한 뒤, `icon: 'myicon'`으로 지정합니다.

## 음악 설정

재생 목록은 `music.json`에서 불러옵니다.

```json
[
  {
    "title": "곡 제목",
    "artist": "아티스트 이름",
    "cover": "https://example.com/cover.jpg",
    "mp3": "https://example.com/track.mp3"
  }
]
```

- `{ "tracks": [ ... ] }` 형식도 지원합니다.
- 다음 필드 별칭을 지원합니다: `title`/`name`, `artist`/`artists`, `cover`/`photo`/`image`, `mp3`/`src`/`url`.
- `mp3`는 오디오 파일의 직접 링크여야 합니다.
- 같은 저장소에 두거나 `https://raw.githubusercontent.com/USERNAME/REPO/main/music.json`과 같은 raw URL로 참조할 수 있습니다.
- `music.json`과 `fallback` 모두에서 곡을 찾지 못하면 플레이어는 자동으로 숨겨집니다.

## 배포

정적 파일로만 구성되어 있어 어디서든 호스팅할 수 있습니다.

**GitHub Pages**
1. 프로젝트를 GitHub 저장소에 푸시합니다.
2. **Settings → Pages**에서 **Deploy from a branch**를 선택하고 `main` 브랜치의 `/ (root)` 폴더를 지정합니다.
3. `https://USERNAME.github.io/REPO`에 접속합니다.

**Netlify, Cloudflare Pages, Vercel.** 저장소를 연결하거나 폴더를 드래그 앤 드롭합니다. 빌드 명령은 필요하지 않으며, 출력 디렉터리는 비워 두거나 `/`로 지정합니다.

## 브라우저 호환성

| 기능 | 지원 |
|------|------|
| CSS 유리 효과(블러, 하이라이트, 반사 가장자리) | 모든 최신 브라우저 |
| 유리 가장자리 렌즈 굴절 | 데스크톱 Chromium(Chrome, Edge, Brave 등) |
| Safari, iOS, Firefox | 굴절 없는 기본 CSS 유리 효과 |

`backdrop-filter`를 지원하지 않는 브라우저에서는 반투명 배경으로 대체됩니다.

## 자주 묻는 질문

**음악이 자동으로 재생되지 않습니다.**
브라우저는 오디오 재생 전에 사용자 상호작용을 요구합니다. 시작 화면(Splash)은 이를 위해 제공됩니다.

**모바일에서 배경 동영상이 재생되지 않습니다.**
용량이 작은 H.264 `.mp4` 파일을 사용하세요. 동영상은 `muted`와 `playsinline`으로 설정되어 있어 대부분의 모바일 브라우저에서 자동 재생됩니다.

**Safari에서 굴절 효과가 보이지 않습니다.**
Safari는 `backdrop-filter` 내부의 SVG 필터를 아직 지원하지 않으므로 기본 CSS 유리 효과가 적용됩니다.

## 기여

이슈와 풀 리퀘스트를 환영합니다. 개선할 수 있는 영역은 다음과 같습니다.

- 추가 색상 테마(라이트 모드, 오로라 프리셋)
- 더 많은 기본 아이콘
- 페이지 자체의 다국어 지원
- 별도 `config.json`을 통한 설정 옵션

이 프로젝트가 도움이 되었다면 스타를 눌러 주세요.

## 라이선스

MIT 라이선스에 따라 배포됩니다. 자세한 내용은 `LICENSE` 파일을 참고하세요.

## 제작자

[seozaeah](https://github.com/seozaeah)가 2026년 11월 28일에 제작했습니다.
