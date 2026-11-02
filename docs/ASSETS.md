# 디자인 자산

| 자산 | 용도 | 상태 |
| --- | --- | --- |
| `web/assets/design/design-01.png` | 후보 준비·사진 선택의 확정 UI 디자인 | 디자인 예시. 실제 장소 검증 자료가 아님 |
| `web/assets/design/design-02.png` | 대안 비교·변경 확인의 확정 UI 디자인 | 수치는 화면 설계 예시 |
| `web/assets/design/design-03.png` | 여행 소개·추억 카드의 확정 UI 디자인 | 가족 사진·AI 캐릭터는 디자인 예시이며 API 변환 결과가 아님 |
| `web/assets/fonts/SUIT-Variable.woff2` | 앱의 로컬 한글 글꼴 | 공식 SUIT 배포 파일, 수정 없이 포함 |
| `web/assets/fonts/OFL.txt` | 글꼴 저작권·라이선스 고지 | 공식 라이선스 원문 |

기존 디자인 PNG는 참고 자료로 보존한다. 현재 후보 카드와 지도 핀에는 아래 사진 스타일 이미지를 사용한다. 실제 장소 검증 자료가 아니며 사용자가 올린 사진을 우선 표시한다.

글꼴 출처: https://github.com/sun-typeface/SUIT/blob/main/fonts/variable/woff2/SUIT-Variable.woff2

공식 글꼴의 Git blob SHA: `89d7e4c28fe8069a8110a79dc7ca3cd446745de9`.

디자인 예시 이미지 안의 확인일·거리·장소 수와 실행 코드의 가상 데이터는 구분한다. 코드의 일정 조건과 비용·보행 값은 검사 엔진의 계산 결과를 표시한다. 가족 사진의 AI 변환은 미연동이며, 수채화 가족은 AI로 만든 가상 가족 예시임을 표시한다.

## 사진 중심 디자인 (2026-11-02)

| 자산 | 용도 | 출처 |
| --- | --- | --- |
| `web/assets/flight-photo.png` | 탑승권 여행 카드의 비행기 날개·구름 이미지 | 내장 이미지 생성 도구로 제작한 사진 스타일 이미지 |
| `web/assets/place-photos.png` | 한옥·식사·시장·카페의 2×2 사진 시트, 후보 카드와 지도 핀 | 내장 이미지 생성 도구로 제작한 가상 장소 예시 |
| `web/assets/family-watercolor.png` | 가족 소개 카드 | 내장 이미지 생성 도구로 제작한 가상 가족 예시 |

지도 배경은 서울 종로 일대의 OpenStreetMap 표준 지도 타일을 화면에 필요한 한 단계 배율로 표시한다. 브라우저가 현재 화면에 필요한 타일만 지연 로드하며 자체 오프라인 타일 묶음이나 사전 다운로드를 제공하지 않는다. 실제 장소의 좌표를 수집한 앱이 아니므로, 핀과 연결선은 **일정 순서의 가상 배치**이며 도로 길찾기 결과가 아니다. 지도 안에 `© OpenStreetMap contributors`와 [저작권 링크](https://www.openstreetmap.org/copyright)를 항상 표시한다. [타일 사용 정책](https://operations.osmfoundation.org/policies/tiles/)에 따라 브라우저 기본 캐시와 Referer를 사용한다.

### 이미지 생성 프롬프트

비행기: Photorealistic passenger-window photography of an airplane wing sweeping diagonally from lower left to upper right over textured cumulus clouds. Pale blue sky, soft sunrise, blue and silver palette, realistic aluminum details, natural lens glare. Landscape 3:2, centered for wide crop. No airline logos, text, border, UI, illustration or 3D render.

장소: A square editorial Korean travel photography contact sheet, four equal square photos in a seamless 2×2 grid. Top left: traditional hanok courtyard with garden and mountains. Top right: Korean meal with rice, grilled fish, banchan and soup. Bottom left: traditional outdoor market with colorful stalls. Bottom right: hanok cafe table with tea, dessert and garden window. Natural light, detailed texture, subtle cool blue grading, central subjects suitable for circular thumbnails. No gutters, frames, text, UI, diagrams or illustration.
