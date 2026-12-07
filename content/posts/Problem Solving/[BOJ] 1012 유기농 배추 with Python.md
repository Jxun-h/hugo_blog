---
author: ["Jxun-h"]
title: "[BOJ] 1012 유기농 배추 with Python"
date: "2026-12-07 16:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1012" target="_blank">BOJ 1012 유기농 배추</a>

<br>

### 💡 조건

1.  배추흰지렁이는 배추 근처에 서식하며 해충을 잡아먹어 배추를 보호한다.  
    어떤 배추에 지렁이가 한 마리라도 있으면 **인접한 다른 배추로 이동**할 수 있다.

2.  한 배추의 **상하좌우 네 방향**에 다른 배추가 있으면 서로 인접한 것이다.

3.  인접해 있는 배추들이 몇 군데에 퍼져 있는지 조사하면 **필요한 지렁이 수**를 알 수 있다.

4.  입력 첫 줄에 테스트 케이스의 개수 T가 주어진다.  
    각 테스트 케이스의 첫 줄에 가로길이 M(1 ≤ M ≤ 50), 세로길이 N(1 ≤ N ≤ 50), 배추가 심어진 위치의 개수 K(1 ≤ K ≤ 2500)가 주어진다.

5.  그 다음 K줄에 배추의 위치 X(0 ≤ X ≤ M-1), Y(0 ≤ Y ≤ N-1)가 주어진다. 두 배추의 위치가 같은 경우는 없다.

6.  각 테스트 케이스마다 필요한 **최소의 배추흰지렁이 마리 수**를 출력한다.

7.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
10 8 17
0 0
1 0
1 1
4 2
4 3
4 5
2 4
3 4
7 4
8 4
9 4
7 5
8 5
9 5
7 6
8 6
9 6
10 10 1
5 5
```

#### 실행결과 1

```py
5
1
```

#### 예제 2

```py
1
5 3 6
0 2
1 2
2 2
3 2
4 2
4 0
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  결국 **1로 이어진 덩어리가 몇 개인지** 세는 문제다.  
    덩어리 하나에 지렁이 한 마리면 되니까 연결 요소의 개수가 곧 답이다.

2.  `graph` 를 M행 N열의 0 배열로 만들고, 입력으로 들어온 위치만 1로 바꿔 둔다.

    ```py
    graph = []
    for step in range(m):
        graph.append([0] * n)
    ```

3.  `dfs(x, y)` 는 범위를 벗어나면 바로 `False` 를 돌려준다.  
    좌표 검사를 함수 맨 앞에서 해버리면 호출하는 쪽에서 매번 검사할 필요가 없다.

4.  `graph[x][y]` 가 1이면 **먼저 0으로 바꿔 방문 표시**를 하고 네 방향으로 재귀를 돌린다.  
    별도의 `visited` 배열을 두지 않고 밭 자체를 지워 나가는 방식이다.

5.  0으로 바꾸는 시점이 중요하다. 재귀를 부르기 **전에** 지워야 서로 다시 부르면서 무한히 들어가지 않는다.

6.  1이었던 칸에서 시작했으면 `True` 를 돌려주므로, 바깥 이중 반복에서 `dfs(x, y)` 가 참일 때만 `result` 를 1 늘리면 된다.

    ```py
    for x in range(m):
        for y in range(n):
            if dfs(x, y):
                result += 1
    ```

7.  이미 지워진 칸에서 호출하면 `graph[x][y]` 가 0이라 `False` 가 나오니 중복해서 세지 않는다.

8.  밭이 50 × 50 이면 한 덩어리가 최대 2500칸이라 재귀 깊이가 꽤 깊어진다.  
    그래서 `sys.setrecursionlimit(10000)` 으로 한도를 올려 두었다.

9.  테스트 케이스마다 `graph` 와 `result` 를 새로 만들어야 앞 케이스의 흔적이 남지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import sys
sys.setrecursionlimit(10000)


def dfs(x, y):
    if x < 0 or x >= m or y < 0 or y >= n:
        return False

    if graph[x][y] == 1:
        graph[x][y] = 0
        dfs(x - 1, y)
        dfs(x, y - 1)
        dfs(x + 1, y)
        dfs(x, y + 1)
        return True

    return False


t = int(stdin.readline().rstrip())
for h in range(t):
    result = 0
    m, n, k = map(int, stdin.readline().rstrip().split())
    graph = []
    for step in range(m):
        graph.append([0] * n)

    for j in range(k):
        a, b = map(int, stdin.readline().rstrip().split())
        graph[a][b] = 1

    for x in range(m):
        for y in range(n):
            if dfs(x, y):
                result += 1

    print(result)
```

<br>

### 💾 느낀점

1.  연결 요소 세기는 여러 번 풀어 본 틀인데도 **M과 N의 순서** 때문에 한 번 헤맸다.  
    이 문제는 M이 가로인데 행 개수로 쓰이고 있어서 입력 설명을 그대로 믿으면 안 됐다.

2.  방문 배열을 따로 두지 않고 `graph` 를 0으로 지워 나가는 방식이 코드가 훨씬 짧아졌다.  
    원본을 보존할 필요가 없는 문제라면 이 쪽이 낫다고 느꼈다.

3.  범위 검사를 함수 맨 앞으로 빼니까 재귀 호출부가 깔끔해졌다.  
    네 방향마다 `if` 를 다는 것보다 이게 읽기 편한 것 같다.

4.  `setrecursionlimit` 를 빼먹으면 큰 입력에서 조용히 터진다.  
    DFS 로 격자를 훑는 문제에서는 거의 습관처럼 넣어두는 게 낫다.
