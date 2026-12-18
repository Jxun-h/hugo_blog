---
author: ["Jxun-h"]
title: "[BOJ] 2086 피보나치 수의 합 with Python"
date: "2026-12-18 11:46:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "분할 정복을 이용한 거듭제곱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2086" target="_blank">BOJ 2086 피보나치 수의 합</a>

<br>

### 💡 조건

1.  피보나치 수열(`F₁ = 1, F₂ = 1, Fₙ = Fₙ₋₁ + Fₙ₋₂`)에서 두 정수 **a, b**가 주어진다.

2.  **a번째 항부터 b번째 항까지의 합**을 `1,000,000,000` 으로 나눈 나머지를 출력한다.

3.  **수학, 분할 정복을 이용한 거듭제곱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 10
```

#### 실행결과 1

```py
139
```

#### 예제 2

```py
2 2
```

#### 실행결과 2

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  피보나치 수열의 부분합 성질에 의해 `F₁ + F₂ + ... + Fₙ = Fₙ₊₂ - 1` 이 성립한다.  
    따라서 `a` 항부터 `b` 항까지의 합은 `(F_{b+2} - 1) - (F_{a+1} - 1) = F_{b+2} - F_{a+1}` 이 된다.

2.  `a, b` 가 매우 클 수 있으므로 2×2 행렬 `[[1, 1], [1, 0]]` 의 거듭제곱을 분할 정복(`fib(n)`)으로 계산해 `O(log n)` 만에 `Fₙ mod 1,000,000,000` 을 구한다.

    ```py
    while n > 0:
        if n % 2 == 1:
            res = mat_mul(res, base)
        base = mat_mul(base, base)
        n //= 2
    ```

3.  두 항의 차가 음수가 되지 않도록 `MOD` 를 더해 `(fib(b + 2) - fib(a + 1) + MOD) % MOD` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

MOD = 1000000000

def mat_mul(A, B):
    return [
        [(A[0][0] * B[0][0] + A[0][1] * B[1][0]) % MOD, (A[0][0] * B[0][1] + A[0][1] * B[1][1]) % MOD],
        [(A[1][0] * B[0][0] + A[1][1] * B[1][0]) % MOD, (A[1][0] * B[0][1] + A[1][1] * B[1][1]) % MOD]
    ]

def fib(n):
    if n == 0:
        return 0
    res = [[1, 0], [0, 1]] 
    base = [[1, 1], [1, 0]]
    
    while n > 0:
        if n % 2 == 1:
            res = mat_mul(res, base)
        base = mat_mul(base, base)
        n //= 2
        
    return res[0][1]

a, b = map(int, stdin.readline().split())

ans = (fib(b + 2) - fib(a + 1) + MOD) % MOD
print(ans)
```

<br>

### 💾 느낀점

피보나치 부분합이 `F(n+2) - 1` 이라는 항등식을 떠올리면 구간 합도 항 두 개의 차로 바로 줄어든다.
행렬 거듭제곱과 모듈러 뺄셈 보정만 챙기면 큰 입력에서도 빠르게 계산된다.
