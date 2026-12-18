---
author: ["Jxun-h"]
title: "[BOJ] 2749 피보나치 수 3 with Python"
date: "2026-12-18 11:46:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "피사노 주기", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2749" target="_blank">BOJ 2749 피보나치 수 3</a>

<br>

### 💡 조건

1.  자연수 **n** (1 ≤ n ≤ 10¹⁸)이 주어진다.

2.  **n번째 피보나치 수**를 `1,000,000` 으로 나눈 나머지를 출력한다.

3.  **수학, 피사노 주기 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000
```

#### 실행결과 1

```py
228875
```

<br>

### ⌨️ 문제 풀이

1.  피보나치 수를 `M = 10^k` (`k > 2`)로 나눈 나머지는 **피사노 주기** `15 × 10^(k-1)` 마다 반복된다.  
    여기서는 `mod = 1,000,000 = 10^6` 이므로 주기는 `period = 1,500,000` 이다.

2.  한 주기 분량의 피보나치 나머지 배열 `a` 를 `0, 1` 부터 `period - 1` 까지 미리 구한다.

    ```py
    a = [0, 1]
    for i in range(2, period):
        a.append((a[-1] + a[-2]) % mod)

    print(a[n % period])
    ```

3.  `n` 이 10¹⁸까지 커도 주기 나머지 인덱스 `a[n % period]` 로 바로 답을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
mod = 1000000
period = 1500000  # 15 * 10^(6-1)

a = [0, 1]
for i in range(2, period):
    a.append((a[-1] + a[-2]) % mod)

print(a[n % period])
```

<br>

### 💾 느낀점

나누는 수가 `10^6` 일 때 피사노 주기가 `1,500,000` 이라는 성질을 쓰면 행렬 거듭제곱 없이도 단순 반복문으로 풀린다.
주기를 이용해 거대한 `n` 을 배열 범위 안으로 줄여 내는 점이 인상적이었다.
