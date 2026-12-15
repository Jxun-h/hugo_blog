---
author: ["Jxun-h"]
title: "[BOJ] 2407 조합 with Python"
date: "2026-12-15 20:21:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "조합론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2407" target="_blank">BOJ 2407 조합</a>

<br>

### 💡 조건

1.  **nCm**(조합)의 값을 출력한다.

2.  n과 m은 모두 100 이하다.

3.  **수학, 조합론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
100 6
```

#### 실행결과 1

```py
1192052400
```

<br>

### ⌨️ 문제 풀이

1.  조합은 `n! / (m! × (n-m)!)` 이다.

    ```py
    print(int(math.factorial(n) // (math.factorial(abs(n - m)) * math.factorial(m))))
    ```

2.  n이 100이면 100!은 **158자리**나 되는 큰 수다.
    파이썬은 정수 자릿수 제한이 없어 그대로 계산된다.

3.  다른 언어라면 큰 수 연산을 직접 구현하거나,
    **파스칼의 삼각형**으로 덧셈만 써서 구해야 한다.

4.  나눗셈이 항상 떨어지므로 `//` 로 정수를 유지했다.

5.  `math.comb(n, m)` 을 쓰면 한 번에 구할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math
n, m = map(int, stdin.readline().split())
print(int(math.factorial(n) // (math.factorial(abs(n - m)) * math.factorial(m))))
```

<br>

### 💾 느낀점

조합 계산이 큰 수 문제가 되는 전형적인 경우인데, 파이썬에서는 팩토리얼을 그대로 쓰면 된다.
덧셈만으로 구하는 파스칼의 삼각형 방식도 있다는 점은 다른 언어로 옮길 때를 위해 적어 두었다.
