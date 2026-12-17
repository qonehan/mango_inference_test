# 본 실험 1 결과 (OR 기본 라우팅 관측, 2026-11-20 10:05 ~ 11-22 04:15 UTC)

설계: [docs/13](../../docs/13_본실험_설계.md) 2절 · 해석: [docs/14](../../docs/14_본실험_결과.md) 1절 · 코드: [code/main/exp1](../../code/main/exp1/README.md).

| 파일 | 내용 |
|---|---|
| `analysis_final_20261122.json`·`.txt` | 43시간 최종 분석(요청 결합, 선택 모형 사양 비교) |
| `refit_by_model_20261123.json`·`.txt` | 모델별 선택 모형 계수(최종 사양 `S8_eff1h_split`) |
| `refit_by_model_boot1000_20261127.json`·`.txt` | 같은 계수의 부트스트랩 1,000회 95% 범위(발표 자료 9장) |
| `refit_long_input_20261123.json`·`.txt` | 긴 입력 대조군 계수 |
| `decompose_endpoint_20261124.json`·`.txt` | 엔드포인트별 실제 몫 · 예측 몫 · 지표(발표 자료 1번 표) |
| `long_compare_20261121.json` | 짧은 입력 vs 긴 입력 배분 비교 |
| `selected_20261122.json` | 본 실험 2 고정 경로 1차 선정(최종은 모델당 6개, docs/13 3절) |

요청별 원본과 공개 지표 원본은 [data/main_raw_xlsx_20261123](../../data/main_raw_xlsx_20261123/README.md)의 엑셀에 있습니다.
