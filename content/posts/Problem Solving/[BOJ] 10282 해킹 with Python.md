---
author: ["Jxun-h"]
title: "[BOJ] 10282 해킹 with Python"
date: "2026-12-15 22:10:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10282" target="_blank">BOJ 10282 해킹</a>

<br>

### 💡 조건

1.  컴퓨터가 서로 **의존 관계**를 갖고, 의존하는 컴퓨터가 감염되면 일정 시간 뒤 자신도 감염된다.

2.  해킹당한 컴퓨터가 주어질 때, **감염되는 컴퓨터 수**와 **걸리는 시간**을 출력한다.

3.  **다익스트라, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 2 2
2 1 5
3 2 5
3 3 1
2 1 2
3 1 8
3 2 4
```

#### 실행결과 1

```py
2 5
3 6
```

<br>

### ⌨️ 문제 풀이

1.  감염이 퍼지는 시간은 **최단 경로**와 같다. 가중치가 양수이므로 **다익스트라**를 쓴다.

2.  의존 방향에 주의해야 한다.
    `a가 b에 의존` 하면 **b가 감염될 때 a가 감염**되므로 간선은 b → a다.

3.  시작 컴퓨터에서 모든 컴퓨터까지의 시간을 구한다.

    ```py
    if temp < dp[next_node]:
        dp[next_node] = temp
        heapq.heappush(q, (tc + time, next_node))
    ```

4.  도달한 컴퓨터의 수가 **감염 대수**이고, 그중 **가장 늦게 감염되는 시간**이 걸리는 시간이다.

5.  시작 컴퓨터 자신도 세어야 한다.

6.  도달하지 못한 컴퓨터는 초기값 그대로 남아 세지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq


def bfs(start, inf):
    q = []
    t = 0
    heapq.heappush(q, (t, start))
    dp = [inf for _ in range(n + 1)]
    dp[start] = 0

    while q:
        time, now = heapq.heappop(q)
        for tc, next_node in arr[now]:
            temp = tc + time
            if temp < dp[next_node]:
                dp[next_node] = temp
                heapq.heappush(q, (tc + time, next_node))

    return dp


for _ in range(int(stdin.readline())):
    n, d, c = map(int, stdin.readline().split())
    arr = [[] for _ in range(n + 1)]
    inf = int(1e9)
    for i in range(d):
        a, b, s = map(int, stdin.readline().split())
        arr[b].append((s, a))

    res = bfs(c, inf)
    max_ans, cnt = 0, 0
    for i in res:
        if i != inf:
            if max_ans < i:
                max_ans = i
            cnt += 1
    print(cnt, max_ans)
```

<br>

### 💾 느낀점

다익스트라를 쓰는 것보다 간선 방향을 반대로 넣어야 한다는 점에서 한 번 막혔다.
"a가 b에 의존한다"를 그래프로 옮길 때 화살표가 어느 쪽인지 문장으로 적어 보고 확인했다.
