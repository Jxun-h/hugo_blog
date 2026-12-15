---
author: ["Jxun-h"]
title: "[BOJ] 1297 TV 크기 with Python"
date: "2026-12-15 21:18:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1297" target="_blank">BOJ 1297 TV 크기</a>

<br>

### 💡 조건

1.  TV의 **대각선 길이 D**와 **높이:너비 비율 H:W**가 주어진다.

2.  실제 **높이와 너비**를 출력한다. 소수점 아래는 버린다.

3.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
52 9 16
```

#### 실행결과 1

```py
25 45
```

#### 예제 2

```py
7 2 3
```

#### 실행결과 2

```py
3 5
```

#### 예제 3

```py
13 7 10
```

#### 실행결과 3

```py
7 10
```

#### 예제 4

```py
7 32 47
```

#### 실행결과 4

```py
3 5
```

<br>

### ⌨️ 문제 풀이

1.  높이와 너비를 `H×k`, `W×k` 로 두면 대각선은 `k × √(H² + W²)` 다.

2.  그래서 비율의 대각선 `√(H² + W²)` 로 D를 나누면 배율 k가 나온다.

    ```py
    k = math.sqrt(h**2 + w**2)
    print(int(h * d / k), int(w * d / k))
    ```

3.  높이와 너비에 각각 배율을 곱하고 **소수점을 버린다.**

4.  `int()` 는 0 방향으로 자르는데, 값이 양수라 내림과 같다.

5.  제곱근을 쓰므로 실수 오차가 걱정되지만, 버림까지 하면 이 문제의 범위에서는 결과가 흔들리지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import math
d, h, w = map(float, stdin.readline().split())

k = math.sqrt(h**2 + w**2)
print(int(h * d / k), int(w * d / k))
```

<br>

### 💾 느낀점

비율을 배율로 바꾸는 과정만 세우면 피타고라스 한 번으로 끝나는 문제였다.
버림 때문에 오차가 답을 바꾸지 않을지 한 번 확인하고 넘어갔다.
