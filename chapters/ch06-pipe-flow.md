# Ch5. Incompressible Fluid in Pipes (관 속 비압축성 흐름)

> 강의자료 9, 10 · 교재 McCabe Ch.5 (+ BSL 2.3 쉘 수지)

## 1. 전단응력 분포
반지름 r, 길이 dL 원판 요소, 완전발달 → $`\sum F = 0`$:

```math
\frac{dp}{dL} + \frac{2\tau}{r} = 0 \quad\Rightarrow\quad \frac{\tau}{r} = \frac{\tau_w}{r_w}
```
- τ 는 중심 0 → 벽 $`\tau_w`$ 까지 **선형** (층류·난류 모두 성립)
- $`\Delta p_s = p_a - p_b = \dfrac{2\tau_wL}{r_w}`$, $`h_{fs} = \dfrac{\Delta p_s}{\rho} = \dfrac{4\tau_w L}{\rho D}`$

## 2. Fanning 마찰계수
```math
f \equiv \frac{\tau_w}{\rho\bar V^2/2}, \qquad h_{fs} = 4f\frac{L}{D}\frac{\bar V^2}{2}, \qquad \frac{\Delta p_s}{L} = \frac{2f\rho\bar V^2}{D}
```
- Darcy 마찰계수 = 4f (Moody 선도 볼 때 주의)
- 비원형 유로: 수력반경 $`r_H = S/L_p`$, 상당지름 $`D_e = 4r_H`$. 동심 환형: $`D_e = D_o - D_i`$

## 3. 층류 (Hagen–Poiseuille)
```math
u = u_{max}\left[1 - \left(\frac{r}{R}\right)^2\right],\quad u_{max} = \frac{\Delta p R^2}{4\mu L},\quad \bar V = \frac{u_{max}}{2},\quad Q = \frac{\pi R^4\Delta p}{8\mu L}
```
```math
\Delta p_s = \frac{32L\bar V\mu}{D^2}, \qquad f = \frac{16}{Re}
```
- BSL식 쉘 수지 (강의 손풀이): $`\dfrac{d(r\tau_{rz})}{dr} = \dfrac{\mathcal P_0 - \mathcal P_L}{L}r`$, $`\mathcal P = p + \rho g z`$ → 중력 포함 수직관도 같은 꼴

## 4. 난류
- 마찰속도 $`u^* = \bar V\sqrt{f/2} = \sqrt{\tau_w/\rho}`$, $`u^+ = u/u^*`$, $`y^+ = yu^*\rho/\mu`$
- 보편 속도분포: 점성하층 $`u^+ = y^+`$ ($`y^+<5`$) / 완충층 $`u^+ = 5.00\ln y^+ - 3.05`$ (5~30) / 난류중심 $`u^+ = 2.5\ln y^+ + 5.5`$ (>30)
- 평균유속 (점성하층·완충층 무시하고 적분): $`\dfrac{\bar V}{u_{max}} = \dfrac{1}{1 + 3.75\sqrt{f/2}}`$, Re = 10⁴~10⁶에서 0.7~0.87
- 매끈한 관 (von Kármán, 10⁴ < Re < 10⁶): $`\dfrac{1}{\sqrt{f/2}} = 2.5\ln\left(Re\sqrt{\dfrac{f}{8}}\right) + 1.75`$
- 난류에서는 Re가 같아도 **표면이 거칠면 f가 크게 증가** → 상대조도 k/D 로 표시 (Moody 선도)
- 간이식: $`f = 0.046Re^{-0.2}`$ (5×10⁴ ~ 10⁶), 거친 관 완전난류 $`f = 0.026(k/D)^{0.24}`$
- Δp ∝ V (층류), ∝ V^1.8 (난류), ∝ V² (완전 난류). 유량을 모르면 **시행착오**

## 5. 부속 손실 (형태 마찰)
| 손실 | 식 |
|---|---|
| 급확대 | $`h_{fe} = K_e\bar V_a^2/2`$, $`K_e = (1 - S_a/S_b)^2`$ (상류 유속) |
| 급축소 | $`h_{fc} = K_c\bar V_b^2/2`$, $`K_c = 0.4(1 - S_b/S_a)`$ (하류 유속) |
| 이음쇠·밸브 | $`h_{ff} = K_f\bar V^2/2`$ (90° 엘보 0.75, 게이트 밸브 0.17) |

```math
h_f = \left(4f\frac{L}{D} + K_c + K_e + \sum K_f\right)\frac{\bar V^2}{2}
```

## 6. 강의 예제 답 (직접 계산)
| 문제 | 답 |
|---|---|
| 5.1 물 3 in, 8 ft/s, 100 ft | Re 1.42×10⁵, f 0.0043, Δp ≈ 2.96 psi; (b) Δp 2 psi 제한 → V 6.44 ft/s, **142 gal/min** |
| 5.2 원유 (SG 0.93, 4 cP) 3 in, 45 m, 낙차 15 m, ΣK 1.09 + 입구 0.4, k/D 0.00059 | V ≈ 4.46 m/s, Re 8.1×10⁴, **Q ≈ 77 m³/h** |
| 10강-1 글리세린 vs 물, 10 m·10 cm·3 m/s | 글리세린 Re 1222 (층류) Δp **29.5 kPa** / 물 Re 3×10⁵ Δp **6.6 kPa** |
| 10강-2 배기가스 (80 °C, 0.5655 m³/s, 20 cm 관, 공기 물성) | 슬라이드 그림이 깨져 관 길이를 알 수 없음. 풀이법: ρ = pM/RT ≈ 1.00 kg/m³, V = 18.0 m/s, Re ≈ 1.8×10⁵, f = 0.046Re⁻⁰·² → $`\Delta p = (4fL/D + 0.75)\rho V^2/2`$ (+ 수직 구간이면 ρgΔZ) |
| 10강-3 지름 20 cm 관 + 한 변 10 cm 사각기둥, 글리세린 5 m/s, 30 m | $`D_e`$ = 8.33 cm, Re 1697 (층류), **Δp ≈ 213 kPa** |
| 10강-4 환형관 (10/6 cm) 30 cm, 0.01 m³/s 글리세린 | V 1.99 m/s, $`D_e`$ 4 cm, Re 955, **h ≈ 0.30 m** |
