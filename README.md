# 공무원 직무 태도와 이직 의향 대시보드

공무원 연구에서 다뤄 온 설문과 리뷰 분석을 인사 담당자가 보는 한 화면으로 정리한 대시보드

**[대시보드 보기](https://wls0kim.github.io/hr-dashboard/)**

![Overview 화면](preview.png)

## 화면 구성

| 화면 | 내용 |
|---|---|
| Overview | 이직 의향, 조직몰입, 직무만족, 공직만족 4년 추이와 11개 영역 긍정 응답률. 영역을 누르면 영역 점수별 이직 의향, 연차별 차이, 권장 조치 |
| Lifecycle | 재직 연차, 연령대, 직급별 이직 의향과 전체보다 낮은 영역. 몰입과 이직 고려로 나눈 응답 유형 4개 |
| Voice | 설문 영역과 리뷰 토픽 연결. 리뷰로 구체화되는 영역, 추가 확인이 필요한 영역, 설문에 없는 주제 구분 |
| Definitions | 긍정 응답률, 영역 문항, 비교 기준 정의 |

## 이어지는 분석

| 저장소 | 대시보드에서 이어지는 부분 |
|---|---|
| [public-sector-topic-modeling](https://github.com/wls0kim/public-sector-topic-modeling) | Voice 화면의 리뷰 토픽. 원 분석 코드(STM)를 다시 실행한 토픽 비율 사용 |
| [public-sector-turnover-ml](https://github.com/wls0kim/public-sector-turnover-ml) | 같은 공직생활실태조사의 이직 의향과 직무 태도 지표 |
| [public-sector-turnover-shap](https://github.com/wls0kim/public-sector-turnover-shap) | 같은 자료로 본 이직 의향과 관련 영역 |
| [public-sector-lpa](https://github.com/wls0kim/public-sector-lpa) | 같은 자료로 본 구성원 유형. 대시보드의 응답 유형 4개는 몰입과 이직 고려의 단순 교차로, 잠재 프로파일과 정의가 다름 |

## 자료와 기준

- 한국행정연구원 공직생활실태조사 2022~2025, 가중치 적용 (2025년 응답 6,084명)
- 공무원 직장 리뷰 9,990건 (2021~2023)
- 5점 척도 4, 5점 응답을 긍정 응답으로 집계
- 이직 의향은 이직 의향 문항 응답 비율이며 실제 이직률이 아님
- 원자료는 비공개, 집계 결과만 사용

본 대시보드는 한국행정연구원에서 생산된 자료를 활용하였으며, 한국행정연구원 연구자료관리규칙에 의거 사용허가를 받았음
