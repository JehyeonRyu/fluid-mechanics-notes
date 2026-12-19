# Ch1. Definitions and Principles (단위와 기본 개념)

> 강의자료 1 · 교재 McCabe Ch.1

## 1. 단위조작 (Unit operation)
- 공정은 **단위조작**(유체 수송, 열전달, 증류, 흡수 …)으로 나눌 수 있고, 같은 단위조작은 물질이 달라도 **같은 원리**로 다룸
- 유체역학 = 모든 단위조작의 바탕 (운동량 전달)

## 2. 단위계
| 양 | SI | CGS | 비고 |
|---|---|---|---|
| 힘 | N = kg·m/s² | dyn = g·cm/s² | 1 N = 10⁵ dyn |
| 에너지 | J = N·m | erg = dyn·cm | 1 J = 10⁷ erg |
| 압력 | Pa = N/m² | dyn/cm² | 1 atm = 101.325 kPa = 14.696 psi |
| 점도 | Pa·s = kg/m·s | P (poise) = g/cm·s | 1 cP = 10⁻³ Pa·s |
| 열량 | J | cal | 1 cal (thermochemical) = 4.184 J, 1 cal_IT = 4.1868 J |

- **FPS (공학단위)**: $`g_c = 32.174\ \mathrm{ft\cdot lb/(lb_f\cdot s^2)}`$ 를 꼭 넣어야 함 → 예: $`\Delta p = 2f\rho\bar V^2L/(Dg_c)`$
- 압력 $`p = F/A`$, 일 $`dW = F\,dl = p\,dV`$

## 3. 이상기체와 기체상수
- Virial 식: $`PV = a(1 + B'P + C'P^2 + \cdots)`$, $`\lim_{P\to0}(PV) = RT`$ (기체 종류와 무관)
- $`R = 8.314\ \mathrm{J/(mol\cdot K)} = 82.056\ \mathrm{cm^3\,atm/(mol\cdot K)} = 1.9872\ \mathrm{cal/(mol\cdot K)} = 1545.3\ \mathrm{ft\,lb_f/(lb\,mol\cdot{}^\circ R)}`$
- 기체 밀도: $`\rho = pM/RT`$

## 시험 포인트
- 단위 환산: 특히 **점도 cP ↔ lb/ft·s** ($`1\ \mathrm{cP} = 6.72\times10^{-4}\ \mathrm{lb/ft\cdot s}`$) 와 $`g_c`$
