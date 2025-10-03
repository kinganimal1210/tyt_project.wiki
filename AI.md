오늘 할거는 AI기능 어떻게 구현할건지 생각해보기

-일단 내 생각 : 초반에는 사용자의 데이터가 아예 없다. 그래서 사용자가 프로필을 작성한 걸 토대로 추천과 매칭을 시켜줘야한다. 그리고 나서 이제 사용자들이 채팅을 통해 매칭을 성공했다면 성공한 사용자들의 feature를 추출해야한다. 그걸 AI에게 학습을 시켜서 매칭 점수?를 만든다. 이제 이 점수를 사용자들에게 보여주면 될거같다. 

-그럼 어떻게 어떻게해서 매칭 점수가 나왔다고 치자. 그럼 그걸 웹에 어떻게 띄우지?

1. 백엔드에서 알고리즘을 통해 매칭 점수 계산
2. API 엔드포인트 설계
3. 프론트엔드에서 시각화

뭐 일단 이렇게라고 한다.

그럼 이제 어떤 매칭 알고리즘을 써야할까?

처음에 웹을 만들면 사용자의 데이터가 없다. 그래서 사용자의 프로필 정보를 토대로 추천을 해줘야한다.

DB에 저장된 스킬, 성향 등의 데이터를 불러와서 벡터화하고 유사도를 계산한다.

DB에서 데이터 불러오기 

예를 들어 Python (백엔드에서 Node.js + Prisma 또는 Python + SQLAlchemy)로 불러올 수 있다.

예시 코드 

예: Python + SQLAlchemy

from sqlalchemy import create_engine, text

engine = create_engine("mysql+pymysql://user:password@localhost:3306/dbname")

유저와 스킬 가져오기

with engine.connect() as conn:
result = conn.execute(text("""
SELECT [[u.id](http://u.id/)](http://u.id/), [[u.name](http://u.name/)](http://u.name/), GROUP_CONCAT([[s.name](http://s.name/)](http://s.name/)) as skills
FROM users u
JOIN user_skills us ON [[u.id](http://u.id/)](http://u.id/) = us.user_id
JOIN skills s ON us.skill_id = [[s.id](http://s.id/)](http://s.id/)
GROUP BY [[u.id](http://u.id/)](http://u.id/)
"""))
users = [dict(row) for row in result]

→ 이렇게 하면?

[
{"id": 1, "name": "Kim", "skills": "Python,AI"},
{"id": 2, "name": "Lee", "skills": "Web,React"}
]

이렇게 추출이 된다고한다.(예시코드가 Python+SQLAIchemy인데 나중에 Node.js+Prisma도 찾아보기)

-찾아봄.

데이터를 가져왔다면 이제 벡터화를 한다.

모든 스킬들을 하나의 사전처럼 만든다음 원-핫-벡터로 표현하기

예시코드

from sklearn.feature_extraction.text import CountVectorizer
import numpy as np

모든 유저의 스킬 텍스트 준비

skill_corpus = [user["skills"] for user in users]

vectorizer = CountVectorizer(tokenizer=lambda x: x.split(","))
X = vectorizer.fit_transform(skill_corpus).toarray()

print(vectorizer.get_feature_names_out())  # ['ai', 'python', 'react', 'web']
print(X)

[[1,1,0,0], # Kim (Python, AI)

[0,0,1,1]] # Lee (Web, React)

그리고 나서 코사인 유사도를 계산한다.

예시 코드 

from sklearn.metrics.pairwise import cosine_similarity

sim_matrix = cosine_similarity(X)

print(sim_matrix)

[[1. , 0. ],

[0. , 1. ]]

sim_matrix[0][1]은 Kim과 Lee의 스킬 유사도

이제 특정 사용자를 기준으로 다른 사용자들의 유사도를 API로 반환하면 된다.

예시 코드 

def get_matches(user_index, top_n=5):
scores = sim_matrix[user_index]
ranked = np.argsort(scores)[::-1]  # 높은 점수순
return [(users[i]["name"], scores[i]) for i in ranked if i != user_index][:top_n]

