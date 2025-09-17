# Git-Commit-Rule
## GitWorkFlow
- local 환경에 repo 복제 
> ```git clone (gitAddress)```
- IDE에서 repo 사용중 또는 clone을 한 경우 최신상태 불러오기
> ```git pull organ dev```
- 브랜치 생성
> ```git checkout -b <브랜치이름>```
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
- 자세한 commit style은 다음 영상을 따른다-> https://youtu.be/tkkbYCajCjM?si=FdHt1vNOS0yDyn5Q