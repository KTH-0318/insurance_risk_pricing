# 자동차보험 데이터 기반 보험료 Risk 추정

자동차보험 데이터로 **순보험료 추정 → 2026 보험료 예측 → 요율요소 선정(F검정) → 상대도·현실 반영 조정 → Off-Balance → 보험료 계산기**까지
요율 산출 전 과정을 구현한 프로젝트. 금융데이터 분석 수업 팀 프로젝트 (4인, 조장)

**프로젝트 상세 → [Notion 포트폴리오](https://zany-meeting-aba.notion.site/Risk-d9083f9aaedb83feb32581446bbec0a2)**

**발표 자료 · 보험료 계산기 → [Google Drive](https://drive.google.com/drive/folders/1TKScYbxVVjkSHUW2khA6eRlbYM-OzTjU)**

## 핵심 포인트
- **요율요소**: F검정으로 9개 중 6개 채택 (ABS·에어백·성별 비유의 → 제외)
- **연령 vs 나이**: 피보험자 나이가 U자형 위험을 더 잘 설명 → 나이 채택, 52세 = 1.0 기준 상대도
- **모델 선정**: 대물 심도 절편·기울기 차별화(R² 0.944) / 빈도는 성능 동일 시 단순 모델
- **현실 반영**: 차종 최대 위험 비용 기준 재조정, 운전자·위반 구간 통합
- **Off-Balance**: 계수 약 -38.3%로 전체 보험료 수준 보정

## 파일 구성
| 파일 | 내용 |
|---|---|
| 금융.ipynb | 전처리 · 순보험료 추정 · 요율요소 선정 · 상대도 산출 · Off-Balance |

## 기술 스택
Python · pandas · statsmodels · scikit-learn
