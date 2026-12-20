핵심은 **스털링 공식 (1.5)의 오차 항 $O(1/k)$** 을 분자·분모의 세 팩토리얼에 각각 대입했을 때, $|j| \le n/2$ 조건 덕분에 **$j$ 가 상한식에서 완전히 사라지고 $n$ 만 남기 때문**입니다.

단계별로 정확하게 따져 보겠습니다.

---

### 1. 스털링 공식 (1.5)가 주는 오차의 형태

교재의 스털링 공식 (1.5)는 보통 오차 항까지 포함해 다음처럼 주어집니다.
$$k! = C_0 \, k^{k+1/2} e^{-k} \bigl(1 + \varepsilon_k\bigr), \qquad |\varepsilon_k| \le \frac{c_1}{k} \quad (\text{모든 } k \ge 1)$$
여기서 $c_1 > 0$ 은 $k$ 에 무관한 어떤 상수입니다.  
*(참고: 실제로는 $\varepsilon_k = \frac{1}{12k} + O\!\left(\frac{1}{k^2}\right)$ 이므로, 넉넉잡아 $c_1 = 1/6$ 같은 상수가 존재합니다. 사실 $e^{1/(12k+1)} < 1+\varepsilon_k < e^{1/(12k)}$ 도 성립합니다.)*

---

### 2. 양변의 비율에서 주항이 약분되고 오차 인자만 남음

식 (1.6)의 좌변을 $L$, 우변을 $R$ 이라 하고 $k = 2n,\; n+j,\; n-j$ 에 대해 위 식을 그대로 대입합니다.

$$L = \frac{C_0(2n)^{2n+1/2}e^{-2n}(1+\varepsilon_{2n})}{C_0(n+j)^{n+j+1/2}e^{-(n+j)}(1+\varepsilon_{n+j}) \cdot C_0(n-j)^{n-j+1/2}e^{-(n-j)}(1+\varepsilon_{n-j})} \cdot 2^{-2n}$$

오차 항 $(1+\varepsilon_k)$ 을 제외한 나머지 부분은 앞서 유도한 대로 **정확히 $R$ 과 일치**합니다. 따라서 양변의 비율은 아주 깔끔하게 오차 인자 세 개만 남습니다.

$$\frac{L}{R} = \frac{1 + \varepsilon_{2n}}{(1 + \varepsilon_{n+j})(1 + \varepsilon_{n-j})}$$

---

### 3. $|j| \le n/2$ 를 써서 세 오차 항을 모두 $n$ 으로 묶기

$|\varepsilon_k| \le \frac{c_1}{k}$ 에 세 숫자를 넣습니다.

1. $k = 2n$:
   $$|\varepsilon_{2n}| \le \frac{c_1}{2n}$$
2. $k = n + j$: $|j| \le n/2$ 이므로 $n + j \ge n/2$
   $$|\varepsilon_{n+j}| \le \frac{c_1}{n+j} \le \frac{c_1}{n/2} = \frac{2c_1}{n}$$
3. $k = n - j$: $|j| \le n/2$ 이므로 $n - j \ge n/2$
   $$|\varepsilon_{n-j}| \le \frac{c_1}{n-j} \le \frac{c_1}{n/2} = \frac{2c_1}{n}$$

이제 **$j$ 가 상한에서 완전히 사라지고** 세 오차 모두 $\text{상수}/n$ 꼴로 묶였습니다!

---

### 4. 비율이 $1$ 로부터 $c/n$ 이내에 있음을 확인하기

구해야 하는 값은 $\left|\dfrac{L}{R} - 1\right|$ 입니다. 통분해서 정리하면:

$$\frac{L}{R} - 1 = \frac{1 + \varepsilon_{2n} - (1 + \varepsilon_{n+j})(1 + \varepsilon_{n-j})}{(1 + \varepsilon_{n+j})(1 + \varepsilon_{n-j})} = \frac{\varepsilon_{2n} - \varepsilon_{n+j} - \varepsilon_{n-j} - \varepsilon_{n+j}\varepsilon_{n-j}}{(1 + \varepsilon_{n+j})(1 + \varepsilon_{n-j})}$$

이제 **$n$ 이 충분히 클 때**($n \ge 4c_1$)와 **작을 때**($1 \le n < 4c_1$)로 나누어 봅니다.

