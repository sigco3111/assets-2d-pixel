# three.js 한국어판 자체 제작 2D 텍스처

three.js 한국어판을 만들면서 원본 아트를 대신해 새로 만든 텍스처입니다. 원본(ROME의 렌즈플레어, Flourish·Painterly Pack의 복셀 아트)은 쓰지 않았습니다.

## 수록

- `block-terrain/` — 블록/복셀 지형용 픽셀 텍스처 4장: `atlas.png`(예제 UV 배치용 아틀라스), `grass.png`, `dirt.png`, `grass_dirt.png`. 작은 타일이라 타일링·아틀라스 양쪽에 쓸 수 있습니다.
- `flare/` — 수학적 도형에서 절차적으로 만든 렌즈플레어·광원 스프라이트 3장: `glow.png`, `glow-alpha.png`(알파 포함), `halo.png`.

## 사용

- 블록 지형은 atlas.png 하나로 UV를 맞추거나 낱장을 타일링해 쓰면 됩니다.
- flare는 가산(additive) 블렌딩 스프라이트로 쓰도록 만든 원형 광원입니다.
- 라이선스: 자체 제작, 조건 없이 사용 가능(표기 불필요, 상업적 사용·수정·재배포 허용).
