# 발표 자료와 그래프

## 본 실험

| 파일 | 내용 |
|---|---|
| [04_본실험_결과.html](04_본실험_결과.html) | 본 실험 결과 30장(16:9 HTML, 2026-12-02판). 요약 · 1 본 실험 1(OR 기본 라우팅 관측, 모델별 계수 포함) · 2 본 실험 2(Mango와 OR 엔드포인트 성능 비교) · 3 예상 점유율 · 부록(환산 과정). 설명: [docs/14](../docs/14_본실험_결과.md) |
| [04_본실험_결과.pdf](https://drive.google.com/file/d/17jmVT7ZW39qlnp3slKS7SgOR4ucEhXvM/view?usp=drivesdk) | 위 HTML의 PDF(26쪽) |

## 사전 실험

| 파일 | 내용 |
|---|---|
| [01_추론서비스_경쟁력검토.html](01_추론서비스_경쟁력검토.html) | Mango Inference 추론 서비스 경쟁력 검토 27장(16:9 HTML). 목차 4개(분석 틀·실험 과정·결과·결론)마다 간지를 두었습니다. 구성: 분석 틀(OpenRouter의 모델·제공사 선택 방식, 기본 배분 정책, 성능·가격과 점유율), 실험 과정(비교 대상, 보낸 요청의 규모와 예시, 판정 규칙, 신뢰성)과 결과, 공개 데이터 분석(신규 모델 지원 시점, 공식 개발사 사례), 결론과 한계. 브라우저에서 열고 인쇄하면 한 장씩 나뉩니다 |
| [01_추론서비스_경쟁력검토.pptx](https://drive.google.com/file/d/1jL0s8nuANOFRPf61_qCBCePHwfRzeiSS/view?usp=drivesdk) | 위 HTML을 장마다 이미지로 옮긴 27장 PPTX(16:9). 글자 편집은 안 되고 보기·발표용입니다. 수정은 HTML에서 하고 다시 변환합니다 |
| [02_제공사_성능가격점유율_3D.html](02_제공사_성능가격점유율_3D.html) | 모델별 제공사의 가격 × 성능 지표 × 최근 1주 점유율 3D 그래프(Plotly, CDN). Mango 예상 위치(1회 실측 환산), 데이터 표(1주·30일 점유율 병기), 점유율 상관 패널 포함 |
| [03_OpenRouter_선택정책_지도.pptx](https://drive.google.com/file/d/1oTnhWknOFImarP1yP17rDsTQ0Y0erVY4/view?usp=drivesdk) | OpenRouter 선택 정책 전체를 한 장(16:9)에 정리. ① 모델 선택(모델 ID·폴백·프리셋·접미사·라우터)과 ② 제공사 선택(필터·순서 지정·소프트 선호·계정 설정·기본 동작)을 구분. 글자 편집 가능. 근거: [docs/07](../docs/07_참고_OpenRouter_라우팅_방식.md) |
| [시간지역_성능_대시보드.html](https://drive.google.com/file/d/1IQx14rWnMmHegCraLTzxMXjFoS2hZCOv/view?usp=drivesdk) | OpenRouter DeepSeek V4.1 Flash 1017의 지역별 시간 추이·지역×시간 히트맵·지역 배율·위치 효과 분해 대시보드(독립 HTML, d3는 CDN). 2026-11-19 수집 데이터가 파일 안에 들어 있음. 설명: [docs/12](../docs/12_OpenRouter_DeepSeek_시간지역_분석.md) |
| [1회실험_대시보드.html](1회실험_대시보드.html) | 1회 실험의 판정 12개·생성 속도·첫 토큰·제공사 배분·캐시·엔드포인트 비교 대시보드(독립 HTML, d3는 CDN). 설명: [docs/09](../docs/09_1회실험_결과.md) |

- 기준일은 2026-11-18입니다. 수치의 근거는 각 장 아래쪽의 `docs/`·`data/`·`results/` 경로에 있습니다.
- 3D 그래프의 표 데이터는 [code/calc_share_correlation.py](../code/calc_share_correlation.py)가 읽는 입력이기도 합니다.
- 해석은 한 시간대 1회 실측과 2026-11-17 공개 화면을 바탕으로 합니다. [docs/09](../docs/09_1회실험_결과.md)와 [docs/10](../docs/10_OpenRouter_공개통계_분석.md)의 한계를 함께 봐 주세요.
