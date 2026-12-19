# Ch4-2. 거시적 운동량 수지와 Bernoulli 식 (기계적 에너지 수지)

> 강의자료 7, 8 · 교재 McCabe Ch.4

## 1. 거시적 운동량 수지
검사체적 a → b, 정상상태, x 방향:

```math
\frac{dM}{dt} = \dot M_a - \dot M_b + \sum F \quad\Rightarrow\quad \sum F = \dot M_b - \dot M_a
```
(유체에 작용하는 힘의 합 = 운동량 유량의 증가량)

### 운동량 보정인자 β
단면에서 유속이 변하면 $`\rho\int u^2dS \neq \dot m\bar V`$ →

```math
\beta \equiv \frac{\dot M/S}{\rho\bar V^2} = \frac{1}{S}\int_S\left(\frac{u}{\bar V}\right)^2dS
```

- 층류 원관 $`\beta = 4/3`$, 난류 ≈ 1.02–1.05

```math
\sum F = \dot m(\beta_b\bar V_b - \beta_a\bar V_a) = p_aS_a - p_bS_b + F_w - F_g
```
- $`F_w`$ : 유로 벽이 **유체에** 작용하는 힘 (유체가 벽에 주는 힘은 $`-F_w`$)
- $`F_g`$ : 중력 성분

## 2. Bernoulli 식 유도 (마찰 없음)
Euler 식 x 성분에 $`u`$ 를 곱하고 1차원·정상 흐름, $`g_x = -g\cos\phi`$, $`\cos\phi = dZ/dx`$:

```math
\frac{d(u^2/2)}{dx} + \frac{1}{\rho}\frac{dp}{dx} + g\frac{dZ}{dx} = 0 \quad\Rightarrow\quad \frac{p_a}{\rho} + gZ_a + \frac{u_a^2}{2} = \frac{p_b}{\rho} + gZ_b + \frac{u_b^2}{2}
```
- 기계적 에너지 수지의 특수형 (단면이 일정·축소·기울어져도 적용 가능)
- $`gZ`$ 위치에너지, $`u^2/2`$ 운동에너지, $`p/\rho`$ 유체를 밀어 넣는 데 한 일(유동일), 모두 **단위 질량당**

## 3. Bernoulli 식 수정
### (1) 운동에너지 보정인자 α (고체 경계 → 경계층 → 유속 분포)
```math
\alpha = \frac{\int_S u^3dS}{\bar V^3S} \qquad \text{층류 } 2.0,\ \text{심한 난류 } \approx 1.05
```

### (2) 마찰
```math
\frac{p_a}{\rho} + gZ_a + \frac{\alpha_a\bar V_a^2}{2} = \frac{p_b}{\rho} + gZ_b + \frac{\alpha_b\bar V_b^2}{2} + h_f
```
- $`h_f`$ : a→b 사이 단위 질량당 마찰 (기계적 에너지 → 열), **항상 +**
- **표면 마찰 (skin friction)**: 경계층이 분리되지 않을 때 / **형태 마찰 (form friction)**: 경계층 분리, 물체 모양·위치에 의존

### (3) 펌프 일
```math
\frac{p_a}{\rho} + gZ_a + \frac{\alpha_a\bar V_a^2}{2} + \eta W_p = \frac{p_b}{\rho} + gZ_b + \frac{\alpha_b\bar V_b^2}{2} + h_f
```
- 펌프 효율 $`\eta = \dfrac{W_p - h_{fp}}{W_p}`$ (실제 일 / 준 일), 유체에 전달된 에너지 $`\eta W_p`$
- 강의 표현: **자발적** "준 일 = 한 일 + 잃은 일" / **비자발적** "준 일 + 펌프 일 = 한 일 + 잃은 일"
- 동력: $`P = \dot m W_p`$ (축동력), 유체 동력 $`\dot m\,\eta W_p`$

