# Ch3. Fluid Flow Phenomena (유체 흐름 현상)

> 강의자료 3 · 교재 McCabe Ch.3

## 1. 전단응력, 전단변형률, 점도
- 고체: $`\tau = G\,\gamma`$ (전단탄성계수 G, 변형 **크기**에 비례)
- 유체: $`\tau = \mu\,\dfrac{du}{dy}`$ (변형 **속도**에 비례)
- **전단변형률 속도 (rate of shear strain)** = 속도구배: 미소 요소의 각 변형 속도 $`-d\delta/dt = du/dy`$ → 단위 1/s
- 즉 $`\mu = \text{응력}/\text{변형 속도}`$

### 운동량 플럭스로서의 전단응력
```math
\tau = \frac{\text{힘}}{\text{면적}} = \frac{\text{운동량}/\text{시간}}{\text{면적}} = \text{운동량 플럭스}
```
- 빠른 층 → 느린 층으로 x-운동량이 **−y 방향**으로 전달 → 벽($`u=0`$)에서 흡수
- $`\tau = -\mu\,du/dy`$ 로 쓰면 "구배 반대 방향으로 흐른다" (BSL 부호, Fourier·Fick과 같은 형태)

## 2. 점도의 온도·압력 의존
| | 온도 ↑ | 압력 ↑ | 분자량 ↑ |
|---|---|---|---|
| **기체** | 증가 ($`\mu \propto T^{n}`$, n ≈ 0.65 공기 / 0.9 CO₂ / 1.0 수증기) | 거의 무관 (1~2 atm 근처) | 영향 작음 |
| **액체** | 급격히 감소 | 40 atm 미만이면 무시 | 증가 |

- 기체 (분자 간 상호작용 없음, 운동론): $`\mu \propto \dfrac{\sqrt{MT}}{\sigma^2}`$ → $`\dfrac{\mu}{\mu_0} = \left(\dfrac{T}{273}\right)^n`$ 로 다른 온도 추정
- 액체: $`\ln\mu \approx A + B/T`$ (Andrade 형태)
- **이상유체 (ideal fluid)**: 비압축성 + $`\mu = 0`$ → potential flow: 회전 없음(irrotational), 와류 없음, 마찰에 의한 열 손실 없음. 벽에서 멀리 떨어진 곳 근사로 사용

## 3. 비뉴턴 유체 (Rheology)
| 유체 | 특징 | 예 |
|---|---|---|
| 뉴턴 | τ ∝ du/dy (원점 지나는 직선) | 물, 기체, 대부분 저분자 액체 |
| **Bingham plastic** | 항복응력 $`\tau_0`$ 넘어야 흐름: $`\tau = \tau_0 + K\,du/dy`$ | 슬러리, 치약, 하수 슬러지 |
| **Pseudoplastic** (shear-thinning) | 전단속도 ↑ → 겉보기 점도 ↓ | 고분자 용액, 펄프, 마요네즈 |
| **Dilatant** (shear-thickening) | 전단속도 ↑ → 겉보기 점도 ↑ | 녹말 현탁액, 유사 |
| Thixotropic | **시간**에 따라 점도 ↓ | 페인트 |
| Rheopectic | 시간에 따라 점도 ↑ | |

- **멱법칙 (Ostwald–de Waele)**: $`\tau = K'\left(\dfrac{du}{dy}\right)^{n'}`$ → $`n'<1`$ 유사가소성, $`n'=1`$ 뉴턴, $`n'>1`$ 팽창성
- 멱법칙 유체 Reynolds 수 (관): $`Re_n = 2^{3-n'}\left(\dfrac{n'}{3n'+1}\right)^{n'}\dfrac{D^{n'}\bar V^{2-n'}\rho}{K'}`$ (n'=1이면 일반 Re)

## 4. 난류와 Reynolds 수
```math
Re = \frac{D\bar V\rho}{\mu} = \frac{\text{관성력}}{\text{점성력}}
```
| 영역 (원관) | Re |
|---|---|
| 층류 | < 2,100 |
| 전이 | 2,100 ~ 4,000 |
| 난류 | > 4,000 |

- Reynolds 실험 (1883): 유속이 작으면 Δp ∝ 유속 (층류), 크면 Δp ∝ 유속^1.8~2 (난류)
- **난류**: wall turbulence (고체 벽과 접촉) / free turbulence (유속 다른 두 흐름 접촉)
- 에디는 큰 것 → 작은 것으로 에너지 전달, 가장 작은 에디에서 점성으로 열로 소산 (**viscous dissipation**)
- 순간 속도 = 시간 평균 + 변동: $`u_i = \bar u + u'_i`$, $`\overline{u'} = 0`$ (변동의 시간평균은 0). 측정은 Laser-Doppler anemometer

## 5. 경계층 (Boundary layer)
- 고체 표면에서 유속 0 (no-slip) → 영향받는 얇은 층. 바깥 경계 = 유속이 주흐름의 **99%** 되는 곳
- **평판**: 앞쪽은 층류 경계층 → 하류로 갈수록 두꺼워지며 난류로 전이
  - 층류 경계층 두께: $`Z_x \propto x^{0.5}`$ / 난류 발달 후: $`Z_x \propto x^{0.8}`$
  - 평판 Re: $`Re_x = \dfrac{x u_\infty\rho}{\mu}`$, 전이 $`Re_x \approx 10^5 \sim 3\times10^6`$
  - 난류 경계층 안에도 벽 쪽에 **점성 하층(viscous sublayer)**, **완충층(buffer layer)** 존재
- **원관 입구**: 경계층이 관 중심까지 자라면 → **완전발달흐름 (fully developed)**, 이후 속도분포 불변
  - 층류 전이길이: $`\dfrac{x_t}{D} = 0.05\,Re`$
  - 난류는 약 40~50D
- **경계층 분리**: 흐름에 수직인 평판 등 → 후류(wake)에 큰 에디 → **형태 마찰 (form friction)**, 에너지 손실 큼

## 시험 포인트
- Newton 점도 법칙의 "운동량 플럭스" 해석과 부호
- 기체 vs 액체 점도의 온도 의존 이유 (기체: 분자 운동 운동량 교환 / 액체: 분자간 인력)
- 비뉴턴 유체 분류 그래프 (τ vs du/dy)
- 층류 전이길이 $`x_t = 0.05\,Re\,D`$
