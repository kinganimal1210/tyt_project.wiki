# Git-Commit-Rule
## GitWorkFlow
- local 환경에 repo 복제 
> ```git clone (gitAddress)```
- IDE에서 repo 사용중 또는 clone을 한 경우 최신상태 불러오기
> ```git pull organ dev```
- 브랜치 생성
> ```git checkout -b <브랜치이름>```
- 브랜치 이동
> ```git checkout <브랜치이름>``` <br>
> ```git branch -r``` : 원격저장소 (깃허브) 브랜치 상태 확인 <br>
> ```git branch -a``` : 로컬저장소 (내 컴퓨터) 브랜치 상태 확인
- 파일상태 확인
> ```git status```
- staging area에 파일 올리기
> ```git add . or <파일명>```
- commit
> ```git commit -m "message"```
- 브랜치 이동
> ```git checkout <브랜치이름>```
- 브랜치의 내용을 repo에 반영. add->commit->push
> ```git push organ <브랜치이름>```

## Commit-Rule
- 다른 사람 코드는 임의 수정 절대 금지-> 간단한 오타가 아니면 띄어쓰기도 수정 금지
- 상대방 코드에서 이해안되는점음 issue에 제기
- Conventional Commits를 따르며 자세한 commit style은 다음 영상을 따른다-> https://youtu.be/tkkbYCajCjM?si=FdHt1vNOS0yDyn5Q
- 타입(type) 예시\
> feat: 새로운 기능 추가 (예: 프로필 생성 API 추가)\
> fix: 버그 수정 (예: 채팅 알림 안 뜨는 문제 해결)\
> docs: 문서 변경 (README, 주석 등)\
> style: 코드 스타일 변경 (포맷팅, 세미콜론 추가 등)\
> refactor: 리팩토링 (동작 변화 없는 코드 개선)\
> test: 테스트 코드 추가/수정\
> chore: 빌드/패키지 관련 변경

> <타입>(선택범위): <간단한 설명>\
> ```feat(profile): add skill tags to profile model```