---
author: ["Jxun-h"]
title: "[BOJ] 1956 운동 with Python"
date: "2026-12-15 21:38:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "플로이드-워셜", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1956" target="_blank">BOJ 1956 운동</a>

<br>

### 💡 조건

1.  일방통행 도로로 이루어진 마을에서 **사이클**을 찾는다.

2.  사이클을 이루는 도로 길이의 **합이 최소**인 것을 출력한다.

3.  사이클이 없으면 **-1** 을 출력한다. 마을은 400개 이하다.

4.  **플로이드-워셜, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
1 2 1
3 2 1
1 3 5
2 3 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  마을이 400개 이하라 **모든 쌍의 최단 거리**를 구해도 된다. **플로이드-워셜**을 쓴다.

    ```py
    for k in range(1, n + 1):
        for x in range(1, n + 1):
            for y in range(1, n + 1):
                graph[x][y] = min(graph[x][y], graph[x][k] + graph[k][y])
    ```

2.  거쳐 가는 정점 k를 가장 바깥 반복에 두는 것이 중요하다. 순서가 바뀌면 틀린다.

3.  계산이 끝나면 **`graph[i][i]`** 가 i에서 출발해 i로 돌아오는 최단 거리,
    즉 **i를 지나는 가장 짧은 사이클**이다.

4.  모든 i에 대해 그 값 중 최솟값이 답이다.

5.  초기값이 그대로면 사이클이 없는 것이므로 -1을 출력한다.

6.  400³은 6,400만 번이라 파이썬에서는 빠듯하지만 통과하는 범위다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

inf = int(1e9)
n, m = map(int, stdin.readline().split())
graph = [[inf] * (n + 1) for _ in range(n + 1)]
for _ in range(m):
    a, b, c = map(int, stdin.readline().split())
    graph[a][b] = c


for k in range(1, n + 1):
    for x in range(1, n + 1):
        for y in range(1, n + 1):
            graph[x][y] = min(graph[x][y], graph[x][k] + graph[k][y])


ans = inf
for i in range(1, n + 1):
    ans = min(graph[i][i], ans)

print(-1 if ans == inf else ans)
```

<br>

### 💾 느낀점

"자기 자신으로 돌아오는 최단 거리"가 곧 사이클이라는 해석이 이 문제의 핵심이었다.
플로이드-워셜의 삼중 반복에서 k를 바깥에 두어야 하는 이유도 다시 확인하고 넘어갔다.
