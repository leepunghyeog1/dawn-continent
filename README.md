# 여명의 대륙 v2.1 — 정식 앱 웹 빌드

DAWNBREAK CONTINENT · 도트 액션 RPG 정식 앱(v2.1)의 웹 번들을 GitHub Pages로 서빙하는 저장소입니다.

- 플레이 링크: https://leepunghyeog1.github.io/dawn-continent/
- 배포 방식: `main` 브랜치 루트(`/`) → GitHub Pages (Deploy from a branch, HTTPS 적용됨)
- 구성: `index.html`(단일 게임 빌드) · `assets/`(webp 일러스트·맵·이펙트 시트, mp3 사운드) · `assets.json` · `rel_meta.js` · `.nojekyll`

## v2.1 변경점

- 인게임 진입 시 타이틀 DOM 패널(`#title.show`)이 HUD 위에 남던 버그 수정
- 4직업 기본공격 1·2·3타 콤보 연출(지면 균열·빛의 강사·육망성 룬진/메테오·잔영 3연참/십자 광섬) 인게임 반영
- EP.1~11 전 에피소드 개방 + 11세트(6부위·2/4/6 세트효과·고유효과) 능력치·드랍 연결
- 자체 제작 효과음 10종 추가(총 28종) 및 전투·UI 이벤트 연결

## 업데이트 방법

새 빌드를 올릴 때는 `main` 브랜치 루트의 파일을 새 빌드 내용으로 바꿔 커밋·푸시하면 됩니다. 푸시 후 GitHub Pages가 자동으로 다시 배포합니다(보통 30초~1분).

작업 사본: `work/gh-pages-deploy/` (이 저장소의 git 체크아웃), 원본 빌드: `work/retro-action-rpg-dev/release_app/www/`.
