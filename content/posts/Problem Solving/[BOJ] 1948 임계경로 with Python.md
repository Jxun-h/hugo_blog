---
author: ["Jxun-h"]
title: "[BOJ] 1948 임계경로 with Python"
date: "2026-12-15 21:38:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "위상 정렬", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1948" target="_blank">BOJ 1948 임계경로</a>

<br>

### 💡 조건

1.  방향 그래프에서 출발 도시에서 도착 도시까지 가는 **가장 오래 걸리는 경로**의 시간을 구한다.

2.  그 경로에 포함되는 **도로의 개수**도 함께 출력한다.

3.  **위상 정렬, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
9
1 2 4
1 3 2
1 4 3
2 6 3
2 7 5
3 5 1
4 6 4
5 6 2
6 7 5
1 7
```

#### 실행결과 1

```py
12
5
```

<br>

### ⌨️ 문제 풀이

1.  사이클이 없는 방향 그래프이므로 **위상 정렬** 순서로 처리하면 된다.

2.  진입 차수가 0인 도시부터 꺼내며, 각 도시까지 **걸리는 최대 시간**을 갱신한다.

3.  도착 도시의 값이 곧 가장 오래 걸리는 시간이다.

4.  도로의 개수는 **거꾸로 되짚어** 센다.
    도착 도시에서 시작해, **시간 차이가 도로 길이와 정확히 맞는** 선행 도시만 따라 올라간다.

5.  그래야 **가장 오래 걸리는 경로 위에 있는 도로**만 세어진다.
    이를 위해 역방향 그래프를 함께 만들어 두었다.

6.  같은 도시를 여러 번 세지 않도록 방문 표시를 해야 한다.

<br>

### 🖥 소스 코드

```py
import sys
from collections import deque

input = sys.stdin.readline

N = int(input())    
M = int(input())    

time = [0] * (N+1)
in_degree = [0] * (N+1)
graph = [[] for _ in range(N+1)]
bgraph = [[] for _ in range(N+1)]    
cnt = [[] for _ in range(N+1)]

for _ in range(M):
    a, b, c = map(int, input().split())
    graph[a].append((c, b))
    bgraph[b].append(a)
    in_degree[b] += 1

src, dst = map(int, input().split())

q = deque([])
q.append(src)

while q:
    now = q.popleft()
    for i in graph[now]:
        in_degree[i[1]] -= 1
        if time[i[1]] < time[now] + i[0]:
            time[i[1]] = time[now] + i[0]
            cnt[i[1]] = [now]
        elif time[i[1]] == time[now] + i[0]:
            cnt[i[1]].append(now)

        if in_degree[i[1]] == 0:
            q.append(i[1])

q = deque([dst])
route = set()
while q:
    now = q.popleft()
    for x in cnt[now]:
        if (now, x) not in route:
            route.add((now, x))
            q.append(x)

print(time[dst])
print(len(route))
```

<br>

### 💾 느낀점

최장 경로를 구하는 것까지는 위상 정렬로 쉽게 되는데, 경로 위의 간선 수를 세는 부분이 까다로웠다.
역방향으로 되짚으며 "시간 차이가 딱 맞는 간선"만 고르는 방법을 알고 나서 정리가 됐다.
