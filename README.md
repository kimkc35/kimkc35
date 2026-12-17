[![kimkc35의 작업 노트](./cover.png)](https://kimkc35.github.io/)

## 처음 만든 앱은 철권 기술표예요.

첫 앱에 달린 리뷰, 회원가입을 끝내지 못한 사용자, 우클릭을 짧게 누른 순간. 제가 개발하면서 생각을 바꾸게 된 세 가지 이야기입니다.

[**그림과 함께 작업 노트 보기 ↗**](https://kimkc35.github.io/)

### 01　[TK8 FRAMEDATA](https://github.com/kimkc35/TK8-FRAMEDATA)　·　첫 앱

철권 8 기술을 Map으로 관리하다가 기술 하나를 `MoveInfo` 객체로 묶으면서 캡슐화를 배웠습니다. TXT로 저장하던 데이터는 직접 만든 Extractor로 추출해 JSON에 담았습니다.

검색이 불편해졌다는 리뷰를 보고 확인해 보니 양손을 뜻하는 `AP` 검색이 빠져 있었습니다. 한영 표기를 통일하는 데 집중했던 제가 이제는 기존 사용자가 익숙한 `6AP`로도 같은 기술을 찾을 수 있는지 확인합니다.

[Google Play](https://play.google.com/store/apps/details?id=com.tk8.framedata)　·　[Dart 로딩 예제](https://github.com/kimkc35/TK8-FRAMEDATA/blob/main/example.dart)　·　[커맨드 검색 체험](https://kimkc35.github.io/#tk8)

### 02　[모여락](https://github.com/kimkc35/Moyeorock-Frontend)　·　팀 프로젝트, 프론트엔드

프론트 세 명이 함께 시작할 수 있도록 기본 화면을 올리고 페이지별로 브랜치를 나눴습니다. 일정과 모집 게시판, 카카오 로그인과 온보딩을 작업했고 제가 작성한 PR 20건이 병합됐습니다.

모임 안팎에 같은 팀 생성 버튼이 생긴 게 고민의 시작이었습니다. 모임에 속하지 않은 팀도 있고, 한 사람이 모임장과 팀장을 겸하기도 합니다. 그래서 백엔드와 신청 목록을 맞출 때는 **같은 사람이 모임장일 때와 팀장일 때 각각 어떤 신청을 봐야 하는지**까지 구체적으로 짚는 법을 배웠습니다.

[TypeScript 조회 예제](https://github.com/kimkc35/Moyeorock-Frontend/blob/main/example.ts)　·　[역할 전환 체험](https://kimkc35.github.io/#moyeorock)

### 03　[TRASHRIOT](https://github.com/kimkc35/TRASHRIOT)　·　Unity 게임 프로그래밍 참여

친구의 졸업작품에 프로그래밍으로 참여했습니다. 쓰레기가 떠서 수거가 답답하다는 증상을 설명하다가, 우클릭을 짧게 눌렀다 떼는 순간으로 조건을 좁혔습니다. 엔딩 문제에서는 첫 경기와 재경기, 호스트와 참가자를 구분해 재현을 요청했습니다. 코드에서 원인을 추측한 단계와 실제 플레이에서 확인한 단계를 구분하게 됐습니다.

[C# 상태 전이 예제](https://github.com/kimkc35/TRASHRIOT/blob/main/EndingExample.cs)　·　[엔딩 순서 체험](https://kimkc35.github.io/#trashriot)

---

공개 예제는 실제 개발 과정에서 다룬 문제를 가상 데이터로 재구성했습니다. 구현과 테스트, 삽화 제작에 AI 도구를 활용했습니다.
