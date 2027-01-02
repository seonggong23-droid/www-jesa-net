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

영상 가운데 아래 12편은 **AI로 만든 영상과 음성**입니다. 나오는 사람 · 가게 · 방송은 모두 꾸며 낸 것이며 실제 인물이나 단체와 관계가 없습니다.

- 파일: `v/` 의 `relief` · `news` · `lastmin` · `shoes` · `comm` · `keycap` · `sep17` · `porco` · `rite3` · `pcroom` · `window` · `apple`
- 화면: 제작자가 Google Flow 로 만든 장면을 자르고 이어 붙인 뒤, 자막과 옛날 비디오 느낌을 입혔습니다. 홍돈식품 광고의 골목 그림은 공개 모델 FLUX.2 klein 으로 그렸습니다.
- 목소리: 광고 성우 목소리는 공개 음성 합성 모델 Qwen3-TTS 로 만들었고, 실제 성우의 목소리를 흉내 내거나 복제하지 않았습니다. `news` 의 기자 목소리는 처음 영상에 있던 AI 음성을 본보기로, `porco` 의 마지막 한마디와 `shoes` 의 기자 목소리도 VoxCPM2 로 다시 만들었습니다. 나머지 대사는 Google Flow 의 음성입니다.
- 음악: 광고 음악은 새로 지은 가락을 프로그램으로 합성했습니다.

`v/` 의 `circle` · `circle_full` · `procession` · `march` · `clap` · `rec20` 6편도 제작자가 만든 **AI 영상**을 잘라 옛날 비디오 느낌을 입힌 것입니다. 나오는 사람은 모두 꾸며 낸 것입니다. 소리는 처음 영상에 있던 AI 음성과 현장음이고, `march` 의 마지막 한마디만 그 AI 음성을 본보기로 VoxCPM2 로 만들어 붙였습니다.

`v/puppet`(어린이 인형극)도 제작자가 만든 **AI 영상**입니다. 목소리와 노래는 처음 영상에 있던 AI 소리 그대로이고, 자막은 게임이 그립니다.

제사넷의 기사 · 행사 사진, 가족 사진, 제사넷 CD 사진, 회원 프로필, 전단의 돼지머리(`img/` 의 `ph_*` · `believers` · `group` · `family` · `father` · `cd` · `mp_*` · `sd*` · `sq*` · `pig_*` · `flyer*`)는 제작자가 만든 **AI 그림**을 낡은 사진처럼 손질한 것입니다. 실제 인물이나 단체의 사진이 아닙니다.

`v/` 의 `bday` · `hall2f` · `cctv` · `end_bad` · `end_merry` · `end_name` 6편은 Blender 로 만든 **3D 영상**입니다. 뒤의 3편에서 알아들을 수 없게 뭉개진 스피커 소리는 예전 라디오 목소리(공개 음성 합성 엔진 espeak-ng)를 낮추고 걸러 만들었습니다.

## 외부 자료

아래 자료는 각자의 라이선스를 따릅니다. 라이선스 글은 함께 들어 있습니다.

| 자료 | 만든 이 | 라이선스 | 위치 |
| --- | --- | --- | --- |
| Galmuri11 글꼴 | Minseo Lee | SIL Open Font License 1.1 | `fonts/` (`fonts/Galmuri-OFL.txt`) |
| three.js (3D 오프닝) | three.js authors | MIT | `lib/` (`lib/three-LICENSE.txt`) |
| DotGothic16 · Nanum Pen Script · Noto Sans KR 글꼴 | 각 글꼴 제작자 | SIL Open Font License 1.1 | Google Fonts 에서 불러옴 (저장소에 없음) |

라디오 목소리(`snd/radio/`)는 공개 음성 합성 모델 VoxCPM2(Apache-2.0)로 새로 만든 AI 목소리입니다. 실제 사람의 목소리를 흉내 내거나 복제하지 않았습니다. 모델 자체는 들어 있지 않습니다.

