# 화공유체역학 (Fluid Mechanics for Chemical Engineers) 핵심 정리

2025-2 화공유체역학 강의자료(1–11강)를 장별로 정리한 노트. 이동현상 경시대회 대비용.

- 교재: McCabe, Smith & Harriott, *Unit Operations of Chemical Engineering* 7th ed. (Ch.1–6)
- 슬라이드 수식은 대부분 이미지라 표준 형태로 다시 썼고, 예제 답은 직접 계산해 확인함.

| 장 | 주제 | 강의 | 핵심 |
|---|---|---|---|
| [1](chapters/ch01-definitions-units.md) | 단위와 기본 개념 | 1 | SI/CGS/FPS, $`g_c`$, 기체상수 |
| [2](chapters/ch02-fluid-statics.md) | 유체 정역학 | 2 | 정역학 평형, 원심력장, 마노미터, 디캔터 |
| [3](chapters/ch03-flow-phenomena.md) | 유체 흐름 현상 | 3 | 점도, 비뉴턴 유체, Re, 난류, 경계층 |
| [4-1](chapters/ch04-continuity-navier-stokes.md) | 연속식·Navier–Stokes | 4+5, 6 | 미분 수지, 응력 텐서, Couette, 낙하 액막 |
| [4-2](chapters/ch05-macroscopic-balances-bernoulli.md) | 거시 수지·Bernoulli | 7, 8 | α·β, 마찰, 펌프 일, 이음쇠 힘 |
| [5](chapters/ch06-pipe-flow.md) | 관 흐름 | 9, 10 | τ 분포, Fanning f, Hagen–Poiseuille, 난류 속도분포, 부속 손실 |
| [6](chapters/ch07-compressible-flow.md) | 압축성 유체 | 10, 11 | Mach 수, 음속, 정체 온도, 축소-확대 노즐, 임계압력비 |

**[이동현상 경시대회 대비 정리](transport-phenomena-prep.md)**: BSL 장 대응표, 부호 규약, 쉘 수지 풀이 순서, 외울 해석해, 무차원수, 강의에 없는 범위

## 주의: 부호 규약
강의는 BSL 부호 $`\tau_{yx} = -\mu\,\partial u/\partial y`$ (운동량 플럭스 = 구배 반대 방향)를 씀. McCabe 본문은 $`+`$ 부호. 문제 풀 때 하나로 통일할 것.

## 실라버스엔 있지만 강의자료에 없는 범위
유량 측정(오리피스·벤투리·피토관), 펌프 자체(종류·NPSH), 액체 교반·혼합 (McCabe Ch.8–9)
