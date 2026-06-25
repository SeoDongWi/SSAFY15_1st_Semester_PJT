# 🏋️‍♂️ HealthFit

> **AI 기반 개인 맞춤 식단·운동 추천 건강관리 플랫폼**

<br />

<p align="center">
  <img src="./pictures/mainpage.png" alt="HealthFit 메인 이미지" width="800" />
</p>

<br />

## 📌 프로젝트 소개

**HealthFit**은 사용자의 신체 정보, 운동 목표, 활동량, 식단 기록, 운동 기록을 기반으로 개인에게 적합한 식단과 운동 루틴을 추천하는 **AI 기반 건강 관리 플랫폼**입니다.

사용자는 마이프로필에 자신의 신체 정보와 목표를 입력하고, 서비스는 이를 바탕으로 하루 권장 칼로리와 탄수화물·단백질·지방 권장 비율을 계산합니다. 이후 음식 데이터와 운동 데이터를 활용하여 개인 맞춤형 식단과 운동 루틴을 추천합니다.

또한 사용자는 추천받은 식단과 운동 루틴을 저장하고, 커뮤니티를 통해 다른 사용자와 식단, 운동 루틴, 운동 기록을 공유할 수 있습니다.


**[설계파트 Notion 바로가기]**

| 구분    | 문서명            | 링크                                                                                      |
| ----- | -------------- | --------------------------------------------------------------------------------------- |
| 프로젝트  | 프로젝트 개요        | [바로가기](https://app.notion.com/p/SSAFY-15-AI-34f4c55c75b880f98bbcee5c8342e4cd)           |
| 일정 관리 | 간트차트 & WBS     | [바로가기](https://app.notion.com/p/WBS-Gantt-Chart-35a4c55c75b880b8b973ff56392c3b6a)       |
| 데이터   | 데이터 탐색         | [바로가기](https://app.notion.com/p/35a4c55c75b880e1addfe6e620fe87e8?pvs=12)                |
| 데이터   | 운동 데이터 구축      | [바로가기](https://app.notion.com/p/3814c55c75b880aea1b2ee7b8b07cc67)                       |
| 데이터   | 음식 데이터 구축      | [바로가기](https://app.notion.com/p/3814c55c75b880558d04da3a62059d39)                       |
| DB 설계 | ERD            | [바로가기](https://dbdiagram.io/d/6a2f9ec19340ecc065990c33)                                 |
| 화면 설계 | 화면설계           | [바로가기](https://app.notion.com/p/35a4c55c75b880c0b066ecd5947f10a4?pvs=12)                |
| 화면 설계 | UCD            | [바로가기](https://app.notion.com/p/User-Case-Diagram-UCD-3804c55c75b880ee869ec5b7d8982da4) |
| 화면 설계 | WireFrame      | [바로가기](https://app.notion.com/p/Wire-Frame-3804c55c75b880f78ee0efb8294d32e7)            |
| 협업    | Git Convention | [바로가기](https://app.notion.com/p/Git-Convention-3824c55c75b8803c8a24ed8960ac882f)        |
| API   | API 명세서        | [바로가기](https://app.notion.com/p/API_-3884c55c75b88160930dd5ea8572b580?pvs=12)           |


**[세부코드 바로가기]**
| 구분 | Repository |
| --- | --- |
| Frontend | [바로가기](https://github.com/SeoDongWi/healthfit-frontend) |
| Backend | [바로가기](https://github.com/SeoDongWi/healthfit-backend) |

**[시연영상 바로가기]**
| 구분 | Repository |
| --- | --- |
| YOUTUBE | [바로가기](https://youtu.be/SmkAQmLdLe4) |
<br />

---

## 📚 목차

* [A. 팀원 정보 및 업무 분담 내역](#a-팀원-정보-및-업무-분담-내역)
* [B. 목표 서비스 및 실제 구현 정도](#b-목표-서비스-및-실제-구현-정도)
* [C. 데이터베이스 모델링 ERD](#c-데이터베이스-모델링-erd)
* [D. 추천 알고리즘에 대한 기술적 설명](#d-추천-알고리즘에-대한-기술적-설명)
* [E. 핵심 기능에 대한 설명](#e-핵심-기능에-대한-설명)
* [F. 생성형 AI를 활용한 부분](#f-생성형-ai를-활용한-부분)
* [G. 서비스 URL](#g-서비스-url)
* [H. 기타 포함 내용](#h-기타-포함-내용)

<br />

---

# A. 팀원 정보 및 업무 분담 내역

| 이름 | 주요 역할 | 담당 업무 |
| --- | --- | --- |
| 서동위(PM) | Frontend / UI / 기능 연동 | Vue 3 기반 화면 구현, Pinia 상태 관리, Vue Router 설정, Axios API 연동, 식단·운동·커뮤니티 화면 구성, Chart.js 기반 시각화 구현, 발표자료 제작 및 발표 |
| 장대산 | Backend / AI / 데이터 설계 | Django REST Framework 기반 백엔드 구현, JWT 인증 처리, 식단·운동·AI 관련 API 구현, 음식/운동 데이터 정제 및 DB 반영 |
| 공통 | 기획 / 테스트 / 문서화 | API 명세 작성, Notion 정리, ERD 설계, 요구사항 분석, 화면 설계, 사용자 흐름도 작성, 기능 테스트, 오류 수정, 유지보수, README 작성 |

## 협업 방식

- Notion을 활용하여 요구사항, 화면 설계, API 명세, 작업 진행 상황을 정리하였다.
- Git과 GitHub를 활용하여 프론트엔드와 백엔드 코드를 관리하였다.
- 기능 단위로 역할을 나누되, API 연동 과정에서는 프론트엔드와 백엔드가 함께 테스트하며 수정하였다.
- 프로젝트 후반부에는 실제 구현 결과를 기준으로 ERD와 API 명세를 다시 정리하여 문서와 코드의 차이를 줄였다.
- 협업 과정에서 Git Convention을 활용해 소통 오류를 줄였다.
- [Notion Convention](https://app.notion.com/p/Git-Convention-3824c55c75b8803c8a24ed8960ac882f)
<br />

---

# B. 목표 서비스 및 실제 구현 정도

## 🎯 목표 서비스

본 프로젝트의 목표는 단순한 음식 검색 또는 운동 목록 제공이 아니라, 사용자의 목표 달성을 돕는 **개인 맞춤형 건강 관리 서비스**를 구현하는 것입니다.

주요 목표는 다음과 같습니다.

1. 사용자의 신체 정보와 목표를 기반으로 하루 권장 칼로리와 영양 비율을 계산한다.
2. 음식 데이터베이스를 활용하여 목표 칼로리와 탄단지 비율에 맞는 식단을 추천한다.
3. 사용자의 운동 경험과 목표를 기반으로 적절한 운동 루틴을 추천한다.
4. 사용자가 기록한 하루 식단을 분석하여 점수와 피드백을 제공한다.
5. 사용자가 자신의 식단과 운동 루틴을 저장하고 커뮤니티에 공유할 수 있도록 한다.

<br />

<details>
<summary><strong>✅ 실제 구현 기능 보기</strong></summary>

<br />

| 구분    | 기능          | 구현 여부 | 설명                                   |
| ----- | ----------- | ----- | ------------------------------------ |
| 회원    | 회원가입        | ✅ 완료  | 아이디, 이메일, 비밀번호 기반 회원가입               |
| 회원    | 로그인         | ✅ 완료  | JWT 기반 로그인                           |
| 회원    | 로그아웃        | ✅ 완료  | 로그인 사용자 로그아웃 처리                      |
| 프로필   | 마이프로필 저장/수정 | ✅ 완료  | 성별, 나이, 키, 몸무게, 활동량, 운동 목표, 운동 경험 저장 |
| 식단    | 권장 칼로리 계산   | ✅ 완료  | 프로필 정보를 기반으로 하루 권장 칼로리와 탄단지 권장량 계산   |
| 식단    | 음식 검색       | ✅ 완료  | 음식명 기준 검색 및 영양 정보 조회                 |
| 식단    | 사용자 음식 추가   | ✅ 완료  | 사용자가 직접 음식명과 영양성분 등록                 |
| 식단    | 식단 기록       | ✅ 완료  | 아침, 점심, 저녁, 간식 단위로 날짜별 식단 기록         |
| 식단    | 저장 식단       | ✅ 완료  | 추천받은 식단 또는 직접 구성한 식단 저장              |
| AI    | AI 식단 추천    | ✅ 완료  | 프로필, 목표 칼로리, 탄단지 비율 기반 식단 추천         |
| AI    | 오늘의 식단 평가   | ✅ 완료  | 하루 식단을 분석하여 점수와 피드백 제공               |
| AI    | AI 운동 추천    | ✅ 완료  | 운동 목표, 운동 경험, 가능 시간 기반 루틴 추천         |
| AI    | AI 질문 응답    | ✅ 완료  | 식단, 운동, 영양 관련 질문에 대한 AI 답변           |
| 운동    | 운동 목록 조회    | ✅ 완료  | 운동 데이터 목록 조회                         |
| 운동    | 운동 상세 조회    | ✅ 완료  | 운동 부위, 장비, 자극 근육, 수행 방법, GIF 확인      |
| 운동    | 운동 루틴 생성    | ✅ 완료  | 추천받은 운동 또는 직접 선택한 운동으로 루틴 생성         |
| 운동    | 운동 기록 저장    | ✅ 완료  | 수행 운동, 시간, 세트 수, 반복 횟수, 메모 저장        |
| 진행 현황 | 진행 현황 조회    | ✅ 완료  | 체중, 섭취 칼로리, 식단 점수, 운동 횟수 확인          |
| 커뮤니티  | 게시글 작성/조회   | ✅ 완료  | 식단, 운동 루틴, 운동 기록 공유                  |
| 커뮤니티  | 댓글          | ✅ 완료  | 게시글에 댓글 작성, 수정, 삭제                   |
| 커뮤니티  | 좋아요         | ✅ 완료  | 게시글 좋아요 및 취소                         |
| 시연 | 로컬 시연 환경 | ✅ 완료 | Frontend와 Backend 서버를 로컬에서 실행하여 시연 |


</details>

<br />

---

# C. 데이터베이스 모델링 ERD

본 프로젝트는 사용자, 프로필, 식단, 운동, AI 추천, 진행 현황, 커뮤니티 기능을 중심으로 데이터베이스를 설계했습니다.

<br />

<p align="center">
  <img src="./pictures/ERD.png" alt="HealthFit ERD" width="900" />

</p>

<br />

<details>
<summary><strong>📌 주요 테이블 설명 보기</strong></summary>

<br />

| 분류 | 주요 테이블 | 설명 |
| --- | --- | --- |
| 회원 | `accounts_user` | 사용자 계정 정보와 Django 기본 인증 필드 저장 |
| 프로필 | `accounts_profile` | 성별, 나이, 키, 몸무게, 체형, 활동량, 운동 목표, 운동 경험 저장 |
| 신체 기록 | `accounts_bodyrecord` | 날짜별 체중, 체지방률, 골격근량 기록 저장 |
| 음식 | `diets_food`, `diets_foodsnapshot` | 기본/사용자 음식 데이터와 AI 자유 추천 음식 스냅샷 저장 |
| 식단 기록 | `diets_meal`, `diets_mealitem` | 날짜와 식사 단위의 섭취 음식, 섭취량, 총 영양성분 저장 |
| 저장 식단 | `diets_savedmeal`, `diets_savedmealitem` | 사용자가 직접 구성하거나 추천받은 단일 저장 식단 저장 |
| AI 저장 식단 계획 | `diets_savedmealplan`, `diets_savedmealplanmeal`, `diets_savedmealplanitem` | AI가 추천한 하루 식단 계획과 식사별 음식 항목 저장 |
| 식단 평가 | `ai_services_dietfeedback` | AI가 분석한 날짜별 식단 점수, 요약, 장점, 개선점, 추천 내용 저장 |
| 운동 | `workouts_exercise` | 운동명, GIF URL, 운동 부위, 장비, 주요/보조 타깃 근육, 수행 방법 저장 |
| 운동 루틴 | `workouts_workoutroutine`, `workouts_routineitem` | 사용자별 운동 루틴과 운동 순서, 세트 수, 반복 횟수, 중량, 휴식 시간 저장 |
| 운동 기록 | `workouts_workoutlog`, `workouts_workoutlogset` | 실제 수행한 운동 기록과 세트별 중량, 반복 횟수, 수행 시간, RPE 저장 |
| AI | `ai_services_airecommendation`, `ai_services_aichat` | AI 식단/운동 추천 결과와 AI 질문 응답 기록 저장 |
| 커뮤니티 | `community_post`, `community_comment`, `community_like`, `community_sharedpostsave` | 게시글, 댓글, 좋아요, 공유 게시글 저장 기록 관리 |

</details>

<br />


---

# D. 추천 알고리즘에 대한 기술적 설명

HealthFit의 추천 기능은 사용자의 프로필, 목표, 식단 기록, 운동 조건을 기반으로 동작합니다.
식단 추천은 권장 칼로리와 탄단지 비율을 기준으로 구성하고, 운동 추천은 운동 목표와 경험 수준을 기준으로 루틴을 구성합니다.

<br />

<details>
<summary><strong>🍱 AI 식단 추천 흐름</strong></summary>

<br />

AI 식단 추천은 사용자의 신체 정보와 운동 목표를 바탕으로 하루 권장 칼로리와 탄수화물·단백질·지방 권장량을 계산한 뒤, 음식 데이터와 사용자 선호 조건을 반영하여 식단을 추천합니다.

```txt
프로필 정보 조회
        ↓
권장 칼로리 및 탄단지 비율 계산
        ↓
음식 데이터 조회
        ↓
사용자 목표와 선호 조건 반영
        ↓
AI 식단 추천 결과 생성
        ↓
JSON 구조로 저장
        ↓
저장 식단으로 재사용
```

추천 결과에는 식사별 음식 구성, 섭취량, 총 칼로리, 탄수화물, 단백질, 지방, 추천 이유가 포함됩니다.

</details>

<br />

<details>
<summary><strong>🏃 AI 운동 추천 흐름</strong></summary>

<br />

AI 운동 추천은 사용자의 운동 목표, 운동 경험, 체형, 운동 가능 시간, 주간 운동 빈도를 기준으로 수행 가능한 운동 루틴을 추천합니다.

```txt
프로필 정보 조회
        ↓
운동 목표와 경험 수준 확인
        ↓
운동 데이터 조회
        ↓
사용자 조건에 맞는 루틴 구성
        ↓
AI 운동 추천 결과 생성
        ↓
운동 루틴으로 저장
```

추천 결과에는 운동 순서, 세트 수, 반복 횟수, 운동 시간, 추천 이유가 포함됩니다.

</details>

<br />

<details>
<summary><strong>📊 오늘의 식단 평가 흐름</strong></summary>

<br />

오늘의 식단 평가는 사용자가 기록한 하루 식단의 총 섭취 칼로리와 탄단지 비율을 계산하고, 권장 섭취량과 비교하여 점수와 피드백을 제공합니다.

```txt
날짜별 식단 기록 조회
        ↓
음식별 영양성분 합산
        ↓
권장 칼로리 및 탄단지 비율과 비교
        ↓
AI 피드백 생성
        ↓
식단 점수와 개선 방향 저장
```

이를 통해 사용자는 자신의 식단이 목표에 적절한지 확인하고, 다음 식사에서 보완할 방향을 확인할 수 있습니다.

</details>

<br />

---

# E. 핵심 기능에 대한 설명

## 🖥️ 실행 화면 요약

> 모든 실행 화면 이미지는 `./pictures/` 경로에 저장합니다.

<br />

<details>
<summary><strong>1. 회원가입 및 로그인</strong></summary>

<br />

사용자는 아이디, 이메일, 비밀번호를 입력하여 회원가입할 수 있으며, 로그인 후 JWT 기반 인증을 통해 개인 기능을 사용할 수 있습니다.

<p align="center">
  <img src="./pictures/signup.png" alt="회원가입 화면" width="700" />
</p>

<p align="center">
  <img src="./pictures/login.png" alt="로그인 화면" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>2. 마이프로필</strong></summary>

<br />

마이프로필에서는 성별, 나이, 키, 몸무게, 체형, 활동량, 운동 목표, 운동 경험을 입력하고 수정할 수 있습니다.
이 정보는 권장 칼로리 계산, AI 식단 추천, AI 운동 추천의 기준 데이터로 활용됩니다.

<p align="center">
  <img src="./pictures/profile.png" alt="마이프로필 화면" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>3. 식단 대시보드</strong></summary>

<br />

식단 대시보드는 권장 칼로리, 오늘 섭취 칼로리, 탄수화물·단백질·지방 비율, 최근 식단 평가 점수를 한눈에 확인하는 화면입니다.
사용자는 이 화면에서 식단 기록, AI 추천, 식단 평가 페이지로 이동할 수 있습니다.

<p align="center">
  <img src="./pictures/dietdashboard.png" alt="식단 대시보드" width="700" />
</p>

<p align="center">
  <img src="./pictures/dietdashboard_detail.png" alt="식단 대시보드 세부사항" width="700" />
</p>

<p align="center">
  <img src="./pictures/dietdashboard_exceed.png" alt="식단 대시보드 초과" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>4. 식단 기록</strong></summary>

<br />

사용자는 날짜별로 아침, 점심, 저녁, 간식 단위의 식단을 기록할 수 있습니다.
음식별 섭취량을 입력하면 총 칼로리와 탄수화물·단백질·지방 섭취량이 계산됩니다.

<p align="center">
  <img src="./pictures/diet_detail.png" alt="식단 기록" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>5. AI 식단 추천</strong></summary>

<br />

AI 식단 추천은 마이프로필 정보와 권장 칼로리 계산 결과를 기반으로 하루 식단을 추천하는 기능입니다.
추천 결과는 아침, 점심, 저녁, 간식 단위로 제공되며, 사용자는 추천받은 식단을 저장 식단으로 저장할 수 있습니다.

<p align="center">
  <img src="./pictures/airecommend_diet.png" alt="AI 식단 추천" width="700" />
</p>

</details>

<br />

<br />

<details>
<summary><strong>6. 오늘의 식단 평가</strong></summary>

<br />

오늘의 식단 평가는 사용자가 기록한 하루 식단을 AI가 분석하여 점수와 피드백을 제공하는 기능입니다.
총 섭취 칼로리, 탄수화물·단백질·지방 섭취량, 부족하거나 과다한 영양소에 대한 피드백을 확인할 수 있습니다.

<p align="center">
  <img src="./pictures/ai_evaluation.png" alt="오늘의 식단 평가" width="700" />
</p>

<p align="center">
  <img src="./pictures/ai_evaluation1.png" alt="오늘의 식단 평가 상세 1" width="700" />
</p>

<p align="center">
  <img src="./pictures/ai_evaluation2.png" alt="오늘의 식단 평가 상세 2" width="700" />
</p>

<p align="center">
  <img src="./pictures/ai_evaluation3.png" alt="오늘의 식단 평가 상세 3" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>7. 운동 목록 및 운동 상세</strong></summary>

<br />

사용자는 서비스에 등록된 운동 데이터를 조회하고, 운동별 상세 정보를 확인할 수 있습니다.
운동 상세 정보에는 운동명, 운동 동작 GIF, 운동 부위, 필요한 장비, 주요·보조 자극 근육, 수행 방법이 포함됩니다.

<p align="center">
  <img src="./pictures/workout_detail.png" alt="운동 상세" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>8. AI 운동 추천 및 운동 루틴 관리</strong></summary>

<br />

AI 운동 추천은 사용자의 운동 목표, 운동 경험, 운동 가능 시간, 주간 운동 빈도를 기반으로 운동 루틴을 추천하는 기능입니다.
사용자는 추천받은 루틴을 저장하거나 수정하여 자신만의 운동 루틴으로 관리할 수 있습니다.

<p align="center">
  <img src="./pictures/airecommend_workout.png" alt="AI 운동 추천" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>9. 진행 현황</strong></summary>

<br />

진행 현황에서는 사용자의 체중 변화, 섭취 칼로리, 식단 점수, 운동 횟수를 기간별로 확인할 수 있습니다.
이를 통해 사용자는 자신의 식단과 운동 관리 흐름을 시각적으로 파악할 수 있습니다.

<p align="center">
  <img src="./pictures/progress.png" alt="진행 현황 화면" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>10. AI 질문 응답</strong></summary>

<br />

AI 질문 응답 기능은 사용자가 식단, 운동, 영양, 생활 습관과 관련된 질문을 입력하면 AI가 답변을 제공하는 기능입니다.
질문과 답변 기록은 저장되어 이전 상담 내용을 다시 확인할 수 있습니다.

<p align="center">
  <img src="./pictures/ai_chat.png" alt="AI 질문 응답 화면" width="700" />
</p>

</details>

<br />

<details>
<summary><strong>11. 커뮤니티</strong></summary>

<br />

커뮤니티에서는 사용자가 자신의 식단, 운동 루틴, 운동 기록을 게시글 형태로 공유할 수 있습니다.
게시글 작성, 목록 조회, 상세 조회, 검색 및 필터링, 댓글, 좋아요 기능을 제공합니다.

<p align="center">
  <img src="./pictures/community.png" alt="커뮤니티 목록" width="700" />
</p>

</details>

<br />

---


# F. 생성형 AI를 활용한 부분

본 프로젝트에서 생성형 AI는 단순 챗봇이 아니라, 사용자의 건강 데이터를 바탕으로 추천 결과와 피드백을 생성하는 역할에 활용되었습니다.

<br />

<details open>
<summary><strong>🤖 AI 활용 기능 요약</strong></summary>

<br />

| 활용 기능     | 활용 내용                              |
| --------- | ---------------------------------- |
| AI 식단 추천  | 프로필, 목표 칼로리, 탄단지 비율을 기반으로 하루 식단 추천 |
| 오늘의 식단 평가 | 기록된 식단을 분석하여 점수, 장점, 개선점, 추천 방향 제공 |
| AI 운동 추천  | 운동 목표, 경험 수준, 가능 시간을 반영하여 운동 루틴 추천 |
| AI 질문 응답  | 식단, 운동, 영양, 생활 습관 관련 질문에 답변 제공     |

</details>

<br />

<details>
<summary><strong>🔄 AI 활용 흐름</strong></summary>

<br />

```txt
사용자 프로필 및 기록 데이터 입력
        ↓
권장 칼로리 / 탄단지 / 운동 조건 계산
        ↓
음식 데이터 또는 운동 데이터 조회
        ↓
AI 추천 또는 평가 요청
        ↓
구조화된 JSON 결과 저장
        ↓
식단 저장, 운동 루틴 저장, 피드백 조회에 활용
```

AI 응답은 단순 텍스트가 아니라 저장과 재사용이 가능한 JSON 구조로 관리하여, 추천 결과를 실제 서비스 기능과 연결할 수 있도록 구성했습니다.

</details>

<br />


# G. 서비스 URL

<details open>
<summary><strong>🌐 서비스 URL</strong></summary>

<br />

본 프로젝트는 로컬 실행 환경을 기준으로 시연했습니다.

| 구분 | 내용 |
| --- | --- |
| Frontend | `http://localhost:5173` |
| Backend API | `http://127.0.0.1:8000/api/v1` |
| API 명세서 | [API 명세서](https://app.notion.com/p/API_-3884c55c75b88160930dd5ea8572b580) |
| 시연 방식 | Frontend와 Backend 서버를 각각 로컬에서 실행 |

추후 배포 환경에서는 Backend API 서버와 Frontend 정적 빌드 결과물을 분리하여 배포할 예정입니다.

</details>

<br />

---

# H. 기타 포함 내용

## 1. 기술 스택

## Backend

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/DRF-A30000?style=for-the-badge&logo=django&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>

## Frontend

<p>
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Pinia-F7D336?style=for-the-badge&logo=vue.js&logoColor=black" />
  <img src="https://img.shields.io/badge/Vue_Router-4FC08D?style=for-the-badge&logo=vue.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white" />
</p>

## AI / API

<p>
  <img src="https://img.shields.io/badge/SSAFY_GMS_API-4285F4?style=for-the-badge&logo=google&logoColor=white" />
</p>

## Tools

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" />
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white" />
</p>

<br />

---

## 2. 프로젝트 구조

<details>
<summary><strong>📁 프로젝트 폴더 구조 보기</strong></summary>



```txt
SSAFY15_1st_Semester_PJT/
├─ healthfit-backend/
│  ├─ accounts/              # 회원, 프로필, 신체 기록 관련 앱
│  ├─ ai_services/           # AI 식단 추천, 운동 추천, 식단 평가, AI 채팅 관련 앱
│  ├─ community/             # 게시글, 댓글, 좋아요, 공유 기능 관련 앱
│  ├─ config/                # Django 프로젝트 설정
│  ├─ diets/                 # 음식, 식단 기록, 저장 식단 관련 앱
│  ├─ fixtures/              # 초기 음식/운동 데이터 fixture
│  ├─ workouts/              # 운동 데이터, 운동 루틴, 운동 기록 관련 앱
│  ├─ .env.example           # 백엔드 환경 변수 예시
│  ├─ .gitignore
│  ├─ manage.py
│  └─ requirements.txt
│
├─ healthfit-frontend/
│  ├─ public/                # 정적 리소스
│  ├─ src/                   # Vue 프론트엔드 소스 코드
│  ├─ .env.example           # 프론트엔드 환경 변수 예시
│  ├─ .gitignore
│  ├─ index.html
│  ├─ jsconfig.json
│  ├─ package-lock.json
│  ├─ package.json
│  ├─ README.md
│  └─ vite.config.js
│
└─ pictures/
   ├─ mainpage.png
   ├─ ERD.png
   └─ 실행 화면 이미지 파일
```

> `venv`, `node_modules`, `db.sqlite3`, `.env`, 로그 파일은 로컬 개발 환경에서 생성되는 파일이므로 README 구조에서는 제외했습니다.

</details>

<br />

---

## 3. API 명세

본 프로젝트는 프론트엔드와 백엔드를 분리하여 개발했으며, RESTful API 설계를 기준으로 데이터를 주고받도록 구성했습니다.

API 명세서는 Notion 문서로 별도 관리하였습니다.

| 항목       | 내용                                     |
| -------- | -------------------------------------- |
| Base URL | `/api/v1`                              |
| 인증 방식    | JWT                                    |
| 인증 헤더    | `Authorization: Bearer {access_token}` |
| API 명세서  | [API 명세서](https://app.notion.com/p/API_-3884c55c75b88160930dd5ea8572b580)      |

상세한 요청 방식, Request Body, Response Body, 인증 필요 여부는 Notion API 명세서에서 확인할 수 있습니다.

<br />

---

## 4. 데이터 수집 및 가공

<details>
<summary><strong>🍚 음식 데이터</strong></summary>

<br />

음식 데이터는 식단 추천, 식단 기록, 오늘의 식단 평가에 사용됩니다.

음식 데이터는 다음 필드를 기준으로 구성했습니다.

* 음식 이름
* 음식 카테고리
* 칼로리
* 탄수화물
* 단백질
* 지방
* 사용자 추가 여부

음식 영양성분은 100g 기준으로 저장하고, 사용자가 입력한 섭취량에 따라 실제 섭취 칼로리와 탄단지를 계산하도록 구성했습니다.

```txt
섭취 칼로리 = 음식 칼로리 * 섭취량 / 100
섭취 탄수화물 = 음식 탄수화물 * 섭취량 / 100
섭취 단백질 = 음식 단백질 * 섭취량 / 100
섭취 지방 = 음식 지방 * 섭취량 / 100
```

</details>

<br />

<details>
<summary><strong>🏋️ 운동 데이터</strong></summary>

<br />

운동 데이터는 AI 운동 추천, 운동 루틴 생성, 운동 기록에 사용됩니다.

외부 운동 API를 활용하여 운동 데이터를 수집한 뒤, 서비스에서 필요한 필드만 선별하여 정제했습니다.

운동 데이터는 다음 필드를 포함합니다.

* 운동명
* 운동 동작 GIF URL
* 운동 부위
* 필요한 장비
* 주요 자극 근육
* 보조 자극 근육
* 운동 수행 방법

수집한 데이터는 사용자가 이해하기 쉽도록 한글화 과정을 거쳤으며, Django fixture 형태로 저장하여 초기 데이터베이스에 적재할 수 있도록 구성했습니다.

</details>

<br />

---

## 5. Git 협업 방식

<details open>
<summary><strong>🌿 Branch 전략</strong></summary>

<br />

| 브랜치                | 용도           |
| ------------------ | ------------ |
| `master` 또는 `main` | 최종 개발 브랜치    |
| `deploy/demo`      | 배포 및 시연용 브랜치 |
| `feature/*`        | 기능 단위 개발 브랜치 |

프로젝트 진행 중 기능 개발은 기능 단위로 분리하여 진행하고, 최종적으로 메인 브랜치에 병합했습니다.
시연 또는 배포가 필요한 경우 `deploy/demo` 브랜치를 별도로 두어 안정적인 시연 환경을 유지했습니다.

</details>

<br />

<details>
<summary><strong>💬 Commit Convention</strong></summary>

<br />

| 태그           | 의미                |
| ------------ | ----------------- |
| ✨ Feature    | 새로운 기능 추가         |
| 🐛 Fix       | 버그 수정             |
| 🚑 Hotfix    | 긴급 버그 수정          |
| 🔨 Refactor  | 기능 변화 없는 코드 구조 개선 |
| 🎨 Style     | 코드 스타일 및 구조 개선    |
| 💄 UI        | UI 및 스타일 개선       |
| 🚜 Structure | 폴더 및 파일 구조 변경     |
| 📰 File      | 새 파일 생성           |
| 📚 Docs      | 문서 작성 및 수정        |
| 🔥 Remove    | 불필요한 코드 및 파일 삭제   |
| 🚧 WIP       | 작업 진행 중           |
| 🚀 Deploy    | 배포 및 환경설정         |
| 💡 Idea      | 아이디어 제안           |

### Commit Message 예시

```txt
✨ AI 식단 추천 API 구현
✨ 운동 루틴 저장 기능 추가
🐛 로그인 토큰 저장 오류 수정
💄 메인 페이지 디자인 수정
📚 README 프로젝트 구조 정리
🚀 배포 환경 설정
```

</details>

<br />

<details>
<summary><strong>📸 GitHub Commit 내역</strong></summary>

<br />
FrontEnd
<p align="center">
  <img src="./pictures/git_commit_frontend.png" alt="Git Commit History" width="800" />
</p>
BackEnd
<p align="center">
  <img src="./pictures/git_commit_backend.png" alt="Git Commit History" width="800" />
</p>



</details>

<br />

---

## 6. 실행 방법

<details>
<summary><strong>⚙️ Backend 실행</strong></summary>

<br />

```bash
cd healthfit-backend

python -m venv venv

# Windows Git Bash
source venv/Scripts/activate

# Windows PowerShell
venv\Scripts\activate

pip install -r requirements.txt

python manage.py migrate

python manage.py loaddata fixtures/foods.json
python manage.py loaddata fixtures/workouts.json

python manage.py runserver
```

</details>

<br />

<details>
<summary><strong>💻 Frontend 실행</strong></summary>

<br />

```bash
cd healthfit-frontend

npm install

npm run dev
```

</details>

<br />

<details>
<summary><strong>🔐 환경 변수 설정</strong></summary>

<br />

API Key와 Secret Key는 외부에 노출되지 않도록 `.env` 파일에서 관리합니다.
실제 `.env` 파일은 Git에 포함하지 않고, 필요한 환경 변수 예시는 `.env.example` 파일에 작성합니다.

### Backend `.env.example`

```env
SECRET_KEY=your-secret-key
DEBUG=True
GMS_KEY=your-gms-api-key
```

### Frontend `.env.example`

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

</details>

<br />

---

## 7. 트러블슈팅

<details open>
<summary><strong>🚨 AI 추천 결과 저장 구조 문제</strong></summary>

<br />

## 문제 상황

AI 식단 추천 결과는 화면에 정상적으로 출력되었지만, 사용자가 추천 식단을 저장하려고 할 때 저장 식단 목록에 정상적으로 반영되지 않는 문제가 발생했습니다.

처음에는 AI 추천 결과가 화면에 표시되었기 때문에 추천 기능 자체는 정상 동작한다고 판단했습니다.
하지만 저장 버튼을 눌렀을 때 실제 `saved_meals`, `saved_meal_items` 구조로 데이터가 저장되지 않거나, 저장된 식단 상세에서 음식 정보가 올바르게 연결되지 않는 문제가 있었습니다.

<br />

## 원인 분석

문제의 핵심 원인은 **AI 응답 구조와 실제 DB 저장 구조의 불일치**였습니다.

AI는 추천 결과를 생성할 때 사용자가 보기 좋은 형태의 식단 정보를 반환합니다.
하지만 저장 식단 기능은 단순한 텍스트가 아니라 다음과 같은 명확한 데이터 구조를 필요로 했습니다.

* 저장 식단 제목
* 저장 식단 설명
* 총 칼로리
* 총 탄수화물
* 총 단백질
* 총 지방
* 음식 ID
* 음식별 섭취량
* 저장 식단과 음식 항목 간의 관계

특히 DB에 존재하는 음식 기반 추천은 `food_id`를 통해 저장할 수 있었지만, AI가 생성한 추천 결과 중 일부는 음식 이름만 존재하거나 저장 API가 기대하는 구조와 다르게 전달되는 경우가 있었습니다.

그 결과 AI 추천 결과는 화면 출력에는 문제가 없었지만, 저장 식단 테이블 구조로 변환하는 과정에서 문제가 발생했습니다.

<br />

## 해결 방법

AI 식단 추천 결과를 저장 가능한 구조로 통일했습니다.

먼저 AI 추천 결과가 단순 문자열이 아니라 JSON 형태로 관리되도록 구성했습니다.
추천 결과에는 식사 유형, 음식 목록, 음식 ID, 음식명, 섭취량, 칼로리, 탄수화물, 단백질, 지방 정보를 포함하도록 했습니다.

이후 추천 식단 저장 API에서는 AI 추천 결과를 그대로 저장하지 않고, 저장 식단 테이블 구조에 맞게 변환하도록 수정했습니다.

```txt
AI 식단 추천 요청
        ↓
사용자 프로필 / 권장 칼로리 / 음식 데이터 조회
        ↓
AI 추천 결과 생성
        ↓
ai_recommendations에 추천 결과 JSON 저장
        ↓
사용자가 추천 식단 저장 요청
        ↓
AI 추천 결과 JSON 파싱
        ↓
saved_meals 생성
        ↓
saved_meal_items 생성
        ↓
저장 식단 목록 및 상세에서 조회
```

이를 통해 AI 추천 결과가 화면에 표시되는 것에서 끝나지 않고, 실제 서비스 데이터로 저장되어 다시 조회하거나 커뮤니티에 공유할 수 있도록 개선했습니다.

<br />

## 배운 점

이번 문제를 해결하면서 AI 기능을 서비스에 적용할 때 가장 중요한 것은 **AI가 좋은 답변을 생성하는 것뿐만 아니라, 그 답변이 서비스의 데이터 모델과 연결될 수 있는 구조를 갖추는 것**이라는 점을 배웠습니다.

AI 응답이 자유로운 텍스트 형태라면 사용자가 읽기에는 좋지만, 저장, 수정, 조회, 공유와 같은 실제 서비스 기능으로 연결하기 어렵습니다.
따라서 AI 결과도 백엔드 모델과 API 구조에 맞게 명확한 스키마를 설계해야 한다는 점을 알게 되었습니다.

</details>

<br />

---

## 8. 회고 및 향후 개선 방향

<details>
<summary><strong>📝 회고</strong></summary>

<br />

이번 프로젝트를 통해 Django REST Framework와 Vue SPA를 분리하여 개발하는 구조를 경험할 수 있었습니다.

특히 프론트엔드와 백엔드가 API 명세를 기준으로 데이터를 주고받는 방식, JWT 인증 흐름, 사용자별 데이터 저장 방식, AI 추천 결과를 DB에 연결하는 과정을 학습했습니다.

가장 어려웠던 부분은 AI 추천 결과를 실제 서비스 데이터로 연결하는 과정이었습니다.
AI가 생성한 결과는 자연어 중심이기 때문에 사용자가 보기에는 좋지만, 데이터베이스에 저장하기 위해서는 음식 ID, 섭취량, 영양 정보 등 명확한 구조가 필요했습니다.

이를 해결하기 위해 AI 응답 형식을 구조화하고, 저장 API에서 DB 모델에 맞게 변환하는 방식으로 개선했습니다.

</details>

<br />

<details>
<summary><strong>🚀 향후 개선 방향</strong></summary>

<br />

* 사용자의 과거 식단 기록을 반영한 식단 추천 개선
* 사용자의 운동 수행 기록을 반영한 루틴 난이도 자동 조절
* 음식 데이터 추가 확보 및 검색 정확도 개선
* 운동 부위별 필터링과 추천 루틴 다양화
* 커뮤니티에서 인기 식단/운동 루틴 추천 기능 추가
* 배포 환경 안정화 및 서비스 URL 고정
* 모바일 화면 대응 개선

</details>

<br />


---

<p align="center">
  <strong>HealthFit</strong><br />
  AI 기반 개인 맞춤 식단·운동 추천 건강관리 플랫폼
</p>
