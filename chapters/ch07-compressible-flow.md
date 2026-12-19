# Ch6. Flow of Compressible Fluids (압축성 유체)

> 강의자료 10 뒷부분, 11 · 교재 McCabe Ch.6

## 1. Mach 수
```math
Ma \equiv \frac{u}{a}
```
- 비압축성 흐름의 기본 매개변수는 Re, 압축성 흐름은 **Ma** (밀도 변화 + 큰 유속)
- Ma < 1 아음속 / Ma = 1 음속 / Ma > 1 초음속

## 2. 기본 가정
1. 정상 흐름 2. 1차원 흐름 3. 단면 내 속도구배 무시 ($`\alpha = \beta = 1`$, $`\bar V = u`$) 4. 마찰은 벽 전단뿐 5. 축일 없음 6. 중력·위치에너지 무시 7. 비열 일정한 이상기체

## 3. 기본식
| 식 | 내용 |
|---|---|
| 연속식 | $`\dot m = \rho uS = \text{const}`$ → $`\dfrac{d\rho}{\rho} + \dfrac{dS}{S} + \dfrac{du}{u} = 0`$ |
| 총괄 에너지 | $`\dfrac{Q}{\dot m} = H_b - H_a + \dfrac{u_b^2 - u_a^2}{2}`$ → $`\dfrac{dQ}{\dot m} = dH + d\left(\dfrac{u^2}{2}\right)`$ |
| 기계적 에너지 | $`\dfrac{dp}{\rho} + d\left(\dfrac{u^2}{2}\right) + \dfrac{u^2}{2}\dfrac{f\,dL}{r_H} = 0`$ |
| 이상기체 | $`p = \dfrac{R}{M}\rho T`$ → $`\dfrac{dp}{p} = \dfrac{d\rho}{\rho} + \dfrac{dT}{T}`$ |
| 엔탈피 | $`H = H_0 + c_p(T - T_0)`$, $`dH = c_p\,dT`$ |
| 등엔트로피 | $`p\rho^{-\gamma} = \text{const}`$, $`Tp^{-(1-1/\gamma)} = \text{const}`$, $`\gamma = \dfrac{c_p}{c_p - R/M}`$ |

## 4. 음속
작은 압력파가 단열·무마찰(**등엔트로피**)로 전달되는 속도:

```math
a = \sqrt{\left(\frac{\partial p}{\partial\rho}\right)_S} = \sqrt{\frac{\gamma p}{\rho}} = \sqrt{\frac{\gamma RT}{M}}, \qquad Ma^2 = \frac{u^2}{\gamma RT/M}
```

## 5. 정체 온도 (stagnation temperature)
축일 없이 단열적으로 정지시킬 때 도달하는 온도 ($`Q = 0`$):

```math
T_s = T + \frac{u^2}{2c_p}, \qquad H_s = H + \frac{u^2}{2}, \qquad \frac{T_0}{T} = 1 + \frac{\gamma - 1}{2}Ma^2
```
- 단열 과정이면 정체 온도는 유로 전체에서 일정 ($`T_{sa} = T_{sb}`$)

## 6. 세 가지 흐름 (그림 비교)
| 경우 | 특징 | 정체 온도 |
|---|---|---|
| (a) 등엔트로피 팽창 (노즐) | 단면적 변화, 단열·무마찰 | 일정 |
| (b) 단면 일정 단열 마찰 흐름 | 비가역 → 엔트로피 증가 | 일정 |
| (c) 단면 일정 등온 마찰 흐름 | 벽으로 열 출입, T 일정 | u에 따라 변함 |

## 7. 등엔트로피 노즐 흐름
에너지 수지와 $`p\rho^{-\gamma} = p_0\rho_0^{-\gamma}`$ 를 적분 (저장실 0: $`u_0 \approx 0`$):

```math
\frac{u^2}{2} = \frac{\gamma}{\gamma - 1}\frac{p_0}{\rho_0}\left[1 - \left(\frac{p}{p_0}\right)^{1-1/\gamma}\right]
```
```math
Ma^2 = \frac{2}{\gamma - 1}\left[\left(\frac{p_0}{p}\right)^{1-1/\gamma} - 1\right], \qquad \frac{\rho}{\rho_0} = \left[1 + \frac{\gamma - 1}{2}Ma^2\right]^{-1/(\gamma - 1)}
```
```math
\text{임계압력비}\quad r_c = \frac{p^*}{p_0} = \left(\frac{2}{\gamma + 1}\right)^{\gamma/(\gamma - 1)} \quad (\text{공기 } \gamma = 1.4 \to 0.528)
```
질량속도: $`G = u\rho = \sqrt{\dfrac{2\gamma p_0\rho_0}{\gamma - 1}\left(\dfrac{p}{p_0}\right)^{2/\gamma}\left[1 - \left(\dfrac{p}{p_0}\right)^{1-1/\gamma}\right]}`$

### 단면적의 영향 (핵심)
```math
\frac{du}{u}\left(Ma^2 - 1\right) = \frac{dS}{S}
```
- **아음속 (Ma < 1)**: 단면 축소 → 가속 (일반적인 직관)
- **초음속 (Ma > 1)**: 단면 **확대** → 가속
- 따라서 초음속을 얻으려면 **축소-확대 노즐**, 음속(Ma = 1)은 **목(throat)** 에서만 가능

### 배기압에 따른 거동
- 배기압 $`p_B`$ 를 조금 낮춤 → 목에서 최대 유속, 확대부에서 압력 회복 (전부 아음속)
- $`p_B`$ 를 더 낮춤 → 목에서 음속, 이때 유량 **최대 (choked)**. 그 아래로 더 낮춰도 유량 불변
- 특정 설계 배기압까지 낮추면 확대부 전체 초음속 (등엔트로피)
- 그 사이 배기압 → 확대부에서 **충격파 (shock wave)**: 압력 급상승, 초음속 → 아음속
- 설계값보다 더 낮으면 노즐 밖에서 팽창 (배기실에서 파동)

## 8. 강의 예제 (11-25)
저장실 공기 1.0 MPa·800 K, 목 면적 20 cm², 출구 Ma 2, γ = 1.4

| 항목 | 계산 | 답 |
|---|---|---|
| 목 온도 | $`T^* = T_0\cdot\frac{2}{\gamma+1}`$ | 667 K |
| 목 압력 | $`p^* = 0.528\,p_0`$ | 528 kPa |
| 목 유속 | $`u^* = \sqrt{\gamma RT^*/M}`$ | 518 m/s |
| 질량유량 | $`\dot m = \rho^*u^*A^*`$, $`\rho^* = 2.76`$ kg/m³ | **2.86 kg/s** |
| 출구 면적 | $`\frac{A}{A^*} = \frac{1}{Ma}\left[\frac{2}{\gamma+1}\left(1 + \frac{\gamma-1}{2}Ma^2\right)\right]^{\frac{\gamma+1}{2(\gamma-1)}} = 1.6875`$ | **33.75 cm²** |
| (참고) 출구 | $`T_e`$ 444 K, $`p_e`$ 128 kPa, $`u_e`$ 845 m/s | |

## 시험 포인트
- 음속 식 유도 ($`p\rho^{-\gamma}`$ 미분)
- 정체 온도 식, 단열이면 일정
- $`\frac{du}{u}(Ma^2 - 1) = \frac{dS}{S}`$ 해석 → 왜 축소-확대 노즐인가
- 임계압력비와 choked flow
