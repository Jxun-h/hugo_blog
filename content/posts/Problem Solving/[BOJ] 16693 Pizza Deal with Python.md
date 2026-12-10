---
author: ["Jxun-h"]
title: "[BOJ] 16693 Pizza Deal with Python"
date: "2026-12-10 09:45:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16693" target="_blank">BOJ 16693 Pizza Deal</a>

<br>

### 💡 조건

1.  피자 조각의 **넓이 A1과 가격 P1**, 원형 피자의 **반지름 R1과 가격 P2**가 주어진다.

2.  모든 값은 1000 이하의 양의 정수다.

3.  **1달러당 피자 양이 더 많은 쪽**을 고른다. 조각이면 `Slice of pizza`, 통피자면 `Whole pizza` 를 출력한다.

4.  두 선택의 가성비가 같은 경우는 주어지지 않는다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 4
7 9
```

#### 실행결과 1

```py
Whole pizza
```

#### 예제 2

```py
9 2
4 7
```

#### 실행결과 2

```py
Whole pizza
```

#### 예제 3

```py
841 108
8 606
```

#### 실행결과 3

```py
Slice of pizza
```

<br>

### ⌨️ 문제 풀이

1.  비교할 값은 **넓이당 가격**이다. 작을수록 이득이므로 두 값을 비교하면 된다.

2.  통피자의 넓이는 원의 넓이 `π × R1²` 이다.

    ```py
    print('Whole pizza' if p1/a1 > p2/(r1**2*pi) else 'Slice of pizza')
    ```

3.  조각의 넓이당 가격이 더 크면 조각이 손해이므로 통피자를 고른다.

4.  `math.pi` 를 그대로 쓰면 되고, 두 값이 같은 경우는 없다고 했으므로 등호를 따질 필요가 없다.

5.  가격당 넓이로 뒤집어 비교해도 결과는 같다. 어느 쪽으로 적든 부등호 방향만 맞추면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import pi
a1, p1 = map(int, stdin.readline().split())
r1, p2 = map(int, stdin.readline().split())
print('Whole pizza' if p1/a1 > p2/(r1**2*pi) else 'Slice of pizza')
```

<br>

### 💾 느낀점

비교할 값을 무엇으로 둘지만 정하면 한 줄로 끝나는 문제였다.
넓이당 가격과 가격당 넓이는 부등호가 뒤집히므로, 식을 적기 전에 어느 쪽인지 먼저 정하는 게 안전했다.
