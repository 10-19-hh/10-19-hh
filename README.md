## 이형호 · Hyeongho Lee

가천대학교에서 인공지능을 전공하며 검색·추천 서비스의 백엔드와 개발 도구를 만듭니다.  
**Python · FastAPI · JavaScript · PostgreSQL**　[LinkedIn](https://www.linkedin.com/in/%ED%98%95%ED%98%B8-%EC%9D%B4-a9b183392/)

### 어떤 문제를 풀었나요?

**[Orca Orchestrator](https://github.com/10-19-hh/orca-orchestrator) · 지금 검토하는 코드가 테스트를 통과한 버전일까?**  
여러 코딩 에이전트가 각자 다른 Git 작업 공간에서 일할 때, 테스트가 끝난 뒤에도 코드가 바뀔 수 있습니다. 검증 결과를 실행 당시의 코드와 연결하고, 변경 사항을 사람이 승인하기 전에 다시 확인할 작업을 표시합니다. [오프라인 데모](https://github.com/10-19-hh/orca-orchestrator#demo-mode) · [검토 로직](https://github.com/10-19-hh/orca-orchestrator/blob/main/src/orca_orchestrator/tasks/review.py)

**[오늘뭐먹지 / FridgeMate](https://github.com/10-19-hh/fridgemate) · 지금 냉장고에 있는 재료로 뭘 만들 수 있을까?**  
레시피 검색 결과가 비슷해도 한쪽은 재료를 다섯 개나 더 사야 할 수 있습니다. 그래서 검색 후보의 순위를 정할 때 재료 보유율과 부족한 재료 수, 유통기한이 임박한 재료까지 반영했습니다. [점수 계산](https://github.com/10-19-hh/fridgemate/blob/main/server/src/services/recipeSemanticReranker.js) · [테스트](https://github.com/10-19-hh/fridgemate/blob/main/server/src/services/__tests__/recipeSemanticReranker.test.js)

**[rag-failcase-kit](https://github.com/10-19-hh/rag-failcase-kit) · RAG가 왜 대체 답변을 내보냈을까?**  
의료 문서 검색 프로젝트 PixelDoctor에서 답변만 보고는 어떤 문서가 검색됐는지 알기 어려웠습니다. 검색 문서와 점수, 대체 답변을 선택한 이유, 응답 시간을 요청별로 기록하고 CLI에서 다시 볼 수 있는 Python 패키지를 만들었습니다. [PyPI](https://pypi.org/project/rag-failcase-kit/) · [사용 예시](https://github.com/10-19-hh/rag-failcase-kit#30초-사용-예시)

### 함께 만든 프로젝트와 실험

| 프로젝트 | 주요 작업 |
| --- | --- |
| [KoEmoKit](https://github.com/10-19-hh/KoEmoKit) | 4인 팀의 팀장으로 한국어 대화 감정 분류 도구의 구조 설계, 모델 연동과 코드 리뷰를 맡았습니다. |
| [ArtRun](https://github.com/10-19-hh/cloud) | GPX 러닝 코스를 자연어로 찾을 수 있도록 FastAPI와 CLIP, pgvector를 연결했습니다. |
| [AIoT Smart Recycling](https://github.com/10-19-hh/AIoT-Smart-Recycling-System) | Raspberry Pi 5에서 YOLO 분류 결과에 따라 LCD와 서보 포인터로 분리배출 방향을 안내합니다. |
