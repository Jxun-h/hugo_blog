---
author: ["Jxun-h"]
title: "[BOJ] 1766 문제집 with Python"
date: "2026-12-15 21:31:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "위상 정렬", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1766" target="_blank">BOJ 1766 문제집</a>

<br>

### 💡 조건

1.  문제 N개를 푸는데, **먼저 풀어야 하는 문제**가 정해진 쌍이 있다.

2.  조건을 지키면서 **가능하면 쉬운 문제(번호가 작은 문제)부터** 푼다.

3.  푸는 순서를 출력한다.

4.  **위상 정렬, 우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 2
4 2
3 1
```

#### 실행결과 1

```py
3 1 4 2
```

<br>

### ⌨️ 문제 풀이

1.  순서 제약이 있으므로 **위상 정렬**이다.
    각 문제의 **선행 문제 개수(진입 차수)** 를 세어 둔다.

2.  보통의 위상 정렬은 큐를 쓰는데, 여기서는 **번호가 작은 것부터** 골라야 한다.
    그래서 큐 대신 **우선순위 큐**를 쓴다.

    ```py
    heapq.heappush(q, x)
    ...
    cur = heapq.heappop(q)
    ```

3.  꺼낸 문제를 풀면 그 뒤 문제들의 진입 차수를 줄이고, 0이 되면 큐에 넣는다.

4.  처음에는 진입 차수가 0인 문제를 모두 넣고 시작한다.

5.  큐를 쓰면 "먼저 들어온 것"이 나오지만, 우선순위 큐를 쓰면 **항상 가장 작은 번호**가 나온다.
    조건 3을 만족시키는 부분이 바로 여기다.

<br>

### 🖥 소스 코드

```py
import heapq
from sys import stdin
from collections import deque

n, m = map(int, stdin.readline().split())
graph = [[] for _ in range(n + 1)]
indegree = [0] * (n + 1)
nums = set()

for _ in range(m):
    a, b = map(int, stdin.readline().split())
    graph[a].append(b)
    indegree[b] += 1
    nums.add(a)


def solve():
    res = []
    q = []
    for x in range(1, n + 1):
        if indegree[x] == 0:
            heapq.heappush(q, x)

    while q:
        cur = heapq.heappop(q)
        res.append(cur)

        for k in graph[cur]:
            indegree[k] -= 1
            if indegree[k] == 0:
                heapq.heappush(q, k)
    return res


answer = solve()
print(*answer)
```

<br>

### 💾 느낀점

위상 정렬의 틀은 그대로 두고 자료구조만 큐에서 우선순위 큐로 바꾸면 되는 문제였다.
"가능하면 쉬운 것부터"라는 조건이 어디에 들어가는지 알고 나면 고칠 곳이 한 줄이다.
