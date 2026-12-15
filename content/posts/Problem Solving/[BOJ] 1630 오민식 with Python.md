---
author: ["Jxun-h"]
title: "[BOJ] 1630 오민식 with Python"
date: "2026-12-15 19:47:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1630" target="_blank">BOJ 1630 오민식</a>

<br>

### 💡 조건

1.  **1부터 N까지의 모든 자연수로 나누어떨어지는** 수 중 가장 작은 것을 구한다.

2.  그 값을 **987654321로 나눈 나머지**를 출력한다.

3.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
```

#### 실행결과 1

```py
2520
```

#### 예제 2

```py
1
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
3
```

#### 실행결과 3

```py
6
```

#### 예제 4

```py
1234
```

#### 실행결과 4

```py
411860547
```

<br>

### ⌨️ 문제 풀이

1.  구하는 값은 **1부터 N까지의 최소공배수**다.

2.  최소공배수는 **각 소수의 가장 높은 거듭제곱**을 곱한 값이다.
    예를 들어 N이 10이면 2³ × 3² × 5 × 7 = 2520이다.

3.  그래서 먼저 **에라토스테네스의 체**로 N 이하의 소수를 모두 구했다.

    ```py
    while i * temp <= n:
        prime_tf[i * temp] = 0
    ```

4.  소수 p마다 **N을 넘지 않는 가장 큰 p의 거듭제곱**을 구해 곱한다.

    ```py
    k = p
    while k * p <= n:
        k *= p
    ans = (ans * k) % mod
    ```

5.  곱할 때마다 나머지를 취해도 결과가 같다.
    최소공배수 자체는 엄청나게 커지므로 중간에 줄여 두는 편이 낫다.

6.  최소공배수를 `lcm` 으로 하나씩 누적하면 나머지를 중간에 취할 수 없다.
    나머지를 취한 값으로는 최대공약수를 올바로 구할 수 없기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
prime_tf = [1 for _ in range(n + 1)]
prime_tf[0], prime_tf[1] = 0, 0
prime_nums = []


def prime():
    for i in range(2, n + 1):
        if prime_tf[i] == 1:
            temp = 2
            prime_nums.append(i)
            while i * temp <= n:
                prime_tf[i * temp] = 0
                temp += 1


prime()
ans, mod = 1, 987654321

for p in prime_nums:
    if p > n:
        break
    k = p
    while k * p <= n:
        k *= p
    ans = (ans * k) % mod

print(ans)
```

<br>

### 💾 느낀점

최소공배수를 소인수의 최대 거듭제곱으로 분해해 두면 나머지를 중간에 취할 수 있게 된다는 점이 핵심이었다.
`lcm` 을 누적하는 방식으로는 왜 안 되는지 생각해 보는 것이 이 문제에서 가장 배울 만한 부분이었다.
