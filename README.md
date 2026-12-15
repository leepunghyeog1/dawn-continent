# 여명의 대륙 v2.0 — 정식 앱 웹 빌드

DAWNBREAK CONTINENT · 도트 액션 RPG 정식 앱(v2.0)의 웹 번들을 GitHub Pages로 서빙하는 저장소입니다.

- 플레이 링크: https://leepunghyeog1.github.io/dawn-continent/
- 배포 방식: `main` 브랜치 루트(`/`) → GitHub Pages (Deploy from a branch, HTTPS 적용됨)
- 구성: `index.html`(단일 게임 빌드) · `assets/`(webp 일러스트·맵, mp3 사운드) · `assets.json` · `rel_meta.js` · `.nojekyll`

## 업데이트 방법

새 빌드를 올릴 때는 `main` 브랜치 루트의 파일을 새 빌드 내용으로 바꿔 커밋·푸시하면 됩니다. 푸시 후 GitHub Pages가 자동으로 다시 배포합니다(보통 30초~1분).

작업 사본: `work/gh-pages-deploy/` (이 저장소의 git 체크아웃), 원본 빌드: `work/retro-action-rpg-dev/release_app/www/`.
