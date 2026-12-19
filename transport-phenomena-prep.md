# 이동현상 경시대회 대비: 유체역학 → 운동량 전달 연결 정리

강의(McCabe)는 단위조작 관점이고, 이동현상 문제는 대부분 BSL(Bird, Stewart, Lightfoot) 관점에서 나온다.
이 파일은 강의 내용을 BSL 순서로 다시 묶고, 강의에서 안 다룬 것을 표시한 것.

## 1. 강의 ↔ BSL 대응
| BSL | 주제 | 이 노트 | 강의에서 다룸? |
|---|---|---|---|
| Ch.1 | 점도, 운동량 플럭스, 비뉴턴 | [ch03](chapters/ch03-flow-phenomena.md) | O |
| Ch.2 | 쉘 운동량 수지 (낙하막, 원관, 환형, 두 액체) | [ch04](chapters/ch04-continuity-navier-stokes.md), [ch06](chapters/ch06-pipe-flow.md) | 낙하막·원관 O / 환형 정확해·두 액체 X |
| Ch.3 | 변화 방정식 (연속식, N–S), 원통·구 좌표 | [ch04](chapters/ch04-continuity-navier-stokes.md) | 직교좌표만 |
| Ch.4 | 비정상·2차원 흐름, 경계층 이론 | [ch03](chapters/ch03-flow-phenomena.md) (정성적) | 거의 X |
| Ch.5 | 난류 (시간평균, 벽 근처 속도분포) | [ch06](chapters/ch06-pipe-flow.md) | O |
| Ch.6 | 마찰계수 (관, 구 주위 흐름, 충전층) | [ch06](chapters/ch06-pipe-flow.md) | 관만 O |
| Ch.7 | 거시적 수지 (질량·운동량·기계적 에너지) | [ch05](chapters/ch05-macroscopic-balances-bernoulli.md) | O |

## 2. 부호 규약 (가장 많이 틀리는 곳)
| | McCabe 본문 | BSL·강의 슬라이드 |
|---|---|---|
| 뉴턴 법칙 | $`\tau = \mu\,du/dy`$ | $`\tau_{yx} = -\mu\,dv_x/dy`$ |
| τ 의 의미 | 응력(힘/면적) | y 방향으로 흐르는 x-운동량 **플럭스** |
| 장점 | 직관적 | 열 $`q_y = -k\,dT/dy`$, 물질 $`J_{Ay} = -D_{AB}\,dc_A/dy`$ 과 같은 꼴 |

## 3. 쉘 수지 풀이 순서
1. 흐름 방향·구배 방향 정하고 얇은 껍질(두께 Δx 또는 Δr) 잡기
2. **운동량 수지**: (대류 in − out) + (분자 in − out) + 압력 힘 + 중력 = 0
3. 껍질 부피로 나누고 Δ → 0 → 1차 미분방정식 (플럭스에 대해)
4. 적분 → 플럭스 분포 (경계조건 1: 대칭축에서 유한, 또는 자유표면에서 τ = 0)
5. 뉴턴 법칙 대입 → 속도분포 (경계조건 2: 벽 no-slip)
6. 최대속도, 평균속도, 유량, 벽 힘 계산

> 중력이 있으면 $`\mathcal P = p + \rho g h`$ (h는 위 방향 높이) 로 묶으면 수평·수직관 식이 같아짐

## 4. 꼭 외울 해석해
| 계 | 속도분포 | 평균속도 / 유량 |
|---|---|---|
| 원관 (반지름 R) | $`v_z = \dfrac{(\mathcal P_0 - \mathcal P_L)R^2}{4\mu L}\left[1 - (r/R)^2\right]`$ | $`\langle v\rangle = \dfrac{\Delta\mathcal P R^2}{8\mu L}`$, $`Q = \dfrac{\pi\Delta\mathcal P R^4}{8\mu L}`$ |
| 평행 슬릿 (간격 2B) | $`v_z = \dfrac{\Delta\mathcal P B^2}{2\mu L}\left[1 - (x/B)^2\right]`$ | $`\langle v\rangle = \dfrac{\Delta\mathcal P B^2}{3\mu L}`$ |
| 경사 낙하막 (두께 δ, 연직에서 β) | $`v_z = \dfrac{\rho g\delta^2\cos\beta}{2\mu}\left[1 - (x/\delta)^2\right]`$ (x: 자유표면에서) | $`\langle v\rangle = \dfrac{\rho g\delta^2\cos\beta}{3\mu}`$ |
| 동심 환형 (κR ~ R) | 로그항 포함 (BSL 2.4) | $`Q = \dfrac{\pi\Delta\mathcal P R^4}{8\mu L}\left[(1 - \kappa^4) - \dfrac{(1 - \kappa^2)^2}{\ln(1/\kappa)}\right]`$ |
| 평판 Couette | $`v = Vy/h`$ | $`\tau = \mu V/h`$ |
| 갑자기 움직인 평판 (비정상) | $`\dfrac{v_x}{V} = \operatorname{erfc}\dfrac{y}{\sqrt{4\nu t}}`$ | 침투 깊이 ~ $`\sqrt{\nu t}`$ |
| 구 주위 Stokes 흐름 (Re < 0.1) | | $`F = 6\pi\mu Rv_\infty`$, 종말속도 $`v_t = \dfrac{2R^2(\rho_s - \rho)g}{9\mu}`$ |

> 강의의 환형관 문제는 $`D_e = D_o - D_i`$ 근사로 풀었음. 경시대회에선 **정확해**와 비교하는 문제가 나올 수 있음.

## 5. 무차원수
| 수 | 정의 | 의미 |
|---|---|---|
| Re | $`DV\rho/\mu`$ | 관성 / 점성 |
| Fr | $`V^2/gL`$ | 관성 / 중력 |
| Ma | $`u/a`$ | 압축성 |
| f (Fanning) | $`\tau_w/(\rho V^2/2)`$ | 무차원 벽 전단 |
| Pr | $`\nu/\alpha = c_p\mu/k`$ | 운동량 확산 / 열 확산 |
| Sc | $`\nu/D_{AB}`$ | 운동량 확산 / 물질 확산 |
| Nu, Sh | $`hD/k`$, $`k_cD/D_{AB}`$ | 무차원 열·물질 전달계수 |

**유사성 (Chilton–Colburn)**: $`j_H = St\,Pr^{2/3} = j_D = St_m\,Sc^{2/3} = \dfrac{f}{2}`$ → 마찰계수로 열·물질 전달계수 추정

## 6. 강의에 없어서 따로 봐야 하는 것
- 원통·구 좌표 N–S (회전 원통 사이 흐름, 회전 점도계)
- 두 액체 층 흐름, 환형관 정확해
- 비정상 흐름, 유선함수·포텐셜 흐름, 경계층 Blasius 해
- 구 주위 흐름 항력계수 (Stokes 이후 영역), 충전층 (Ergun 식)
- 유량계 (오리피스, 벤투리, 피토관), 펌프 (NPSH), 교반 (McCabe Ch.8–9)
- 열·물질 전달 전체 (BSL Ch.9–23)
