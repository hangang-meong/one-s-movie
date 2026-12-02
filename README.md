# Scenemap — 골목 산책

Wander(걷다) → Discover(발견하다) → Stay(머무르다)로 이어지는 Scenemap 브랜드 사이트입니다.
빌드 과정 없이 `index.html` 하나와 `assets` 폴더로 동작합니다.

## GitHub Pages로 배포하기

1. GitHub에서 새 저장소(Repository)를 만듭니다. 예: `scenemap`. 공개(Public)로 설정합니다.
2. 저장소 화면에서 **Add file → Upload files**를 누르고, 이 폴더 안의 내용(`index.html`, `README.md`, `.nojekyll`, `assets` 폴더)을 통째로 끌어다 놓은 뒤 **Commit changes**를 누릅니다.
   - `index.html`이 저장소 맨 위(루트)에 있어야 합니다. 폴더째 한 단계 더 들어가지 않도록 주의하세요.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Source**를 `Deploy from a branch`로, **Branch**를 `main` / `/ (root)`로 고르고 **Save**를 누릅니다.
5. 1~2분 뒤 같은 화면 위쪽에 주소가 나타납니다: `https://<아이디>.github.io/scenemap/`

## 내 도메인 연결 (선택)

Settings → Pages → **Custom domain**에 도메인(예: `scenemap.com`)을 입력하고, 도메인 업체에서 GitHub가 안내하는 DNS 레코드를 추가하면 됩니다. 연결 후 **Enforce HTTPS**를 켜 주세요.

## 수정하기

- 자막 문구: `index.html`에서 `class="sub"`가 붙은 줄, 카페·책방 문구는 아래 스크립트의 `rooms` 부분
- 사진 교체: `assets` 폴더의 같은 이름 파일을 바꿔 넣기
- 소리 크기: 스크립트의 `mixFor()` 숫자(0~1)
- 가게 위 점 위치: `class="spot"` 버튼의 `left` / `top` 값

## 출처

- 사진: Unsplash (J Shim, SnowyAlex, lee seunghyub, Trista Le, Dave Michuda, Roman @rm_reins, Katja Ano) — Unsplash License
- 소리: Pixabay — Pixabay Content License