print(get_matches(0))

[('Lee', 0.0)]

하다가 궁금해진게 처음에야 사용자 수가 별로 없어서 괜찮을지 몰라도 나중에 사용자가 ㅈㄴ 많아지면 어떡하지?

유저가 적을 때는(수십~수백명) 그냥 모든 유저쌍을 코사인 유사도로 계산한다고 한다.(O(N^2))

근데 수천 명 이상으로 사용자가 수가 많아지면 모든 사용자를 다 계산하는게 아니라 특정 사용자 A를 기준으로 근접 이웃 검색을 한다고 한다.

근접 이웃 검색 라이브러리(Faiss, Annoy, HNSW, Milvus 등)을 사용하면 사용자 A vs 1999명의 유사도 점수 계산 ← 이게 아니라 A vs 전체에서 TOP-N명만 빠르게 추출이 된다고 한다.

결론

사용자 A가 “추천 받기” 버튼을 누르면

DB에서 A의 벡터를 가져온다.

벡터 검색 엔진(Faiss 등)에 물어본다.

상위 TOP-N 유사도 높은 사용자를 반환해준다.

또 하다가 궁금해진게 처음 코사인 유사도를 구할 때 스킬이 겹쳐야 좋은건가? 안겹쳐야 서로 상호보완적이라 좋은건가? 이 고민이 든다.

-하이브리드하게 접근을 해야할수도 

자카드 거리→스킬이 겹치지 않을수록 점수를 높게 준다.

-1 - (겹치는 스킬 수 / 전체 스킬 수)

최종 점수 = α * (코사인 유사도) + β * (1 - 자카드 유사도)
α = 공통점 비중, β = 차이점 비중 ex)  α = 0.7, β = 0.3

이 α와  β는 실험하면서 얼마로 조정할지 생각해봐야할듯

아니면 그냥 간단하게 겹치면 점수를 높게 쳐주던지 해야할듯

자 이제 사용자가 좀 들어와서 데이터가 쌓이면 어떻게 해야할까?

채팅 로그를 수집한다. Socket.IO→DB로 데이터 전송

각 사용자들의 스킬을 벡터화한다.

추천을 요청한 사용자 A의 스킬 벡터가 비슷한 사용자 그룹을 찾는다.(일단 유사도가 높은 걸로 치자)

비슷한 사용자 그룹이 누구에게 채팅을 했는지 카운트한다. 

추천 리스트를 만들어서 보내준다.

예시 쿼리(Node.js+Prisma)

// 1) A와 비슷한 사용자 찾기 (예시: 단순히 같은 스킬 태그가 일정 개수 이상 겹치는 사람)
const similarUsers = await prisma.user.findMany({
where: {
skills: {
hasSome: userA.skills // 겹치는 스킬이 하나라도 있는 사용자
},
id: { not: [userA.id](http://usera.id/) }
},
select: { id: true }
});

// 2) 그 similarUsers가 채팅을 시작한 기록 가져오기
const chatLogs = await prisma.chatSession.findMany({
where: {
initiatorId: { in: similarUsers.map(u => [[u.id](http://u.id/)](http://u.id/)) }
},
select: { receiverId: true }
});

// 3) receiverId 별로 집계 (몇 번 추천 후보로 등장했는지)
const counts = {};
chatLogs.forEach(log => {
counts[log.receiverId] = (counts[log.receiverId] || 0) + 1;
});

// 4) 정렬된 추천 리스트
const sortedRecommendations = Object.entries(counts)
.sort((a, b) => b[1] - a[1]) // 횟수 기준 내림차순
.map(([receiverId, count]) => ({ receiverId, score: count }));

프론트에서 예시

A 사용자님과 비슷한 스킬을 가진 사용자분들은
다음 사람들에게 주로 채팅을 시작했어요!

1. User C (추천 횟수 5회)
2. User E (추천 횟수 3회)