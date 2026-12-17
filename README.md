[![kimkc35의 작업 노트](./cover.png)](https://kimkc35.github.io/)

## 처음 만든 앱은 철권 기술표예요.

기술 하나를 어떤 클래스에 담을지 고민하던 첫 앱에 어느 날 해외 사용자의 제보가 왔습니다. 영어로 설정하면 앱을 열 수 없다는 이야기였어요.

[**작업 노트에서 세 프로젝트 직접 체험하기 ↗**](https://kimkc35.github.io/)

### 01　[TK8 FRAMEDATA](https://github.com/kimkc35/TK8-FRAMEDATA)　·　첫 앱

캐릭터마다 Map에 담던 기술을 하나씩 `MoveInfo` 객체로 만들며 클래스와 캡슐화를 배웠습니다. TXT로 시작한 기술표는 직접 만든 추출기로 JSON에 저장하고 앱 시작과 언어 전환 때 읽도록 했습니다.

영문판에서 문제가 된 기술 8개는 파일에 다 있었습니다. **여덟 개 모두 엉뚱한 분류에 들어가 있었습니다.** 그때부터 파일이 제대로 열리는지, 원하는 기술을 제자리에서 찾을 수 있는지 따로 살펴봅니다.

[Google Play](https://play.google.com/store/apps/details?id=com.tk8.framedata)　·　[Dart 로더](https://github.com/kimkc35/TK8-FRAMEDATA/blob/main/example.dart)　·　[분류 오류 체험](https://kimkc35.github.io/#tk8)

### 02　[모여락](https://github.com/kimkc35/Moyeorock-Frontend)　·　팀 프로젝트, 프론트엔드

프론트 세 명이 함께 작업할 기본 화면을 올리고 페이지별로 브랜치를 나눴습니다. 일정과 모집 게시판, 카카오 로그인과 온보딩 등을 맡았고 제가 작성한 PR 20건이 병합됐습니다.

**프로필을 쓰다 앱을 닫은 사람은 가입한 걸까요?** 계정은 생겼는데 로그인도 재가입도 막힌 사례가 있었어요. 백엔드와 이야기할 때 서버에 남은 정보와 사용자가 다시 보게 될 화면을 함께 짚어야 한다는 걸 배웠습니다.

[TypeScript 조회 예제](https://github.com/kimkc35/Moyeorock-Frontend/blob/main/example.ts)　·　[복귀 경로 비교](https://kimkc35.github.io/#moyeorock)

### 03　[TRASHRIOT](https://github.com/kimkc35/TRASHRIOT)　·　Unity 게임 프로그래밍 참여

친구의 졸업작품에 참여했습니다. 쓰레기가 잠깐 떠오르는 현상을 두고 처음엔 수거가 답답하다고 설명했어요. 첫 수정안을 보고 빠진 조건을 찾았습니다. **우클릭을 누르자마자 뗄 때**였어요.

이후 멀티플레이 엔딩을 검증할 때는 첫 경기와 재경기를 나누고 호스트가 나간 뒤 참가자 화면에 무엇이 남는지까지 확인하도록 했습니다.

[C# 상태 전이 예제](https://github.com/kimkc35/TRASHRIOT/blob/main/EndingExample.cs)　·　[두 경기 비교](https://kimkc35.github.io/#trashriot)

---

공개 예제는 개발 중 겪은 문제를 가상 데이터로 재구성했습니다. 구현과 테스트, 삽화 제작에 AI 도구를 활용했습니다.
