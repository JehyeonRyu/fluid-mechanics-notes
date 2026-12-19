# Ch4-1. 연속 방정식과 Navier–Stokes 식 (미분 수지)

> 강의자료 4+5, 6 · 교재 McCabe Ch.4 (+ BSL Ch.3 스타일 유도)

## 1. 질량 수지 → 연속 방정식
고정된 미소 부피 $`\Delta x\Delta y\Delta z`$ 에서 **도입 − 배출 = 축적**:

```math
\left[(\rho u)_x - (\rho u)_{x+\Delta x}\right]\Delta y\Delta z + \left[(\rho v)_y - (\rho v)_{y+\Delta y}\right]\Delta x\Delta z + \left[(\rho w)_z - (\rho w)_{z+\Delta z}\right]\Delta x\Delta y = \Delta x\Delta y\Delta z\,\frac{\partial\rho}{\partial t}
```

부피로 나누고 극한:

```math
\frac{\partial\rho}{\partial t} = -\left(\frac{\partial\rho u}{\partial x} + \frac{\partial\rho v}{\partial y} + \frac{\partial\rho w}{\partial z}\right) = -(\nabla\cdot\rho\mathbf V)
```

- 풀어서 쓰면 $`\dfrac{D\rho}{Dt} = -\rho(\nabla\cdot\mathbf V)`$
- **실질도함수** $`\dfrac{D}{Dt} = \dfrac{\partial}{\partial t} + u\dfrac{\partial}{\partial x} + v\dfrac{\partial}{\partial y} + w\dfrac{\partial}{\partial z}`$ : 유체와 **함께 움직이며** 본 변화율 ($`\partial/\partial t`$ 는 고정 지점)
- **비압축성** ($`\rho`$ 일정): $`\nabla\cdot\mathbf V = \dfrac{\partial u}{\partial x} + \dfrac{\partial v}{\partial y} + \dfrac{\partial w}{\partial z} = 0`$

### 거시적 연속식 (stream tube)
```math
\dot m = \rho_a\bar V_aS_a = \rho_b\bar V_bS_b \quad\Rightarrow\quad \frac{\bar V_a}{\bar V_b} = \left(\frac{D_b}{D_a}\right)^2 \ (\rho\ \text{일정, 원관})
```
- 평균유속 $`\bar V = \dfrac{1}{S}\int_S u\,dS = q/S`$
- **질량속도 (mass velocity)** $`G = \bar V\rho = \dot m/S`$ : 단면적이 일정하면 정상상태에서 온도·압력이 변해도 **G는 일정** → 압축성 유체에서 유용

## 2. 운동량 수지
**축적 = 도입 − 배출 + 작용하는 힘** (운동량은 벡터 → 방향별로)

x-운동량이 들어오고 나가는 두 경로:
1. **대류** (벌크 흐름): 플럭스 $`\rho u\,u`$, $`\rho v\,u`$, $`\rho w\,u`$
2. **분자 전달** (점성, 속도구배): 플럭스 $`\tau_{xx}`$, $`\tau_{yx}`$, $`\tau_{zx}`$
3. 힘: 압력 $`-\partial p/\partial x`$, 중력 $`\rho g_x`$

- $`\tau_{yx}`$ : **y 면**에 작용하는 **x 방향** 응력 (= y 방향으로 흐르는 x-운동량 플럭스)
- $`\tau_{xx}`$ : 수직 응력 (normal stress)

연속식을 이용해 정리하면 (x 성분):

```math
\rho\frac{Du}{Dt} = -\frac{\partial p}{\partial x} - \left(\frac{\partial\tau_{xx}}{\partial x} + \frac{\partial\tau_{yx}}{\partial y} + \frac{\partial\tau_{zx}}{\partial z}\right) + \rho g_x
```

벡터형 (Cauchy 운동방정식):

```math
\rho\frac{D\mathbf V}{Dt} = -\nabla p - [\nabla\cdot\boldsymbol\tau] + \rho\mathbf g
```

