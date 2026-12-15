---
author: ["Jxun-h"]
title: "[BOJ] 11279 최대 힙 with Python"
date: "2026-12-15 22:17:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11279" target="_blank">BOJ 11279 최대 힙</a>

<br>

### 💡 조건

1.  **최대 힙**을 구현한다.

2.  자연수를 넣는 연산과, **가장 큰 값을 출력하고 제거**하는 연산을 처리한다.

3.  비어 있을 때 꺼내려 하면 **0** 을 출력한다.

4.  **우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13
0
1
2
0
0
3
2
1
0
0
0
0
0
```

#### 실행결과 1

```py
0
2
1
3
2
1
0
0
```

<br>

### ⌨️ 문제 풀이

1.  파이썬의 `heapq` 는 **최소 힙**뿐이다.
    최대 힙은 **부호를 뒤집어** 넣고 꺼낼 때 다시 뒤집으면 된다.

    ```py
    heapq.heappush(q, -x)
    ...
    print(heapq.heappop(q) * -1)
    ```

2.  입력이 0이면 꺼내는 연산이고, 비어 있으면 0을 출력한다.

3.  1927(최소 힙)과 짝이 되는 문제로, 부호를 뒤집는 한 줄만 다르다.

4.  제출한 코드는 0일 때도 `heappush(q, -x)` 를 호출하는데,
    0을 넣는 것이라 꺼낼 때 영향이 없도록 되어 있다.
    조건 안쪽으로 옮기는 편이 의도가 분명하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

q = []


for i in range(int(stdin.readline())):
    x = int(stdin.readline())
    if x == 0:
        if not q:
            print(0)
        else:
            print(heapq.heappop(q) * -1)

    heapq.heappush(q, -x)
```

<br>

### 💾 느낀점

최대 힙이 없는 언어에서 부호를 뒤집는 요령은 이제 반사적으로 쓰게 된다.
0을 넣는 경로가 남아 있는 것이 눈에 띄어, 조건을 어디에 두는지가 읽기에 영향을 준다는 걸 느꼈다.
