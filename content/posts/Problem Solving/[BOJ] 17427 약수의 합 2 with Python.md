---
author: ["Jxun-h"]
title: "[BOJ] 17427 약수의 합 2 with Python"
date: "2026-12-15 20:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "누적 합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/17427" target="_blank">BOJ 17427 약수의 합 2</a>

<br>

### 💡 조건

1.  f(A)는 **A의 모든 약수의 합**, g(x)는 **1부터 x까지 f값의 합**이다.

2.  N이 주어질 때 **g(N)** 을 출력한다.

3.  N은 1,000,000 이하이고, **질의는 한 번**이다.

4.  **수학, 누적 합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
10
```

#### 실행결과 3

```py
87
```

#### 예제 4

```py
70
```

#### 실행결과 4

```py
4065
```

<br>

### ⌨️ 문제 풀이

1.  17425와 같은 문제인데 **질의가 하나**뿐이다.

2.  약수의 합은 거꾸로 세는 쪽이 빠르다.
    각 수 i를 **자신의 배수들에 더해** 주면 한 번에 모든 f값이 채워진다.

    ```py
    while i * j <= n:
        dp[i * j] += i
        j += 1
    ```

3.  그다음 앞에서부터 더해 누적 합을 만들고 `s[n]` 을 출력한다.

4.  질의가 하나라면 누적 합 배열까지 만들지 않고 **더하면서 바로 합산**해도 된다.

5.  더 줄이려면 `g(N) = Σ i × (N // i)` 로 보고 i만 훑는 방법도 있다.
    i가 몫이 같은 구간으로 묶이기 때문이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

inf = int(1e6)
dp = [1 for _ in range(inf + 1)]
s = [0 for _ in range(inf + 1)]

n = int(stdin.readline())

for i in range(2, n + 1):
    j = 1

    while i * j <= n:
        dp[i * j] += i
        j += 1


for i in range(1, n + 1):
    s[i] = s[i - 1] + dp[i]

print(s[n])
```

<br>

### 💾 느낀점

같은 문제의 단일 질의 버전이라, 앞서 만든 코드를 그대로 쓰되 범위를 N으로 줄였다.
질의 수에 따라 전처리를 어디까지 할지 달라진다는 점이 두 문제를 나란히 보면 분명해진다.
