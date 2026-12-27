# PlayCanvas 엔진 한국어판 예제 텍스처·이펙트 (CC0 · MIT)

PlayCanvas 엔진 한국어판 예제가 쓰는 텍스처와 이펙트 이미지 중 재배포 조건이 확인된 것만 모았습니다. 원본은 playcanvas/engine 저장소 examples/assets/textures 이고, 세트마다 출처 표기(.txt)가 들어 있습니다.

## 수록

- `bricks076a/` — ambientCG "Bricks 076 A" 1K 세트 5장(ao·color·height·normal·roughness, webp). CC0.
- `ground092c/` — ambientCG "Ground 092 C" 1K 세트 5장. CC0.
- `terrain/` — Poly Haven 항공 촬영 지형 12장(aerial_grass_rock, sparse_grass, dirt_aerial_02, aerial_rocks_02, aerial_beach_01, rock_face_03의 diffuse+normal) + motionforgepictures "Canyon and River Height Map" 2장. CC0.
- `caustics.jpg` — 수중 코스틱 패턴(Davis3D, OpenGameArt). CC0.
- `hatch-0.jpg`~`hatch-5.jpg` — 크로스해칭 패턴 6장(spite/cross-hatching). MIT.
- `lens-flare/` — 렌즈플레어·광원 스프라이트 24장(512×512 PNG, PlayCanvas가 numpy 스크립트로 절차 생성). MIT.
- `vfx/` — 스모크·폭발 플립북 2장(8×8 프레임), 스코치·탄흔·룬 데칼 3장(PlayCanvas 절차 생성). MIT.

## 사용

- PBR 세트는 color/normal/roughness/height를 그대로 슬롯에 넣으면 됩니다. normal은 OpenGL 규약(초록 위)입니다.
- vfx 플립북은 8×8 격자이고, 셰이더에서 프레임 인덱스로 잘라 쓰면 됩니다.
- CC0 항목은 표기가 필요 없고, MIT 항목(hatch, lens-flare, vfx)은 MIT 고지를 남겨 주세요.
