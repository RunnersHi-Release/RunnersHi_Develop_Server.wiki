# 🙋‍♂ 유저 🙋‍♀

기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[UUID 체크인](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/UUID-%EC%B2%B4%ED%81%AC%EC%9D%B8)| 스플래시 | /user/signUUID| POST

# 👉 매칭 👈

기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[매칭 시작](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%A7%A4%EC%B9%AD-%EC%9A%94%EC%B2%AD)| 매칭 대기 | /running/start | POST
[상대 러너 찾기](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EC%83%81%EB%8C%80%EB%B0%A9-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)| 러닝 대기 | /running/find | GET
[매칭 중단](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%9F%AC%EB%8B%9D-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)| 러닝 | /running/stopMatching | DELETE
[매칭 확인](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%A7%A4%EC%B9%AD-%EC%9A%94%EC%B2%AD)| 러닝 | /running/confirm | POST

# 🏃‍♂ 러닝 🏃‍♀

기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[매칭 시작](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%A7%A4%EC%B9%AD-%EC%9A%94%EC%B2%AD)| 매칭 대기 | /running/start | POST
[상대 러너 찾기](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EC%83%81%EB%8C%80%EB%B0%A9-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)| 러닝 대기 | /running/find | GET
[매칭 중단](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%9F%AC%EB%8B%9D-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8)| 러닝 | /running/stopMatching | DELETE
[매칭 확인](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%A7%A4%EC%B9%AD-%EC%9A%94%EC%B2%AD)| 러닝 | /running/confirm | POST

# 📝 기록
기능  | 뷰 | URL | method
---------------- | ------------- | ------------- | ------------- 
[모든 기록 조회](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%AA%A8%EB%93%A0-%EA%B8%B0%EB%A1%9D-%EC%A1%B0%ED%9A%8C)| 모든 기록 조회 | /record/all | GET
[러닝기록 상세보기](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%9F%AC%EB%8B%9D%EA%B8%B0%EB%A1%9D-%EC%83%81%EC%84%B8%EB%B3%B4%EA%B8%B0)| 러닝기록 상세보기 | /record/detail/:run_idx/:game_idx | GET


# 🥇 랭킹
기능  | 뷰 | URL | method
------------- | ------------- | ------------- | ------------- 
[이달의 러너 조회](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EC%9D%B4%EB%8B%AC%EC%9D%98-%EB%9F%AC%EB%84%88)| 유저 랭킹 | /ranking/runners| GET
[졌.잘.싸 조회](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EC%A1%8C.%EC%9E%98.%EC%8B%B8-%EC%A1%B0%ED%9A%8C)| 유저 랭킹 | /ranking/losers | GET
[명예의 전당 조회](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%AA%85%EC%98%88%EC%9D%98-%EC%A0%84%EB%8B%B9)| 유저 랭킹 | /ranking/winners | GET
[랭킹에 오른 러너 조회](https://github.com/RunnersHi-Release/RunnersHi_Develop_Server/wiki/%EB%9E%AD%ED%82%B9%EC%97%90-%EC%98%A4%EB%A5%B8-%EB%9F%AC%EB%84%88-%EC%A1%B0%ED%9A%8C)| 랭킹 러너 detail 조회 | /ranking/detail/:user_idx | GET



# ❌ [Error Message](https://github.com/RunnersHi/RunnersHi_Server/wiki/Error-Message)


