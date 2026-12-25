# 제사넷 (jesa-net)

웹에서 하는 한국어 미스터리 게임입니다. `index.html` 이 시작 화면입니다.

- 바로 하기: https://seonggong23-droid.github.io/www-jesa-net/
- 제작: **_hyeokjin.jeon** ([Instagram](https://www.instagram.com/_hyeokjin.jeon/))
- 의견 · 버그 제보: [Instagram @_hyeokjin.jeon](https://www.instagram.com/_hyeokjin.jeon/) 으로 메시지를 보내 주세요. 어떤 화면에서 무엇을 했는지 적어 주시면 빨리 고칠 수 있습니다.

## 저작권

© 2026 _hyeokjin.jeon. All rights reserved.

이 게임의 기획 · 이야기 · 설정 · 연출과 이 저장소의 파일은 따로 적은 것(아래 ‘외부 자료’)을 빼고 모두 제작자에게 저작권이 있습니다.
허락 없이 복제 · 수정 · 재배포 · 상업적으로 이용할 수 없습니다. 링크로 공유하는 것은 얼마든지 괜찮습니다.

## 만든 방법

제작자가 기획하고 방향을 정했으며, 코드와 글의 일부는 제작자의 지시에 따라 AI(Anthropic의 Claude)로 만들었습니다.

## 외부 자료

아래 자료는 각자의 라이선스를 따릅니다. 라이선스 글은 함께 들어 있습니다.

| 자료 | 만든 이 | 라이선스 | 위치 |
| --- | --- | --- | --- |
| Galmuri11 글꼴 | Minseo Lee | SIL Open Font License 1.1 | `fonts/` (`fonts/Galmuri-OFL.txt`) |
| three.js (3D 오프닝) | three.js authors | MIT | `lib/` (`lib/three-LICENSE.txt`) |
| DotGothic16 · Nanum Pen Script · Noto Sans KR 글꼴 | 각 글꼴 제작자 | SIL Open Font License 1.1 | Google Fonts 에서 불러옴 (저장소에 없음) |

라디오 목소리(`snd/radio/`)는 공개 음성 합성 엔진 espeak-ng 로 만든 소리입니다. 엔진 자체는 들어 있지 않습니다.

효과음(`snd/sfx/`, 48개) 가운데 `click` · `alarm` · `boot` · `noise` · `type` 다섯 개는 제작자가 고른 무료 효과음입니다. 창 · 메뉴 · 알림 · 디스크 소리는 이 다섯 개를 자르고 높낮이를 바꿔 만들었고, 노크 · 문 · 북처럼 비슷한 원본이 없는 소리는 프로그램으로 직접 합성했습니다.

CD 드라이브 소리(`cdin` · `cdspin` · `cdseek` · `eject`)는 Freesound 에 CC0(퍼블릭 도메인)로 공개된 실제 드라이브 녹음을 잘라 이었습니다: sed4906 의 Disc drive close(556489) · eject(556488) · reading(556490), SamsterBirdies 의 DVD disc drive spinup/down(594043), EzoGaming 의 CD Seeking(613792).

제사넷 접속 화면 음악(`snd/bbm.mp3`)은 J. S. 바흐의 인벤션 8번(BWV 779, 저작권 만료) 1~12마디입니다. 악보는 Mutopia Project 의 공개 악보(Bach-Gesellschaft 판, CC0 — 퍼블릭 도메인)를 썼고, 소리는 다른 사람의 녹음이 아니라 직접 합성했습니다.

## 저장이 안 될 때

게임은 브라우저에 저장됩니다(localStorage). 사생활 보호 모드나 저장을 막은 설정에서는 저장되지 않고, 게임 안에 한 번 알림이 뜹니다.

## 파일

이 저장소에는 게임을 돌리는 파일만 들어 있습니다 (빌드 과정 없음). 정적 사이트로 그대로 올리면 됩니다.

- `index.html` — 바탕 화면 (Jesa XP)
- `jesa.html` — 제사넷 홈페이지
- `opening3d.html` — 3D 오프닝
- `img/` · `v/` · `snd/` · `fonts/` · `lib/` — 그림 · 영상 · 소리 · 글꼴 · 라이브러리
