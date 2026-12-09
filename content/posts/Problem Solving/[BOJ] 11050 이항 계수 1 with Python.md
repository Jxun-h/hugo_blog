---
author: ["Jxun-h"]
title: "[BOJ] 11050 이항 계수 1 with Python"
date: "2026-12-09 17:00:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11050" target="_blank">BOJ 11050 이항 계수 1</a>

<br>

### 💡 조건

1.  자연수 N과 정수 K가 주어진다. (1 ≤ N ≤ 10, 0 ≤ K ≤ N)

2.  **이항 계수** <sub>N</sub>C<sub>K</sub> 를 출력한다.

3.  이항 계수는 `N! ÷ (K! × (N-K)!)` 로 구할 수 있다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 2
```

#### 실행결과 1

```py
10
```

<br>

### ⌨️ 문제 풀이

1.  N이 10 이하라 **정의 그대로 팩토리얼을 계산해도** 충분하다.

2.  팩토리얼은 `math` 모듈의 것을 그대로 썼다.

    ```py
    from math import factorial
    print(factorial(n) // (factorial(k) * factorial((n - k))))
    ```

3.  결과가 항상 정수이므로 `/` 가 아니라 `//` 로 나눠 실수 오차를 피했다.

4.  K가 0 이상 N 이하라는 조건이 있지만, 그 범위를 벗어나면 0을 출력하도록 분기를 하나 더 두었다.

5.  N이 커지는 문제였다면 파스칼의 삼각형으로 쌓아 올리는 쪽이 맞지만, 여기서는 그럴 필요가 없다.

<br>

### 🖥 소스 코드

```py
from math import factorial
from sys import stdin

n, k = map(int, stdin.readline().split())

if 0 <= k <= n:
    print(factorial(n) // (factorial(k) * factorial((n - k))))
elif k < 0 or k > n:
    print(0)
```

<br>

### 💾 느낀점

이항 계수를 정의대로 계산하는 문제였다. 범위가 작아 팩토리얼을 바로 써도 되는 조건인지 먼저 확인하는 게 중요했다.
나눗셈에서 `//` 를 쓰는 습관이 이런 문제에서 그대로 도움이 된다.
