# integration (2단계: 통합 테이블 생성)

3명이 각자 EDA/이름 폴더에서 만든 "담당 CSV + 이탈 라벨" 결과물(data/processed/*)을 모아
하나의 분석용 통합 테이블로 합치는 단계입니다.

- 목표 산출물: `v_student_early_signal` (Docs/데이터_사전.md 8번 항목 참고)
- 조인 키: `code_module` + `code_presentation` + `id_student`
- 결과물은 완성되면 `data/processed/v_student_early_signal.csv` 로 저장

## 진행 전 체크리스트

- [ ] 3명 모두 같은 이탈 정의(`label_churn`, `label_churn_28d`)를 썼는지 확인
- [ ] 3명의 결과물에 `id_student`, `code_module`, `code_presentation` 키가 동일한 형식인지 확인
- [ ] 조인 후 행 수가 예상과 맞는지 확인 (중복/누락 체크)
