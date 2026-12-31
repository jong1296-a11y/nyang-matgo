# 🐱 냥냥이 방 동네 맞고

고양이 친구들과 한 판, 냥냥이 방 동네 맞고 — 폰 홈 화면에 설치해 오프라인에서도 즐길 수 있는 맞고(고스톱) 게임 PWA입니다.

- 라이브: https://jong1296-a11y.github.io/nyang-matgo/
- 마지막 빌드: 2026-12-31 (v4 미니멀 정통 레이아웃)

## 설치

안드로이드 크롬에서 위 주소를 연 뒤 **홈 화면에 추가 → 설치**, 아이폰 사파리는 **공유 → 홈 화면에 추가**.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 게임 본체 (화투패·고양이 캐릭터·🌐 한/영 전환·localStorage 저장 `aria_nyang_matgo_v1`) |
| `manifest.webmanifest` | 앱 이름·아이콘·standalone 설정 |
| `sw.js` | 오프라인 캐시 `nyang-matgo-pwa-v3` (cache-first, 내비게이션은 index.html 폴백) |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | 홈 화면 아이콘 |

## 고친 뒤 다시 배포하는 법

```bash
cd /workspace/work/pwa/nyang-matgo && python3 build.py     # downloads/nyang-matgo-game.html 을 고쳤다면
cd /workspace/work/deploy/nyang-matgo
for f in index.html manifest.webmanifest sw.js icon-192.png icon-512.png apple-touch-icon.png; do cp /workspace/work/pwa/nyang-matgo/$f .; done
git add -A && git commit -m "업데이트" && git push origin main && git push origin main:gh-pages --force
```

`sw.js`를 고쳤으면 `CACHE` 이름을 올려야 폰에 새 버전이 반영됩니다.
