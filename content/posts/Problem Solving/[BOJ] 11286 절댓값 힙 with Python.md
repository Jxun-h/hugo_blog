---
author: ["Jxun-h"]
title: "[BOJ] 11286 절댓값 힙 with Python"
date: "2026-12-15 22:17:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11286" target="_blank">BOJ 11286 절댓값 힙</a>

<br>

### 💡 조건

1.  **절댓값 힙**을 구현한다.

2.  **절댓값이 가장 작은 값**을 출력하고 제거한다.
    같으면 **더 작은 수**를 출력한다.

3.  비어 있으면 0을 출력한다.

4.  **우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
18
1
-1
0
0
0
1
1
-1
-1
2
-2
0
0
0
0
0
0
0
```

#### 실행결과 1

```py
-1
1
0
-1
-1
1
1
-2
2
0
```

<br>

### ⌨️ 문제 풀이

1.  우선순위를 **(절댓값, 원래 값)** 쌍으로 두면 조건이 그대로 지켜진다.

    ```py
    heapq.heappush(q, (abs(n), n))
    ```

2.  힙은 쌍을 **앞에서부터 차례로** 비교하므로,
    절댓값이 같으면 원래 값이 작은 쪽이 먼저 나온다.

3.  꺼낼 때는 쌍의 **두 번째 값**을 출력한다.

4.  비교 기준을 직접 구현하지 않고 튜플로 넘기는 것이 핵심이다.

5.  비어 있을 때 0을 출력하는 처리만 따로 두면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq


q = []

for _ in range(int(stdin.readline())):
    n = int(stdin.readline())
    if n == 0:
        if q:
            print(heapq.heappop(q)[1])
        else:
            print(0)

    else:
        heapq.heappush(q, (abs(n), n))
```

<br>

### 💾 느낀점

정렬 기준이 둘인 문제에서 튜플을 쓰면 비교 함수를 짤 필요가 없다는 점이 잘 드러나는 문제였다.
"절댓값이 같으면 작은 수"라는 조건이 튜플 순서와 그대로 맞아떨어졌다.