## 3. 뉴턴 유체의 응력 (BSL 부호)
```math
\tau_{xx} = -2\mu\frac{\partial u}{\partial x} + \frac{2}{3}\mu(\nabla\cdot\mathbf V), \qquad \tau_{xy} = \tau_{yx} = -\mu\left(\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x}\right)
```
(yy, zz, yz, zx 도 같은 꼴, 응력 텐서는 **대칭**)

## 4. Navier–Stokes 식 (ρ, μ 일정)
위 응력을 대입하고 $`\nabla\cdot\mathbf V = 0`$ 을 쓰면:

```math
\rho\left(\frac{\partial u}{\partial t} + u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} + w\frac{\partial u}{\partial z}\right) = -\frac{\partial p}{\partial x} + \mu\left(\frac{\partial^2u}{\partial x^2} + \frac{\partial^2u}{\partial y^2} + \frac{\partial^2u}{\partial z^2}\right) + \rho g_x
```

```math
\rho\frac{D\mathbf V}{Dt} = -\nabla p + \mu\nabla^2\mathbf V + \rho\mathbf g
```

- **Euler 식** ($`\mu = 0`$): $`\rho\dfrac{D\mathbf V}{Dt} = -\nabla p + \rho\mathbf g`$ → Bernoulli 식의 출발점 ([Ch4-2](ch05-macroscopic-balances-bernoulli.md))

## 5. N–S 식 푸는 순서 (예제 공통)
1. 흐름 방향 하나만 살아있는지 확인 (나머지 속도 성분 = 0)
2. 연속식 → 흐름 방향 미분 = 0 (완전발달)
3. 정상상태 → $`\partial/\partial t = 0`$, 대류항 소거
4. 남는 것: $`0 = -\dfrac{dp}{dx} + \mu\dfrac{d^2u}{dy^2} + \rho g_x`$ → 두 번 적분
5. 경계조건: 고체 벽 **no-slip** (벽 속도와 같음), 자유표면 **전단 0** ($`du/dy = 0`$)

## 6. 강의 예제
| 예제 | 상황 | 결과 |
|---|---|---|
| 4.3 | 간격 B 수직 평판, 왼쪽 고정·오른쪽이 $`v_0`$ 로 위로 | 압력구배가 중력과 균형이면 $`v = v_0\,x/B`$ (선형) |
| 2 (Couette) | 위 판 V로 이동, 아래 판 고정, 간격 h, 압력구배 0 | $`u = V\,y/h`$, $`\tau = \mu V/h`$ → $`\mu = \dfrac{F_s\,h}{A\,V}`$ (점도계 원리) |
| 3 (낙하 액막) | 수직 고정벽 따라 두께 h 기름막이 아래로, 압력구배 0 | 벽에서 x: $`w = \dfrac{\rho g}{\mu}\left(hx - \dfrac{x^2}{2}\right)`$ (아래 방향 +), 벽 전단응력 크기 $`\tau_w = \rho g h`$ |
| 4 (코팅) | 필름을 경사각 θ 로 속도 U로 끌어올림, 코팅막 두께 h | 필름 면에서 y: $`v = U - \dfrac{\rho g\sin\theta}{\mu}\left(hy - \dfrac{y^2}{2}\right)`$ (위쪽 +) |

> 예제 3·4는 BSL 2.2절 "falling film"과 같은 문제. 경시대회에선 여기서 **평균유속·막두께·유량**까지 묻는 경우가 많음:
> 수직 낙하막 $`\langle v\rangle = \dfrac{\rho g h^2}{3\mu}`$, $`v_{max} = \dfrac{3}{2}\langle v\rangle`$, 폭 W당 유량 $`Q = \dfrac{\rho g W h^3}{3\mu}`$

## 시험 포인트
- 연속식 유도 (미소 부피, 극한)
- $`D/Dt`$ vs $`\partial/\partial t`$ 의미 차이
- N–S 식에서 각 항의 물리적 의미 (관성 = 압력 + 점성 + 중력)
- 경계조건 두 가지 (no-slip, free surface)
