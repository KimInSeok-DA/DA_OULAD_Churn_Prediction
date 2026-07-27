# modeling (3단계: 피처 엔지니어링 & 모델링)

integration 단계에서 만든 통합 테이블을 입력으로 받아 진행합니다. 아직 시작 전 단계이며,
착수 시점에 아래와 같은 하위 폴더를 추가로 나눌 것을 권장합니다.

- `features/` — 피처 엔지니어링 노트북/스크립트
- `experiments/` — 모델별 실험 (담당자 또는 실험 번호로 하위 폴더 구분)
- `model_reports/` — 각 실험의 성능 지표, 혼동행렬 등 결과 기록

주의: `final_result`, `label_churn`, `date_unregistration`은 타겟 계산에 쓰인 컬럼이라
피처로 넣지 않습니다 (Docs/데이터_사전.md 참고).
