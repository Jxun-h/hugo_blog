---
author: ["Jxun-h"]
title: "[BOJ] 16932 모양 만들기 with Python"
date: "2026-12-07 18:32:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16932" target="_blank">BOJ 16932 모양 만들기</a>

<br>

### 💡 조건

1.  N × M 인 배열에서 모양을 찾으려고 한다. 배열의 각 칸에는 0과 1 중의 하나가 들어있다.

2.  두 칸이 서로 **변을 공유할 때** 두 칸을 인접하다고 한다.

3.  1이 들어 있는 인접한 칸끼리 연결했을 때, 각각의 **연결 요소를 모양**이라고 부른다.  
    모양의 크기는 모양에 포함되어 있는 **1의 개수**다.

4.  배열의 **칸 하나에 들어있는 수를 변경해서** 만들 수 있는 모양의 **최대 크기**를 구한다.

5.  첫째 줄에 배열의 크기 N과 M이 주어진다. (2 ≤ N, M ≤ 1,000)

6.  **0과 1의 개수는 하나 이상이다.**

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
0 1 1
0 0 1
0 1 0
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
5 4
1 1 0 0
1 0 1 0
1 0 1 0
0 1 1 0
1 0 0 1
```

#### 실행결과 2

```py
10
```

#### 예제 3

```py
3 4
0 1 0 1
0 0 0 1
1 1 0 1
```

#### 실행결과 3

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  0 하나를 1로 바꾸면 그 칸에 **인접한 모양들이 하나로 합쳐진다.**  
    그러니 "모든 0 칸에 대해 **주변 모양 크기의 합 + 1**" 중 최댓값이 답이다.

2.  매번 합쳐 보고 BFS 를 다시 돌리면 너무 느리다.  
    그래서 **모양마다 번호를 붙이고 크기를 미리 재 두는** 방식을 쓴다.

3.  `visited` 를 방문 표시가 아니라 **그 칸이 속한 모양의 번호**로 쓴다.  
    번호는 2부터 시작한다. 0이 "아직 번호 없음"이기 때문이다.

    ```py
    num = 2
    visited[i][j] = num
    ```

4.  `bfs(i, j)` 는 한 모양을 전부 칠하면서 칸 수를 세어 돌려준다.  
    그 값을 `group[num]` 에 저장해 둔다.

5.  이제 0인 칸마다 네 방향을 보면서 **인접한 모양 번호를 집합 `s` 에 모은다.**  
    집합이라 같은 모양이 두 번 세어지지 않는다.

    ```py
    s = set()
    ...
    if graph[yy][xx] == 1 and visited[yy][xx] not in s:
        s.add(visited[yy][xx])
    ```

6.  같은 모양이 양쪽에 붙어 있는 경우가 실제로 있다. 집합으로 묶지 않으면 두 번 더해져 답이 커진다.

7.  모은 번호들의 크기를 전부 더하고 **바꾼 칸 자신 1개를 더하면** 그 칸을 바꿨을 때의 모양 크기다.

8.  모든 0 칸에 대해 이 값을 구해 최댓값을 가져간다.

9.  배열이 1,000 × 1,000 이면 100만 칸이지만 **모양 칠하기 한 번 + 0 칸 훑기 한 번**이라 두 번만 돌면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque
input = stdin.readline

N, M = map(int, input().split())
graph = []
for _ in range(N):
    graph.append(list(map(int, input().split())))
visited = [[0] * M for _ in range(N)]

dy = [-1, 1, 0, 0]
dx = [0, 0, -1, 1]
def bfs(i, j):
    cnt = 1
    q = deque()
    q.append((i, j))
    visited[i][j] = num
    while q:
        y, x = q.popleft()
        for l in range(4):
            yy = dy[l] + y
            xx = dx[l] + x
            if 0 <= yy < N and 0 <= xx < M:
                if not visited[yy][xx] and graph[yy][xx] == 1:
                    visited[yy][xx] = num
                    q.append((yy, xx))
                    cnt += 1
    return cnt

num = 2
group = dict()
for i in range(N):
    for j in range(M):
        if graph[i][j] == 1 and not visited[i][j]:
            cnt = bfs(i, j)
            group[num] = cnt
            num += 1

result = 0
for y in range(N):
    for x in range(M):
        if graph[y][x] == 0:
            s = set()
            for l in range(4):
                yy = dy[l] + y
                xx = dx[l] + x
                if 0 <= yy < N and 0 <= xx < M:
                    if graph[yy][xx] == 1 and visited[yy][xx] not in s:
                        s.add(visited[yy][xx])
            res = 1

            for ss in s:
                res += group[ss]
            result = max(result, res)
print(result)
```

<br>

### 💾 느낀점

1.  **다시 세지 않고 미리 세어 두는** 전형적인 문제였다.  
    0 칸마다 BFS 를 돌렸으면 100만 × 100만이라 말이 안 된다.

2.  방문 배열을 그냥 True/False 가 아니라 **그룹 번호**로 쓴 게 핵심이었다.  
    덕분에 나중에 "이 칸이 어느 모양인지"를 바로 알 수 있었다.

3.  번호를 2부터 시작한 이유는 0을 "번호 없음"으로 쓰기 위해서였다.  
    1부터 시작했으면 `not visited[y][x]` 검사가 꼬였을 것이다.

4.  같은 모양이 한 칸의 양쪽에 붙어 있는 경우를 놓치기 쉽다.  
    집합으로 묶는 한 줄이 없으면 예제는 통과하는데 답은 틀린다.
