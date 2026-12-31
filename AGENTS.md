
# AGENTS.md

## 프로젝트
- HTML과 JavaScript 기반 TODO Frontend 프로젝트이다.
- Backend는 onboarding-todo-server 저장소에서 관리한다.
- 두 저장소는 API 계약을 통해 연결된다.

## 프로젝트 구조 및 파일별 책임
- 기존 프로젝트의 폴더 구조와 코딩 컨벤션을 유지한다.
- index.html은 화면 구조와 입력 요소를 정의한다.
- js/app.js는 화면 렌더링 및 사용자 이벤트 처리를 담당한다.
- js/api.js는 Backend API 호출을 담당한다.
- js/config.js는 Backend API 주소를 관리한다.
- tests/api.test.js는 API 호출에 대한 테스트를 담당한다.

## API 호출 및 계약
- fetch 호출은 js/api.js에서만 수행한다.
- Backend API 주소는 js/config.js에서만 관리한다.
- 기존 API 경로와 JSON 필드 이름을 유지한다.
- JSON 필드 이름은 snake_case를 사용한다.
- 날짜 형식은 YYYY-MM-DD를 사용한다.
- PATCH 요청은 변경할 필드만 전송한다.
- Backend의 API 계약과 상태 코드를 확인한다.
- API 계약이 변경되면 상대 저장소에 필요한 변경 사항을 확인한다.

## 화면 및 오류 처리
- API 호출 실패 시 사용자가 오류를 확인할 수 있도록 표시한다.
- 실패한 API 요청을 성공한 것처럼 처리하지 않는다.
- 기존 화면 구조와 동작을 불필요하게 변경하지 않는다.

## Git 및 PR
- 브랜치 이름은 type/#번호-설명 형식을 사용한다.
- 커밋 메시지는 #번호 type: 내용 형식을 사용한다.
- PR 제목은 [#번호] 제목 형식을 사용한다.
- 기능 완료 PR에는 Closes #번호를 작성한다.
- Merge는 Squash Merge 방식으로 진행한다.

## 테스트 및 배포
- API 호출 기능을 수정하면 관련 테스트도 작성하거나 수정한다.
- node --test를 실행하고 결과를 확인한다.
- 모든 테스트가 통과한 후 Merge한다.
- API 계약이 변경되면 Backend 배포가 완료된 후 Frontend를 Merge한다.

## 금지사항
- Issue 범위를 벗어난 파일이나 코드를 수정하지 않는다.
- 불필요한 npm 패키지를 추가하지 않는다.
- 비밀번호 및 비밀 정보를 코드에 작성하거나 노출하지 않는다.
- 테스트를 통과시키기 위해 기존 테스트를 삭제하거나 건너뛰지 않는다.
- 개발자의 승인 없이 Git Push, Merge 및 배포를 수행하지 않는다.

## 작업 완료 전 확인
- [ ] fetch 호출이 js/api.js에만 존재하는가?
- [ ] Backend API 계약을 준수했는가?
- [ ] API 호출 실패가 화면에 표시되는가?
- [ ] node --test가 모두 통과했는가?
- [ ] 불필요한 코드 변경이 없는가?
- [ ] API 변경 시 Backend 배포 순서를 확인했는가?
