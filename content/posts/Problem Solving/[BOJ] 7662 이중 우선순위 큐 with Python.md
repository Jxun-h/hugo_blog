---
author: ["Jxun-h"]
title: "[BOJ] 7662 이중 우선순위 큐 with Python"
date: "2026-12-15 22:10:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7662" target="_blank">BOJ 7662 이중 우선순위 큐</a>

<br>

### 💡 조건

1.  **이중 우선순위 큐**를 구현한다.

2.  `I n` 은 n을 넣고, `D 1` 은 최댓값을, `D -1` 은 최솟값을 삭제한다.

3.  연산이 끝난 뒤 **최댓값과 최솟값**을 출력하고, 비어 있으면 `EMPTY` 를 출력한다.

4.  **우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
7
I 16
I -5643
D -1
D 1
D 1
I 123
D -1
9
I -45
I 653
D 1
I -642
I 45
I 97
D 1
D -1
I 333
```

#### 실행결과 1

```py
EMPTY
333 -45
```

<br>

### ⌨️ 문제 풀이

1.  최댓값과 최솟값을 모두 빠르게 꺼내야 하므로 **힙 두 개**를 쓴다.
    하나는 최소 힙, 하나는 **부호를 뒤집은** 최대 힙이다.

2.  문제는 한쪽에서 지운 값이 **다른 쪽에는 남아 있다**는 점이다.

3.  그래서 **삽입 순서를 함께 저장**하고, 지워졌는지 표시하는 배열을 둔다.

    ```py
    heapq.heappush(min_q, (num, i))
    heapq.heappush(max_q, (num * -1, i))
    ```

4.  꺼낼 때 **이미 지워진 원소면 버리고** 다음 것을 본다.

    ```py
    while max_q and not visited[max_q[0][1]]:
        heapq.heappop(max_q)
    ```

5.  이렇게 하면 두 힙이 서로 어긋나도 올바른 값을 꺼낼 수 있다.

6.  마지막에 양쪽에서 유효한 값을 찾아 출력하고, 없으면 EMPTY다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

for _ in range(int(stdin.readline())):
    min_q, max_q, visited = [], [], [True] * 1_000_001

    for i in range(int(stdin.readline())):
        c, num = stdin.readline().rstrip().split()
        num = int(num)
        if c == 'I':
            heapq.heappush(min_q, (num, i))
            heapq.heappush(max_q, (num * -1, i))

        else:
            if num == 1:
                while max_q and not visited[max_q[0][1]]:
                    heapq.heappop(max_q)
                if max_q:
                    visited[max_q[0][1]] = False
                    heapq.heappop(max_q)
            else:
                while min_q and not visited[min_q[0][1]]:
                    heapq.heappop(min_q)
                if min_q:
                    visited[min_q[0][1]] = False
                    heapq.heappop(min_q)

    while min_q and not visited[min_q[0][1]]:
        heapq.heappop(min_q)

    while max_q and not visited[max_q[0][1]]:
        heapq.heappop(max_q)

    if min_q and max_q:
        print(max_q[0][0] * -1, min_q[0][0])
    else:
        print('EMPTY')
```

<br>

### 💾 느낀점

힙 두 개를 쓰는 것까지는 쉬운데, 한쪽에서 지운 것을 다른 쪽에서 어떻게 거를지가 핵심이었다.
"지워졌다는 표시를 두고 꺼낼 때 거른다"는 방식은 다른 문제에서도 쓸 수 있는 요령이다.
