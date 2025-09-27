#DB 구조
1. 사용자 (users)
> id(PK), name, email, passworld(SSO 연동 토큰), department(학과), year(학년), createAt, updateAt <br>
2. 프로필 (profiles)
> id(PK), userID, title(프로필 소개글 제목), description(내용), skills(JSON 배열로 구현), interests(JSON 배열로 구현, 관심분야), available(가용시간, 요일/시간대), personality(MTBI, 협업스타일), experience(프로젝트 경험), contact(전화번호, 카톡, 이메일 등) <br>
> 객체로 만들어서 뽑아쓰려면 JSON 배열로 구현 <br>
3. 피드 (posts)
> id(PK), authorID, title2(피드 제목), description2, category(교과/공모전/동아리), requiredSkills(JSON 배열), positions(JSON 배열 : ["frontend", backend", "designer" 등], status(모집중/마감), createAT, updateAT, views(조회수) <br>
4. 채팅 (chats)
> 1. chats <br>
> - id(PK), createAT <br>
> 2. chat_participants(채팅 참여자) <br>
> - id(PK), chatID, senderId, content, createAT <br>
> 3. messages <br>
> - id(PK), chatID, senderID, content, createAT <br>
5. match_log
> - id(PK), userID(FK), senderID(FK), content, createAT <br>
6. ai_recommand
> - id(PK), userID(FK), recommandedSkills(추천 스킬), recommandedProfiles(추천 프로필), createAt <br>