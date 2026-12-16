# 사무실의 실행 구조

한 대의 PC에서 브라우저, 사무실 서버, 호스트 연결 프로그램이 동작한다. 서버는 정적 화면과 HTTP API를 함께 제공한다. 연결 프로그램과 브라우저 확장은 각각 선택해서 사용한다.

| 실행 위치 | 시작점 | 입력과 출력 |
| --- | --- | --- |
| 브라우저 | [로그인](../public/login.mjs), [사무실](../public/app.js) | 로그인 후 HTTP로 상태를 받아 탐색, 직원, 업무와 공간을 갱신한다. 화면 테마는 [theme.js](../public/theme.js)가 처음 그리기 전에 적용한다. |
| Compose의 office 서비스 | [index.js](../server/index.js), [http.js](../server/http.js) | 인증과 요청 처리를 담당한다. [office.js](../server/office.js)가 업무 상태를 변경하고 [store.js](../server/store.js)가 SQLite에 저장한다. |
| 호스트 | [codex-bridge.mjs](../scripts/codex-bridge.mjs) | 관찰 결과를 공유 폴더에 기록한다. 설정에 따라 공개 대화 읽기, 검색용 기록과 지시 전달의 범위가 달라진다. |
| 연결한 브라우저 프로필 | [background.mjs](../extensions/browser-observer/background.mjs) | 허용한 탭의 감지 정보를 로컬 API에 보낸다. 웹 대화 보관은 별도로 선택한다. |

## 한 세션이 층에 나타나는 과정

1. 호스트가 현재 적재된 세션별로 프로젝트를 식별한다. 다른 프로젝트의 상태를 표시해도 대화 읽기와 지시 전송은 선택한 작업 폴더로 제한된다.
2. 서버의 [직원 연결 처리](../server/staff-connections.js)가 등록 정보와 관찰 결과를 대조한다. `GET /api/state`는 직원·업무와 로컬 세션을 함께 반환한다.
3. [office-activity.mjs](../public/office-activity.mjs)의 `activeOfficeProjects`가 등록 직원의 활성 프로젝트를 추린다. [workspace.mjs](../public/workspace.mjs)의 `syncProjects`가 [rooms.mjs](../public/rooms.mjs)의 방 배치와 이동 버튼, 장면을 갱신한다.
4. [office-3d.mjs](../public/office-3d.mjs)가 [office-models.mjs](../public/office-models.mjs)의 건물과 인물을 그린다. 방에 들어가거나 테마를 바꿀 때 업무 상태가 바뀌지 않는다. 층 번호는 다시 매길 수 있으므로 선택 복구에는 프로젝트와 방의 식별자를 쓴다.

층이 보이지 않으면 세션 생존 여부, 직원 연결, 활성 프로젝트 목록, 방 배치 순서로 확인한다. 공개 대화 수집을 켤 필요는 없다. [합성 데이터로 층 검증](development.md#활성-프로젝트-층-검증)과 [API 계약](api.md)을 참고한다.

## 정적 분석에서 확인한 경계

2026-12-16에 Archify로 `public`, `server`, `scripts`, `extensions`의 자체 JavaScript 파일 72개를 검사했다. 기본 모듈 분류에서 파일과 모듈의 순환 가져오기는 검출되지 않았다. 브라우저의 HTTP 요청과 호스트의 파일 교환은 가져오기 그래프에 나타나지 않는다.

- 호스트는 서버의 설정, 실행 옵션, 명령 형식과 공개 텍스트 처리 코드를 직접 가져온다. 이 계약을 변경할 때 서버와 호스트 양쪽을 함께 검증한다. `server/index.js`를 가져오면 서버가 시작되므로 공통 함수의 진입점으로 쓰지 않는다.
- 분기가 많은 곳은 `createHttpServer`, `readSearchHistory`, `OfficeScene.frame`이다. 각각 요청 경로와 인증, 검색 범위와 마스킹, 카메라와 인물 표시를 함께 점검한다. 복잡도만으로 동작 오류를 판단할 수 없다.
- 테스트, 외부 라이브러리, HTML과 CSS는 이 분석 대상에서 제외했다. 패키지 버전을 읽는 JSON 참조는 직접 확인했다. 별도 계층 규칙과 중복 검사는 적용하지 않았다. 화면은 [브라우저 검증 절차](development.md#화면-밀도계정-변경-검증)로 확인한다.