#### ① $n \ge 4c_1$ 인 경우
먼저 $|\varepsilon_{n \pm j}| \le \frac{2c_1}{n} \le \frac{2c_1}{4c_1} = \frac{1}{2}$ 이 성립합니다.

- **분모의 하한:** $1 + \varepsilon_{n \pm j} \ge 1 - \frac{1}{2} = \frac{1}{2}$ 이므로
  $$(1 + \varepsilon_{n+j})(1 + \varepsilon_{n-j}) \ge \frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$$

- **분자의 상한:** 삼각부등식과 $|\varepsilon_{n+j}\varepsilon_{n-j}| \le \frac{1}{2}\cdot\frac{2c_1}{n} = \frac{c_1}{n}$ 을 쓰면
  $$|\varepsilon_{2n} - \varepsilon_{n+j} - \varepsilon_{n-j} - \varepsilon_{n+j}\varepsilon_{n-j}| \le \frac{c_1}{2n} + \frac{2c_1}{n} + \frac{2c_1}{n} + \frac{c_1}{n} = \frac{5.5\,c_1}{n}$$

- **합치면:**
  $$\left|\frac{L}{R} - 1\right| \le \frac{5.5\,c_1 / n}{1/4} = \frac{22\,c_1}{n}$$

#### ② $1 \le n < 4c_1$ 인 경우 (유한 개 처리)
$n \ge 1$ 이고 $|j| \le n/2$ 인 정수 쌍 $(n, j)$ 는 $n \pm j \ge 1$ 이므로 $L$ 과 $R$ 이 모두 양의 유한한 값이며, $1 \le n < 4c_1$ 조건 아래에는 이런 쌍이 **유한 개**밖에 없습니다. 따라서
$$M = \max_{\substack{1 \le n < 4c_1 \\ |j| \le n/2}} n \left|\frac{L}{R} - 1\right|$$
은 유한한 상수입니다.

#### ③ 결론
$$c = \max(22\,c_1,\; M)$$
으로 잡으면, **모든 $n \ge 1$ 과 $|j| \le n/2$ 인 모든 정수 $j$ 에 대해 동시에**
$$\left|\frac{L}{R} - 1\right| \le \frac{c}{n}$$
즉, 양변의 비율 $\frac{L}{R}$ 이 구간 $\left[1 - \frac{c}{n},\; 1 + \frac{c}{n}\right]$ 안에 들어옵니다.

*(※ 만약 $c$ 를 **오직 $n \to \infty$ 일 때의 점근적 상수**로 생각하면 더 간단합니다. 실제로 $\varepsilon_k \approx \frac{1}{12k}$ 이므로*
$$\frac{L}{R} - 1 \approx \frac{1}{24n} - \frac{1}{12(n+j)} - \frac{1}{12(n-j)} = \frac{1}{24n} - \frac{n}{6(n^2 - j^2)}$$
*이고, $|j| \le n/2$ 에서 $\frac{3}{4}n^2 \le n^2 - j^2 \le n^2$ 이므로 이 값은 대략 $-\frac{13}{72n}$ ($|j| = n/2$ 일 때)에서 $-\frac{1}{8n}$ ($j = 0$ 일 때) 사이입니다. 즉 실제 상수 $c$ 는 대략 $0.2$ 정도로 아주 작습니다.)*

---

### 한 줄 요약
1. 스털링 공식 (1.5)의 오차 항이 $O(1/k)$ 이고,
2. $|j| \le n/2$ 가 세 값 $2n, n+j, n-j$ 를 모두 $\ge n/2$ 로 묶어 주며,
3. 세 오차 인자 $(1+\varepsilon_k)$ 를 곱하고 나누어도 **일차 항이 지배적**이므로 전체 상대오차가 $O(1/n)$, 즉 $c/n$ 이내로 통제되는 것입니다.

*(참고로 "분자에서 상수 $c_1$ 이 $22c_1$ 으로 커졌다"는 부분은 증명의 편의를 위해 아주 넉넉하게 잡은 상계이며, 문장에서는 그런 상수 $c$ 가 **"존재한다"** 는 것만 필요하므로 숫자의 크기는 중요하지 않습니다.)*