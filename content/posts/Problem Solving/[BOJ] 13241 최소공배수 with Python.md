---
author: ["Jxun-h"]
title: "[BOJ] 13241 최소공배수 with Python"
date: "2026-12-15 19:21:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13241" target="_blank">BOJ 13241 최소공배수</a>

<br>

### 💡 조건

1.  두 정수 A, B가 주어진다.

2.  **최소공배수**를 출력한다.

3.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
3 5
```

#### 실행결과 2

```py
15
```

#### 예제 3

```py
1 123
```

#### 실행결과 3

```py
123
```

#### 예제 4

```py
121 199
```

#### 실행결과 4

```py
24079
```

<br>

### ⌨️ 문제 풀이

1.  파이썬 3.9부터는 `math.lcm` 이 있어 바로 구할 수 있다.

    ```py
    from math import lcm
    print(lcm(a, b))
    ```

2.  직접 구하려면 **최대공약수를 먼저 구해** `a * b // gcd(a, b)` 로 계산한다.

3.  **곱한 뒤 나누는 순서**를 지켜야 한다. 먼저 나누면 소수점이 생기거나 값이 깎인다.

4.  최대공약수는 유클리드 호제법으로 구한다. `math.gcd` 도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import lcm
a, b = map(int, stdin.readline().split())
print(lcm(a, b))
```

<br>

### 💾 느낀점

표준 라이브러리에 있는 함수를 쓰면 한 줄이지만, 최소공배수와 최대공약수의 관계는 알고 있어야 하는 내용이다.
곱한 뒤 나눈다는 순서는 다른 문제에서도 반복해서 나오는 주의점이다.