89.1 JESA FM 의 한 시간 방송(`snd/fm/`)도 모두 **AI 목소리와 직접 만든 소리**입니다. 디제이와 21:59 말씀은 VoxCPM2(`snd/radio/` 의 디제이 · 말씀과 같은 AI 목소리), 리포터 · 동네 어르신 · 봉사자 · 전화 신도도 VoxCPM2 로 글로만 목소리를 지어 만들었습니다. 광고 · 관리인 · 혼선 목소리는 Qwen3-TTS(Apache-2.0)로 글로만 지었고, 고친 대사는 그 AI 목소리를 본보기로 VoxCPM2 로 다시 녹음했습니다. 모두 실제 사람의 목소리를 흉내 내거나 복제하지 않았습니다. 연주곡 여섯 곡과 시보 · 징글 · 배경음악 · 효과음은 새로 지은 가락을 프로그램으로 합성했습니다 (다른 사람의 녹음 없음).

효과음(`snd/sfx/`, 48개) 가운데 `click` · `alarm` · `boot` · `noise` · `type` 다섯 개는 제작자가 고른 무료 효과음입니다. 창 · 메뉴 · 알림 · 디스크 소리는 이 다섯 개를 자르고 높낮이를 바꿔 만들었고, 노크 · 문 · 북처럼 비슷한 원본이 없는 소리는 프로그램으로 직접 합성했습니다.

CD 드라이브 소리(`cdin` · `cdspin` · `cdseek` · `eject`)는 Freesound 에 CC0(퍼블릭 도메인)로 공개된 실제 드라이브 녹음을 잘라 이었습니다: sed4906 의 Disc drive close(556489) · eject(556488) · reading(556490), SamsterBirdies 의 DVD disc drive spinup/down(594043), EzoGaming 의 CD Seeking(613792).

새 영상 12편의 효과음(발소리 · 비 · 귀뚜라미 · 숨소리 · 옷 스치는 소리 등)도 Freesound 에 CC0 로 공개된 녹음을 썼습니다: lzmraul(389453) · krokoi63(415518) · shelbyshark(476443) · TariqMK(497151) · lartti(523833) · brittgym98(532649) · Rico_Casazza(538930) · aidansamuel(540128) · sidequesting(541545, 618962) · cookies+policy(556626) · UGILA(571628) · leonelmail(579572) · Kawgrim(584866) · Nimlos(590659) · Elandre01(594387) · exorsten(613842) · hannahbelle144(614568) · ideaph(627854) · Urkki69(628260).

3D 영상 `hall2f` · `cctv` 의 기침 소리도 Freesound 의 CC0 녹음입니다: JD_Brick_Productions(620475). 나머지 소리는 프로그램으로 합성했고, `hall2f` 의 웅얼거리는 말씀은 예전 espeak-ng 목소리를 거꾸로 돌린 것입니다.

제사넷 접속 화면 음악(`snd/bbm.mp3`)은 J. S. 바흐의 인벤션 8번(BWV 779, 저작권 만료) 1~12마디입니다. 악보는 Mutopia Project 의 공개 악보(Bach-Gesellschaft 판, CC0 — 퍼블릭 도메인)를 썼고, 소리는 다른 사람의 녹음이 아니라 직접 합성했습니다.

## 저장이 안 될 때

게임은 브라우저에 저장됩니다(localStorage). 사생활 보호 모드나 저장을 막은 설정에서는 저장되지 않고, 게임 안에 한 번 알림이 뜹니다.

## 파일

이 저장소에는 게임을 돌리는 파일만 들어 있습니다 (빌드 과정 없음). 정적 사이트로 그대로 올리면 됩니다.

- `index.html` — 바탕 화면 (Jesa XP)
- `jesa.html` — 제사넷 홈페이지
- `opening3d.html` — 3D 오프닝
- `img/` · `v/` · `snd/` · `fonts/` · `lib/` — 그림 · 영상 · 소리 · 글꼴 · 라이브러리
