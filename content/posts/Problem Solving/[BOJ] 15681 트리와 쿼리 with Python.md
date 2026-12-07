---
author: ["Jxun-h"]
title: "[BOJ] 15681 트리와 쿼리 with Python"
date: "2026-12-07 04:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DP", "DFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15681" target="_blank">BOJ 15681 트리와 쿼리</a>

<br>

### 💡 조건

1.  간선에 **가중치와 방향성이 없는** 임의의 루트 있는 트리가 주어진다.

2.  쿼리는 하나뿐이다. **정점 U를 루트로 하는 서브트리에 속한 정점의 수**를 출력한다.

3.  정점의 수 N은 2 이상 10<sup>5</sup> 이하, 쿼리의 수 Q도 10<sup>5</sup> 이하이다.

4.  루트의 번호 R이 함께 주어진다.

5.  **DP, DFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제

```py
9 5 3
1 3
4 3
5 4
5 6
6 7
2 3
9 6
6 8
5
4
8
```

#### 실행결과

```py
9
4
1
```

<br>

### ⌨️ 문제 풀이

1.  쿼리마다 매번 서브트리를 다시 세면 **한 번에 N, 전체로는 N × Q** 가 되어 감당이 안 된다.  
    서브트리 크기는 **한 번만 구해두면 쿼리는 그냥 꺼내 쓰면** 된다.

2.  어떤 정점의 서브트리 크기는 **자기 자신 1 + 모든 자식의 서브트리 크기의 합**이다.  
    자식 쪽이 먼저 구해져야 하므로 **DFS 로 내려갔다 올라오면서** 채운다.

    ```py
    count[x] = 1
    for i in graph[x]:
        if not count[i]:
            solve(i)
            count[x] += count[i]
    ```

3.  간선에 방향이 없으므로 **부모로 되돌아가지 않도록** 막아야 한다.  
    `count` 를 0으로 초기화해 두고, **아직 0인 정점만** 내려가면 방문 표시를 따로 둘 필요가 없다.

4.  루트 R에서 시작하면 트리 전체가 한 번에 채워진다.

5.  쿼리는 그냥 `count[U]` 를 출력하면 된다.

6.  정점이 10<sup>5</sup> 개라 트리가 한 줄로 늘어서면 재귀 깊이가 그만큼 깊어진다.  
    그래서 **재귀 한도를 크게 늘려** 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin,setrecursionlimit
setrecursionlimit(10 ** 9)

n, r, queue = map(int, stdin.readline().split())

graph = [[] for _ in range(n + 1)]
count = [0 for _ in range(n + 1)]
for _ in range(n - 1):
    a, b = map(int, stdin.readline().split())
    graph[a].append(b)
    graph[b].append(a)


def solve(x):
    count[x] = 1
    for i in graph[x]:
        if not count[i]:
            solve(i)
            count[x] += count[i]


solve(r)

for _ in range(queue):
    print(count[int(stdin.readline())])
```

<br>

### 💾 느낀점

1.  **한 번 구해두고 쿼리마다 꺼내 쓰는** 전형적인 전처리 문제였다.  
    쿼리가 많을 때는 거의 항상 이 방향이 맞다.

2.  `count` 배열 하나로 **방문 여부와 서브트리 크기를 같이 처리**한 게 깔끔했다.  
    0이면 아직 안 간 곳, 0이 아니면 이미 센 곳이 된다.

3.  [2533번 사회망 서비스](/posts/problem-solving/boj-2533-%EC%82%AC%ED%9A%8C%EB%A7%9D-%EC%84%9C%EB%B9%84%EC%8A%A4sns-with-python/)와 같은 트리 DFS 구조인데  
    이쪽이 훨씬 단순해서 트리 DP 의 기본형으로 삼기 좋은 것 같다.
