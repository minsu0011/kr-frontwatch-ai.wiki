# 모델과 알고리즘

## 미국 연구 단계

| 단계 | 역할 | 다음 단계와의 경계 |
|---|---|---|
| Stage1 | 후보 선별·우선순위 | 최종 판단 확률이 아님 |
| Stage2A | 움직임 활성화 보조 | Hybrid에 숫자를 무조건 추가하지 않음 |
| Stage2B | Market + Evidence Hybrid | 개발 성과와 독립 reserve 검증 구분 |
| Stage3 / Evidence | 근거의 의미·시점·가용성 | 미수집을 음성으로 바꾸지 않음 |
| Stage4 | deterministic 출력 라우팅 | 앞 단계 실패를 인증 성공으로 바꾸지 않음 |

미국 Hybrid의 모델 카드에서는 Market raw16 + Evidence3의 19개 입력 열을 11개 변환 차원으로 다룹니다. 이 구조는 현재 한국의 24-feature 모델과 다릅니다. 두 모델을 동일한 최종 모델이라고 설명하지 않습니다.

## 현재 한국 runtime

한국 모델의 24개 입력, 분포 변환, Isolation Forest와 점수 정책은 [구성 요소와 데이터 흐름](https://github.com/minsu0011/kr-frontwatch-ai/wiki/Architecture)에 모았습니다. 미국 Hybrid는 Market raw16 + Evidence3의 19개 입력을 11개 변환 차원으로 다루며, 한국 모델과 별도입니다.

## 서비스 연결

일반 웹 요청은 [frozen_replay](https://github.com/minsu0011/kr-frontwatch-ai/blob/main/app/frozen_replay.py)의 과거 결과 캐시를 읽습니다. 선택적인 [model_bridge](https://github.com/minsu0011/kr-frontwatch-ai/blob/main/app/model_bridge.py)는 지정된 과거 사례를 재생합니다. 자료 준비와 시작 조건은 [설치와 실행](https://github.com/minsu0011/kr-frontwatch-ai/wiki/How-to-Run), 독립 검증의 범위는 [평가 문서](https://github.com/minsu0011/kr-frontwatch-ai/wiki/Validation-and-Results)를 참고하세요.
