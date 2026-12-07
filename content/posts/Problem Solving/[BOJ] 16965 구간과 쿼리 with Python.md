---
author: ["Jxun-h"]
title: "[BOJ] 16965 구간과 쿼리 with Python"
date: "2026-12-07 18:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16965" target="_blank">BOJ 16965 구간과 쿼리</a>

<br>

### 💡 조건

1.  N개의 쿼리가 주어졌을 때 쿼리를 수행한다. 가장 처음에 집합에는 아무것도 없다.

2.  **`1 x y` (x < y)**: 새로운 구간 (x, y)를 집합에 추가한다.  
    **구간의 크기는 이전에 추가된 구간의 크기보다 크다.**

3.  **`2 a b` (a ≠ b)**: a번째 추가된 구간에서 b번째 추가된 구간으로 **이동하는 경로가 있으면 1**, 없으면 0을 출력한다.

4.  구간 (x1, y1)에서 구간 (x2, y2)로 이동하려면 **x2 < x1 < y2 또는 x2 < y1 < y2** 를 만족해야 한다.

5.  첫째 줄에 쿼리의 개수 N(1 ≤ N ≤ 100)이 주어진다.  
    입력으로 주어지는 모든 값은 절댓값이 10⁹보다 작거나 같은 정수이다.

6.  2번 쿼리는 적어도 2개의 쿼리가 집합에 추가된 이후에 주어진다.

7.  **DFS, BFS, 그래프 이론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 1 5
1 5 11
2 1 2
1 2 9
2 1 2
```

#### 실행결과 1

```py
0
1
```

<br>

### ⌨️ 문제 풀이

1.  **구간을 정점, "이동할 수 있다"를 간선**으로 보면 도달 가능성 문제다.  
    주의할 점은 이동 조건이 **단방향**이라는 것이다.

2.  `arr` 에 추가된 구간을 순서대로 담는다. 1번 구간이 `arr[1]` 이 되도록 맨 앞에 빈 칸을 하나 둔다.

3.  새 구간 `(a, b)` 가 들어오면 **기존 구간들과의 간선을 그 자리에서 계산**한다.

4.  새 구간에서 기존 구간 i로 갈 수 있는 조건은 `arr[i][0] < a < arr[i][1]` 또는 `arr[i][0] < b < arr[i][1]` 이다.

    ```py
    if (arr[i][0] < a < arr[i][1]) or (arr[i][0] < b < arr[i][1]):
        graph[j].append(i)
    ```

5.  반대로 기존 구간 i에서 새 구간으로 가는 조건은 `a < arr[i][0] < b` 또는 `a < arr[i][1] < b` 다.  
    **두 방향을 따로 적어야** 한다.

6.  2번 쿼리가 오면 스택으로 DFS 를 돌린다. `a` 에서 출발해 `b` 를 만나면 1이다.

    ```py
    stack = [a]
    ...
    now = stack.pop()
    ```

7.  `visited` 는 1이 "아직 안 갔다"는 뜻이다. 쿼리마다 새로 만든다.

8.  쿼리가 100개뿐이라 구간도 100개를 넘지 않는다. 쿼리마다 그래프를 전부 훑어도 부담이 없다.

9.  구간 크기가 점점 커진다는 조건 덕분에 간선 계산이 단순해진다. 포함 관계만 따지면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
inp = stdin.readline
node = 1
graph = [[] for _ in range(101)]
arr = [[]]


for _ in range(int(inp())):
    s, a, b = map(int, inp().split())

    if s == 1:
        j = len(arr)
        arr.append((a, b))

        for i in range(1, len(arr)):
            if (arr[i][0] < a < arr[i][1]) or (arr[i][0] < b < arr[i][1]):
                graph[j].append(i)

            if (a < arr[i][0] < b) or (a < arr[i][1] < b):
                graph[i].append(j)

    else:
        visited = [1 for _ in range(101)]
        visited[a] = 0
        stack = [a]
        tf = False

        while stack:
            now = stack.pop()

            if now == b:
                tf = True
                break

            for node in graph[now]:
                if visited[node]:
                    stack.append(node)
                    visited[node] = 0

        print(1 if tf else 0)
```

<br>

### 💾 느낀점

1.  조건식 `x2 < x1 < y2` 를 그대로 코드로 옮기는 게 전부인데, **어느 쪽이 출발이고 어느 쪽이 도착인지**를 헷갈려서 한참 봤다.

2.  파이썬의 연쇄 비교 `a < b < c` 덕분에 조건이 지문과 거의 똑같은 모양이 됐다.  
    이럴 때 파이썬이 읽기 좋다고 느낀다.

3.  구간을 추가할 때마다 간선을 계산해 두니 2번 쿼리는 그냥 탐색만 하면 됐다.  
    매번 전체 그래프를 다시 만들 필요가 없었다.

4.  단방향이라는 걸 놓치고 양쪽에 다 넣었으면 예제부터 틀렸을 것이다.  
    "이동하려면"이라는 표현이 방향을 품고 있다는 걸 잘 봐야 했다.
