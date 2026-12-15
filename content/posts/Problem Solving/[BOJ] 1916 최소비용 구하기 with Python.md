---
author: ["Jxun-h"]
title: "[BOJ] 1916 최소비용 구하기 with Python"
date: "2026-12-15 21:38:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1916" target="_blank">BOJ 1916 최소비용 구하기</a>

<br>

### 💡 조건

1.  도시 N개와 버스 M개가 있다. 버스마다 **출발·도착 도시와 비용**이 주어진다.

2.  **A에서 B까지 가는 최소 비용**을 출력한다.

3.  N은 1,000, M은 100,000 이하이고 비용은 0 이상이다.

4.  **다익스트라, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
8
1 2 2
1 3 3
1 4 1
1 5 10
2 4 2
3 4 1
3 5 1
4 5 3
1 5
```

#### 실행결과 1

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  비용이 모두 0 이상이므로 **다익스트라**를 쓴다.

2.  우선순위 큐에서 비용이 가장 적은 도시를 꺼내고, 그 도시를 거치는 경로를 갱신한다.

    ```py
    for c, node in arr[n]:
        n_cost = cost + c
        if dist[node] > n_cost:
            dist[node] = n_cost
            heapq.heappush(q, (n_cost, node))
    ```

3.  이미 더 싼 값이 기록돼 있으면 건너뛴다.

4.  같은 도시 쌍에 버스가 여러 개 있을 수 있는데, **더 싼 쪽이 자연히 선택**된다.

5.  출발에서 도착까지 갈 수 있는 입력만 주어지므로 도달 불가 처리는 필요 없다.

6.  1753(최단경로)과 같은 틀이고, 묻는 것이 한 정점까지의 거리라는 점만 다르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

n, m = int(stdin.readline()), int(stdin.readline())
arr = [[] for _ in range(n + 1)]
for i in range(m):
    start, goal, cost = map(int, stdin.readline().split())
    arr[start].append((cost, goal))
dist = [int(1e9) for _ in range(n + 1)]


a, b = map(int, stdin.readline().split())


def djikstra():
    q = []
    heapq.heappush(q, (0, a))

    while q:
        cost, n = heapq.heappop(q)
        if dist[n] < cost:
            continue

        for c, node in arr[n]:
            n_cost = cost + c
            if dist[node] > n_cost:
                dist[node] = n_cost
                heapq.heappush(q, (n_cost, node))


djikstra()
print(dist[b])
```

<br>

### 💾 느낀점

앞서 푼 최단 경로 문제와 같은 구조라, 코드를 거의 그대로 쓸 수 있었다.
다익스트라는 틀이 정해져 있어서 한 번 정리해 두면 계속 재사용된다.
