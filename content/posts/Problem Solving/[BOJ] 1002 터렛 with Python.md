---
author: ["Jxun-h"]
title: "[BOJ] 1002 터렛 with Python"
date: "2026-12-15 19:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1002" target="_blank">BOJ 1002 터렛</a>

<br>

### 💡 조건

1.  두 점 (x1, y1), (x2, y2)와 각 점에서 목표까지의 거리 r1, r2가 주어진다.

2.  목표가 있을 수 있는 **좌표의 개수**를 출력한다.

3.  무수히 많으면 **-1** 을 출력한다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
0 0 13 40 0 37
0 0 3 0 7 4
1 1 1 1 1 5
```

#### 실행결과 1

```py
2
1
0
```

<br>

### ⌨️ 문제 풀이

1.  두 원의 **위치 관계**를 묻는 문제다. 교점의 개수가 곧 답이다.

2.  먼저 두 중심 사이의 거리 d를 구한다.

    ```py
    atob = sqrt((x1-x2)**2 + (y1-y2)**2)
    ```

3.  경우는 네 가지다.

    - 중심이 같고 반지름도 같으면 **두 원이 완전히 겹쳐** 무수히 많다 → -1
    - `d == r1 + r2` (바깥에서 접함) 또는 `d == |r1 - r2|` (안에서 접함) → 1
    - `|r1 - r2| < d < r1 + r2` → 2
    - 그 밖(너무 멀거나 한 원이 다른 원 안에 들어감) → 0

4.  경계를 **접하는 경우부터** 확인해야 한다.
    먼저 범위를 보면 접하는 경우가 그 안에 섞여 들어간다.

5.  거리를 제곱근으로 구하면 실수 비교가 되는데, 좌표가 정수라 이 문제에서는 통과했다.
    **양변을 제곱해 정수끼리 비교**하면 오차 걱정이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import sqrt

ipt = stdin.readline

num = int(ipt().rstrip())

for step in range(num):
    x1, y1, r1, x2, y2, r2 = ipt().split()
    x1, y1, r1, x2, y2, r2 = int(x1), int(y1), int(r1), int(x2), int(y2), int(r2)

    a = (x1-x2) ** 2
    b = (y1-y2) ** 2

    atob = sqrt(a+b)

    if atob == 0 and r1 == r2:
        print(-1)

    elif atob == abs(r1+r2) or atob == abs(r1-r2):
        print(1)

    elif abs(r1-r2) < atob < abs(r1+r2):
        print(2)

    else:
        print(0)
```

<br>

### 💾 느낀점

원의 위치 관계를 네 가지로 나누는 것 자체는 어렵지 않은데, 경계를 어느 쪽에 넣을지에서 헷갈렸다.
그림을 그려 가며 접하는 두 경우를 먼저 확인하도록 순서를 잡고 나서야 정리가 됐다.
