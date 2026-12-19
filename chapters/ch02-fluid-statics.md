# Ch2. Fluid Statics and Its Applications (유체 정역학)

> 강의자료 2 · 교재 McCabe Ch.2

## 1. 유체의 정의와 기본 물성
- **유체**: 전단응력이 걸리면 계속 변형(흐름)하는 물질 (고체는 일정 변형 후 멈춤)
- 밀도 $`\rho = m/V`$, 비중 $`sp.gr = \rho/\rho_{water,4^\circ C}`$
- 점도 $`\tau = \mu\,du/dy`$, 동점도 $`\nu = \mu/\rho`$ (1 St = 1 cm²/s)
- 20°C 물 ≈ 1 cP, 20°C 공기 ≈ 0.018 cP

## 2. 정역학적 평형 (중력장)
미소 기둥(높이 dZ, 단면 S)의 힘 균형: $`pS - (p+dp)S - \rho gS\,dZ = 0`$

```math
dp + \rho g\,dZ = 0
```

- **비압축성 유체**: $`\dfrac{p_b}{\rho} - \dfrac{p_a}{\rho} = g(Z_a - Z_b)`$ → 수두(head) $`Z = p/\rho g`$
- **이상기체 (등온)**: $`\rho = pM/RT`$ 대입 →

```math
\frac{p_b}{p_a} = \exp\left[-\frac{gM(Z_b - Z_a)}{RT}\right] \qquad \text{(barometric equation)}
```

## 3. 원심력장에서의 정역학적 평형
반지름 r, 두께 dr 인 원통 껍질 (높이 b), 각속도 ω:
$`dF = \omega^2 r\,dm = \omega^2 r\,\rho\,(2\pi r b)\,dr`$ → 면적 $`2\pi rb`$ 로 나누면

```math
dp = \omega^2\rho\,r\,dr \quad\Rightarrow\quad p_2 - p_1 = \frac{\omega^2\rho\,(r_2^2 - r_1^2)}{2}
```

## 4. 마노미터
| 종류 | 식 | 언제 |
|---|---|---|
| U자관 | $`p_a - p_b = gR_m(\rho_A - \rho_B)`$ | 기본. $`\rho_B`$ 가 기체면 무시 가능 |
| 경사형 | $`p_a - p_b = gR_1\sin\alpha\,(\rho_A - \rho_B)`$ | 압력차가 작을 때 → 읽음 $`R_1`$ 을 키움 |
| 다단 (modified) | 같은 높이 = 같은 압력 원리로 한 칸씩 따라감 | 숙제 1-3 유형 |

> 핵심: **같은 유체로 연결된 같은 높이의 두 점은 압력이 같다.** 위로 가면 $`-\rho gh`$, 아래로 가면 $`+\rho gh`$.

## 5. 디캔터 (액-액 분리)
### 중력식 디캔터
중액 넘침관 높이 $`Z_{A2}`$, 계면 높이 $`Z_{A1}`$, 전체 액 높이 $`Z_T`$:
$`Z_B\rho_B + Z_{A1}\rho_A = Z_{A2}\rho_A`$, $`Z_T = Z_B + Z_{A1}`$

```math
Z_{A1} = \frac{Z_{A2} - Z_T(\rho_B/\rho_A)}{1 - \rho_B/\rho_A}
```

- 밀도 차가 작으면 계면 위치가 $`Z_{A2}, Z_T`$ 에 매우 민감 → 운전 어려움

### 원심식 디캔터
밀도 차가 작으면 중력 분리가 너무 느림 → 원심력 이용. 중액 자유표면 $`r_A`$, 경액 자유표면 $`r_B`$, 계면 $`r_i`$:

```math
\rho_B(r_i^2 - r_B^2) = \rho_A(r_i^2 - r_A^2) \quad\Rightarrow\quad r_i = \sqrt{\frac{r_A^2 - (\rho_B/\rho_A)\,r_B^2}{1 - \rho_B/\rho_A}}
```

- 계면($`r_i`$)이 원심통 벽에 가까우면 경액 출구로 중액이 섞여 나가고, 축에 가까우면 반대

## 시험 포인트
- 원심력장 압력식 유도 ($`dp = \omega^2\rho r\,dr`$)
- 디캔터 계면 위치식 유도 (중력식/원심식 둘 다 "양쪽 기둥의 압력 같음"으로 시작)
- 다단 마노미터 압력차