## 4. 강의 예제 (풀이 핵심 + 답)
| 예제 | 핵심 | 답 |
|---|---|---|
| 4.4 탱크 배출 (염수 SG 1.15, 낙차 5 m, 마찰 무시) | $`u_b = \sqrt{2g\Delta Z}`$ (밀도 무관) | 9.90 m/s |
| 공기 170 L/s, 18 cm → 10 cm 관, 물 마노미터 | $`\Delta p = \rho_{air}(V_2^2 - V_1^2)/2`$, $`h = \Delta p/[(\rho_w - \rho_a)g]`$ | V₁ 6.68, V₂ 21.6 m/s, Δp 254 Pa, **h ≈ 2.6 cm** |
| 4.5 45° 이음쇠, 50 → 20 mm, $`p_a`$ = 100 kPa(계기), 1.0 m/s | 연속식 → $`V_b`$ = 6.25 m/s, Bernoulli → $`p_b`$, 운동량 수지 x·y | $`p_b`$ ≈ 81.0 kPa(계기); 물이 이음쇠에 주는 힘 **x +172 N, y −26.7 N** (y는 출구가 위로 꺾인 방향 기준) |
| 4.6 펌프 (SG 1.84, 3 in → 2 in Sch.40, 3 ft/s, η 60 %, 50 ft, $`h_f`$ = 10 ft·lbf/lb) | $`\eta W_p = \Delta Z + V_b^2/2g_c + h_f`$ | $`\eta W_p`$ = 60.7, $`W_p`$ = 101 ft·lbf/lb, 펌프 압력 ≈ 47.9 psi, 유체 동력 1.95 hp, 축동력 3.25 hp |
| 강물 → 탱크 (A = 100 m², a = 0.01 m², 강 수면 = 탱크 바닥 위 4 m) | $`A\,dh/dt = a\sqrt{2g(4-h)}`$ → $`t = \frac{A}{a}\frac{2(\sqrt4 - \sqrt{4-h})}{\sqrt{2g}}`$ | (a) 0→2 m **44.1 min**, (b) 0→4 m **150.5 min** |
| 물(8 m) 위 수은(1 m), 바닥 구멍 | 수은 표면 압력 = $`\rho_w g h_1`$ → $`u = \sqrt{2g(h_2 + h_1\rho_w/\rho_{Hg})}`$ | 5.58 m/s |
| 저수조 → 흡수탑, 9 m³/h, 75/50 mm, $`h_f`$ 25 J/kg, 펌프 1 kW, 펌프 마찰 120 J/kg | $`W_p = P/\dot m = 400`$, $`\eta W_p = 280`$ J/kg | (a) 최고 높이 **25.9 m**, (b) 펌프 압력 ≈ 279 kPa |
| 탱크 배수 (높이 1.2 m, 지름 0.9 m, 구멍 1.3 cm) | Torricelli $`q = a\sqrt{2gh}`$, $`t = \frac{A}{a}\frac{2(\sqrt{h_1} - \sqrt{h_2})}{\sqrt{2g}}`$ | (a) 644 / 455 cm³/s, (b) **694 s (11.6 min)** |
| 수중펌프 1.59 kW, η 70 %, 흡입 75 mm·1.0 m/s, 25 m, $`h_f`$ 7 J/kg | $`\dot m = \eta P/(g\Delta Z + h_f)`$ | **4.41 kg/s**, 펌프 압력 ≈ 250 kPa |

## 시험 포인트
- Euler 식 → Bernoulli 미분형 유도 (u를 곱하는 이유: 운동량 → 에너지)
- α, β 정의와 층류 값 (α = 2, β = 4/3)
- 펌프 효율 정의와 "축동력 vs 유체에 전달된 동력" 구분
- 이음쇠 힘: **$`F_w`$ 는 벽 → 유체**, 문제는 보통 유체 → 벽을 물어봄 (부호 뒤집기)
