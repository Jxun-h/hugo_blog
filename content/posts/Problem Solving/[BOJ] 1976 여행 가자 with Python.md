---
author: ["Jxun-h"]
title: "[BOJ] 1976 여행 가자 with Python"
date: "2026-12-15 21:45:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1976" target="_blank">BOJ 1976 여행 가자</a>

<br>

### 💡 조건

1.  도시 N개의 **연결 정보**가 인접 행렬로 주어진다.

2.  여행 계획에 포함된 도시들을 순서대로 방문할 수 있는지 판정한다.

3.  **중간에 다른 도시를 거쳐도** 되고, 같은 도시를 여러 번 방문해도 된다.

4.  가능하면 `YES`, 아니면 `NO` 를 출력한다.

5.  **분리 집합, 그래프 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3
0 1 0
1 0 1
0 1 0
1 2 3
```

#### 실행결과 1

```py
YES
```

<br>

### ⌨️ 문제 풀이

1.  거쳐 가도 되므로 **순서는 상관없다.**
    계획에 있는 도시들이 **모두 같은 덩어리에 속하는지**만 보면 된다.

2.  그래서 **유니온 파인드**로 연결된 도시들을 합쳐 둔다.

    ```py
    if data[j - 1] == 1:
        union_parent(parent, i, j)
    ```

3.  그다음 계획에 있는 도시들의 **대표가 모두 같은지** 확인한다.

4.  인접 행렬이라 N²만큼 읽는데, N이 200 이하라 부담이 없다.

5.  BFS나 DFS로 연결 요소를 구해도 되지만, **합치고 비교하는** 유니온 파인드가 더 짧다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a > b:
        parent[a] = b
    else:
        parent[b] = a


def solution(n, m):
    parent = [0] * (n + 1)

    for i in range(1, n + 1):
        parent[i] = i

    for i in range(1, n + 1):
        data = list(map(int, stdin.readline().split()))
        for j in range(1, n + 1):
            if data[j - 1] == 1:
                union_parent(parent, i, j)

    res = True
    plan = list(map(int, stdin.readline().split()))

    for i in range(m - 1):
        if find_parent(parent, plan[i]) != find_parent(parent, plan[i + 1]):
            res = False

    return "YES" if res else "NO"


print(solution(int(stdin.readline()), int(stdin.readline())))
```

<br>

### 💾 느낀점

"순서대로 방문"이라는 말에 경로를 찾으려 했는데, 거쳐 가도 된다는 조건이 문제를 연결 여부로 바꿔 놓았다.
조건 하나를 제대로 읽으면 탐색이 통째로 사라지는 전형적인 경우였다.
