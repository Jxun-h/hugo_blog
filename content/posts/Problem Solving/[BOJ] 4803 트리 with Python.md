---
author: ["Jxun-h"]
title: "[BOJ] 4803 트리 with Python"
date: "2026-12-08 08:45:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "유니온 파인드", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4803" target="_blank">BOJ 4803 트리</a>

<br>

### 💡 조건

1.  **연결 요소**는 모든 정점이 서로 연결되어 있는 정점의 부분집합이다.

2.  **트리는 사이클이 없는 연결 요소**이다. 트리는 정점이 n개, 간선이 n-1개 있다.

3.  그래프가 주어졌을 때 **트리의 개수**를 센다.

4.  입력은 여러 개의 테스트 케이스로 이루어져 있다.  
    각 테스트 케이스의 첫째 줄에는 n ≤ 500, m ≤ n(n-1)/2 을 만족하는 정점의 개수 n과 간선의 개수 m이 주어진다.

5.  입력의 마지막 줄에는 **0이 두 개** 주어진다.

6.  트리가 없다면 `No trees.`, 한 개라면 `There is one tree.`, T개(T > 1)라면 `A forest of T trees.` 를 **테스트 케이스 번호와 함께** 출력한다.

7.  **DFS, 유니온 파인드 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 3
1 2
2 3
3 4
6 5
1 2
2 3
3 4
4 5
5 6
6 6
1 2
2 3
1 3
4 5
5 6
6 4
0 0
```

#### 실행결과 1

```py
Case 1: A forest of 3 trees.
Case 2: There is one tree.
Case 3: No trees.
```

<br>

### ⌨️ 문제 풀이

1.  **연결 요소를 세되, 사이클이 있는 것은 빼면** 된다. 그 둘을 한 번에 처리하기 좋은 게 유니온 파인드다.

2.  `find_parent` 는 경로 압축을 하면서 루트를 찾는다.

    ```py
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]
    ```

3.  간선을 하나씩 보면서 **두 끝의 루트가 다르면 합치고, 같으면 사이클**이다.  
    사이클이 생긴 정점을 `cycle` 에 모아 둔다.

    ```py
    if A != B:
        union_parent(parent, a, b)
    else:
        cycle.add(a)
    ```

4.  간선을 다 본 뒤 **모든 정점에 대해 `find_parent` 를 한 번씩 더 불러** 루트를 최종 상태로 맞춘다.  
    합치는 도중에 루트가 바뀌었을 수 있기 때문이다.

5.  `cycle` 에 있는 정점들의 루트를 `group` 에 넣는다. 이 루트를 가진 덩어리는 트리가 아니다.

6.  1번부터 n번까지 돌면서 **아직 `group` 에 없는 루트**를 만나면 트리 하나를 센다.  
    세고 나서 그 루트를 `group` 에 넣어 같은 덩어리를 두 번 세지 않는다.

    ```py
    if parent[i] in group:
        continue
    res += 1
    group.add(parent[i])
    ```

7.  정점 하나짜리 외톨이도 간선이 0개인 트리라 세어야 한다. 이 방식이면 저절로 포함된다.

8.  개수에 따라 세 가지 문장을 골라 테스트 케이스 번호와 함께 출력한다.

9.  `n == m == 0` 이면 입력의 끝이라 반복을 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

case = 1


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a != b:
        if a < b:
            parent[b] = a
        else:
            parent[a] = b


while 1:
    answer = ''
    n, m = map(int, stdin.readline().split())
    parent = [x for x in range(n + 1)]
    cycle = set()
    group = set()
    res = 0

    if n == m == 0:
        break

    for _ in range(m):
        a, b = map(int, stdin.readline().split())

        A, B = find_parent(parent, a), find_parent(parent, b)
        if A != B:
            union_parent(parent, a, b)
        else:
            cycle.add(a)

    for i in range(n + 1):
        find_parent(parent, i)

    for i in cycle:
        group.add(parent[i])

    for i in range(1, n + 1):
        if parent[i] in group:
            continue

        res += 1
        group.add(parent[i])

    if res == 1:
        print("Case {}: There is one tree.".format(case))

    elif res > 1:
        print("Case {}: A forest of {} trees.".format(case, res))

    else:
        print("Case {}: No trees.".format(case))

    case += 1
```

<br>

### 💾 느낀점

1.  **사이클 여부를 간선을 합치면서 바로 알 수 있다**는 게 유니온 파인드의 좋은 점이었다.  
    DFS 로 사이클을 찾으려 했으면 코드가 더 길어졌을 것이다.

2.  합치는 도중의 `parent` 값은 최종 루트가 아니라서, 끝나고 한 번 더 `find_parent` 를 돌려야 했다.  
    이걸 빼먹고 바로 비교했다가 개수가 이상하게 나왔다.

3.  정점 하나짜리도 트리라는 걸 생각하지 못할 뻔했다.  
    "간선이 n-1개"라는 정의에 n=1, 간선 0개도 들어간다.

4.  출력 문장이 세 가지라 조건을 틀리기 쉽다.  
    `There is one tree.` 처럼 마침표까지 정확히 맞춰야 해서 복사해서 붙였다.
