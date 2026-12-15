---
author: ["Jxun-h"]
title: "[BOJ] 1927 최소 힙 with Python"
date: "2026-12-15 21:38:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1927" target="_blank">BOJ 1927 최소 힙</a>

<br>

### 💡 조건

1.  **최소 힙**을 구현한다.

2.  자연수를 넣는 연산과, **가장 작은 값을 출력하고 제거**하는 연산을 처리한다.

3.  비어 있을 때 꺼내려 하면 **0** 을 출력한다.

4.  **우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
9
0
12345678
1
2
0
0
0
0
32
```

#### 실행결과 1

```py
0
1
2
12345678
0
```

<br>

### ⌨️ 문제 풀이

1.  파이썬의 `heapq` 가 바로 최소 힙이다.

2.  입력이 0이면 꺼내는 연산이고, 그 밖에는 넣는 연산이다.

    ```py
    if n == 0:
        if q:
            print(heapq.heappop(q))
        else:
            print(0)
    else:
        heapq.heappush(q, n)
    ```

3.  **비어 있는지 먼저 확인**하지 않으면 오류가 난다.

4.  넣고 꺼내는 데 각각 로그 시간이 들어, 연산이 많아도 충분히 빠르다.

5.  직접 구현한다면 배열로 완전 이진 트리를 만들고 **올리기·내리기**를 구현하면 된다.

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
            print(heapq.heappop(q))
        else:
            print(0)
    else:
        heapq.heappush(q, n)
        
```

<br>

### 💾 느낀점

라이브러리를 쓰면 몇 줄이지만, 힙이 어떤 연산을 로그 시간에 해 주는지 확인하기 좋은 문제였다.
비어 있을 때 0을 출력하라는 조건이 유일한 예외 처리였다.
