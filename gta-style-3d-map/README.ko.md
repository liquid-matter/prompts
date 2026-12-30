# 우리 동네 GTA 스타일 3D 지도 만들기 (three.js + OpenStreetMap)

AI 코딩 에이전트가 실제 동네를 차로 달릴 수 있는 3D 지도로 만들어 주는 프롬프트입니다. HTML 파일 하나, 서버와 API 키 없이 동작합니다.

[English](README.md) · [日本語](README.ja.md) · [모든 프롬프트](../README.ko.md)

![완성한 지도에서 달리는 도쿄, 서울, 할리우드](preview.jpg)

## 프롬프트

`[YOUR LANDMARK]`를 원하는 랜드마크로 바꾸고, 빈 폴더에서 에이전트에 붙여 넣으세요.

```text
Build one index.html: a realistic GTA-style 3D map of any town, that I can drive around.
- three.js from a CDN. No build step, no API keys. Must work when I double-click it.
- Search box: Nominatim finds the place, Overpass gives buildings, roads, water and parks 800 m around. Hills: AWS Terrarium tiles.
- Model [YOUR LANDMARK] in detail at its real spot.
- Car: CarConcept.glb from KhronosGroup/glTF-Sample-Assets, no logos. Arrow keys or touch, chase camera, stops at walls.
- Poly Haven sunset sky, asphalt and wall photos. Soft shadows, haze, puddles.
- Buildings with deep windows, shops and roof details. Trees, traffic.
- Round radar, M for full map, big place name. Credit OpenStreetMap and every asset.
Look at screenshots and keep fixing the worst thing.
```

랜드마크를 도쿄 타워로 하고 이 프롬프트만 Claude Opus 5.6에 한 번 붙여 넣은 결과입니다. 37분 걸렸습니다.

![노을 속 도쿄 타워 옆을 달리는 화면과 전체 지도](prompt-only.jpg)

첫 번째 사진에 더 가깝게 만들려면 [details.txt](details.txt)도 함께 주세요. 소재 링크, 라이선스, 빛과 도로와 건물을 만드는 방법이 들어 있습니다.

## 실행

Chrome에서 `index.html`을 열고 동네를 입력합니다. 방향키로 운전하고, M을 누르면 전체 지도가 열립니다. 지도 데이터와 소재를 받으려면 인터넷이 필요합니다.

## 공개

`index.html`을 GitHub 리포지토리에 올리고 **Settings → Pages**를 켜세요. 다른 정적 호스팅도 됩니다. 페이지의 출처 표시는 그대로 두세요.

## 알아 둘 점

- 첫 번째 사진의 결과는 Claude Opus 5.6과 프롬프트를 세 번 주고받아 약 100분 걸렸습니다. `details.txt`는 그 작업을 정리한 것입니다.
- 길, 건물 윤곽, 언덕은 실제 데이터입니다. 건물 앞모습과 많은 높이는 추측입니다.
- 무료 지도 서버는 모두가 함께 씁니다. 한 번에 한 곳씩 검색하세요. 방문자가 많은 사이트라면 지도 데이터 서버를 따로 두세요.
- Rockstar Games, Take-Two와 관련이 없습니다.

## 출처

지도: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL). 지형: Mapzen, AWS. 자동차: Eric Chadwick / Darmstadt Graphics Group (CC BY 4.0, 수정함). 하늘과 재질: [Poly Haven](https://polyhaven.com) (CC0).
