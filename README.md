# 공무원 People Dashboard

공직생활실태조사와 공무원 직장 리뷰로 진단 지표별 긍정 평가 비율과 이직의도의 관계를 정리한 인사 대시보드

**[대시보드 보기](https://wls0kim.github.io/hr-dashboard/)**

![Overview 화면](preview.png)

## 화면 구성

| 화면 | 내용 |
|---|---|
| Overview | 진단 지표 11개(인사 제도 지표, 현업 리더 지표, 보상 지표)의 긍정 평가 비율과 이직의도 4년 추이. 지표를 누르면 문항별 결과, 이직의도 있음과 없음 집단의 긍정 평가 비율 비교, 4년 추이, 검토해 볼 과제 |
| Lifecycle | 재직 연차, 연령대, 직급별 이직의도. 집단을 누르면 그 집단이 전체보다 낮게 평가한 지표와 검토해 볼 과제 |
| Voice | 설문 지표와 리뷰 단점 글 주제의 교차 분석. 관련 리뷰 주제가 있는 지표, 관련 리뷰 주제가 없는 지표, 설문 밖 리뷰 주제 구분 |
| Definitions | 용어, 비교 기준, 집계 방식 |

연도(2022~2025)와 기관 유형(전체, 중앙부처, 시도, 시군구)을 바꿔 볼 수 있습니다.

## 이어지는 분석

| 저장소 | 대시보드에서 이어지는 부분 |
|---|---|
| [public-sector-topic-modeling](https://github.com/wls0kim/public-sector-topic-modeling) | Voice 화면의 리뷰 주제. 원 분석 코드(STM)를 다시 실행한 주제 비율 사용 |
| [public-sector-turnover-ml](https://github.com/wls0kim/public-sector-turnover-ml) | 같은 공직생활실태조사의 이직의도와 직무 태도 지표 |
| [public-sector-turnover-shap](https://github.com/wls0kim/public-sector-turnover-shap) | 같은 자료로 본 이직의도와 관련 지표 |
| [public-sector-lpa](https://github.com/wls0kim/public-sector-lpa) | 같은 자료로 본 구성원 유형 |

## 자료와 기준

- 한국행정연구원 공직생활실태조사 2022~2025, 가중치 적용 (2025년 응답 6,084명)
- 공무원 직장 리뷰 9,990건 (2021~2023)
- 긍정 평가 비율: 5점 척도에서 '그렇다', '매우 그렇다'(4, 5점)로 응답한 비율
- 이직의도: 이직의도 문항에 4, 5점으로 응답한 비율이며 실제 이직률이 아님
- 이직의도 비교: 이직의도 있음(4, 5점) 집단과 없음(1~3점) 집단의 지표별 긍정 평가 비율 차이
- 원자료는 비공개, 집계 결과만 사용

본 대시보드는 한국행정연구원에서 생산된 자료를 활용하였으며, 한국행정연구원 연구자료관리규칙에 의거 사용허가를 받았음
