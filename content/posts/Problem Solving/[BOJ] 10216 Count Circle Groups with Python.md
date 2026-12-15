---
author: ["Jxun-h"]
title: "[BOJ] 10216 Count Circle Groups with Python"
date: "2026-12-15 22:10:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10216" target="_blank">BOJ 10216 Count Circle Groups</a>

<br>

### 💡 조건

1.  평면에 진영 N개가 있고, 각 진영은 **반지름 R의 통신 영역**을 가진다.

2.  두 영역이 **닿거나 겹치면** 직접 통신이 가능하고, 간접적으로도 이어지면 같은 그룹이다.

3.  그룹의 개수를 출력한다.

4.  **분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2
0 0 1
1 0 1
3
0 0 1
2 0 1
10 0 5
```

#### 실행결과 1

```py
1
2
```

<br>

### ⌨️ 문제 풀이

1.  두 영역이 닿는 조건은 **중심 거리 ≤ 두 반지름의 합**이다.

2.  제곱근을 피하려고 **양변을 제곱해** 비교했다.

    ```py
    def get_dist(i, j):
        return (xys[i][0] - xys[j][0]) ** 2 + (xys[i][1] - xys[j][1]) ** 2
    ```

3.  조건을 만족하는 쌍을 **유니온 파인드로 합친다.**

4.  마지막에 **서로 다른 대표의 개수**가 곧 그룹 수다.

5.  모든 쌍을 확인하므로 N²이지만, N이 크지 않아 통과한다.

6.  BFS로 연결 요소를 세어도 되는데, 합치는 연산이 단순해 유니온 파인드가 편했다.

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

    if a < b:
        parent[b] = a
    else:
        parent[a] = b


def get_dist(i, j):
    return (xys[i][0] - xys[j][0]) ** 2 + (xys[i][1] - xys[j][1]) ** 2


for _ in range(int(stdin.readline())):
    n = int(stdin.readline())
    parent = [x for x in range(n)]
    xys = []
    for _ in range(n):
        xys.append(list(map(int, stdin.readline().split())))

    for i in range(n):
        for j in range(n):
            if i == j:
                continue

            dist = get_dist(i, j)
            rad = (xys[i][2] + xys[j][2]) ** 2

            if dist <= rad and find_parent(parent, i) != find_parent(parent, j):
                union_parent(parent, i, j)

    visited = [True for x in range(n)]
    ans = 0
    for i in range(n):
        t = find_parent(parent, i)
        if visited[t]:
            ans += 1
            visited[t] = False
    
    print(ans)
```

<br>

### 💾 느낀점

원이 닿는 조건을 제곱 비교로 바꾸는 것이 첫 단계였고, 나머지는 연결 요소 세기였다.
실수 연산을 피하면 오차 걱정 없이 정수만으로 끝난다는 점이 이런 기하 조건에서 늘 유리하다.
