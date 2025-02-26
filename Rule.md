# Commit
1. 제목과 본문을 빈 행으로 구분
2. 제목은 50글자 이내
3. 제목의 첫글자는 대문자
4. 제목의 끝에는 마침표를 넣지 않는다
5. 제목은 명령문으로 사용하며 과거형을 사용하지 않는다
6. 본문의 각 행은 72글자 내로 제한한다
7. 어떻게 보다는 무엇과 왜를 설명한다

**커밋 메시지 구조**
```
// Header, Body, Footer는 빈 행으로 구분한다.
타입(스코프): 주제(제목) // Header(헤더)

본문 // Body(바디)

바닥글 // Footer
```

헤더는 필수이며 스코프는 생략 가능하다.
|타입 이름|내용|
|---|---|
|feat|새로운 기능|
|fix|버그 수정|
|build|빌드 관련 파일 수정 / 모듈 설치 또는 삭제|
|chore|자잘한 수정|
|ci|ci관련 설졍 수정|
|docs|문서 수정|
|style|코드 스타일 혹은 포맷 등에 관한|
|refactor|코드 리팩토링|
|test|test 코드 관련|
|perf|성능 개선에 대한 커밋|

Body는 Header에서 표현할 수 없는 상세한 내용, 필요 없다면 생략 가능

Footer는 이슈 참조 Issues #1234와 같이 작성

참고 : https://velog.io/@chojs28/Git-%EC%BB%A4%EB%B0%8B-%EB%A9%94%EC%8B%9C%EC%A7%80-%EA%B7%9C%EC%B9%99


# Branch
1. main
- 운영 및 유저 배포

2. develop
- 다음 버전 준비

3. feature
- 다음 버전 준비할 기능
- 기능 완성시 develop으로 머지
- 이름 : feature/기능명

4. release
- 버전 출시 전 테스트 및 QA
- 완성 시 develop, main에 머지

5. hotfix
- 메인에서 버그 발생시 수정
- 완료시 develop, main에 머지