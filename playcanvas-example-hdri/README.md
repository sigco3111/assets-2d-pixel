# PlayCanvas 엔진 한국어판 예제 HDRI (CC BY 4.0)

PlayCanvas 엔진 한국어판 예제가 환경광으로 쓰는 Poly Haven HDRI 3종입니다. 원본은 playcanvas/engine 저장소 examples/assets/hdri 이고, 파일마다 출처 표기(.txt)가 함께 들어 있습니다.

## 수록

| 파일 | 원본(Poly Haven) | 크기 | 라이선스 |
|---|---|---|---|
| empty-room.hdr | small_empty_room_2 | 24MB | CC BY 4.0 |
| st-peters-square.hdr | st_peters_square_night | 27MB | CC BY 4.0 |
| wide-street.hdr | wide_street_02 | 25MB | CC BY 4.0 |

## 사용

- three.js: RGBELoader/HDRLoader로 불러 `scene.environment`에 넣으면 됩니다.
- PlayCanvas: envAtlas로 변환해 쓰거나 skybox로 바로 걸 수 있습니다.
- 표기: "HDRI by Poly Haven (CC BY 4.0)" 형태로 저작자와 원본 링크를 남겨 주세요. 각 .txt 파일에 원본 URL이 있습니다.
