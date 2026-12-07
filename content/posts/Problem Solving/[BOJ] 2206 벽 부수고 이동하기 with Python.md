---
author: ["Jxun-h"]
title: "[BOJ] 2206 벽 부수고 이동하기 with Python"
date: "2026-12-07 16:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2206" target="_blank">BOJ 2206 벽 부수고 이동하기</a>

<br>

### 💡 조건

1.  N × M 의 행렬로 표현되는 맵이 있다. **0은 이동할 수 있는 곳**, **1은 이동할 수 없는 벽**이다.

2.  (1, 1)에서 (N, M)의 위치까지 이동하려 하는데, 이때 **최단 경로로 이동**하려 한다.

3.  최단경로는 맵에서 **가장 적은 개수의 칸을 지나는** 경로를 말하며, 이때 **시작하는 칸과 끝나는 칸도 포함해서 센다.**

4.  만약에 이동하는 도중에 **한 개의 벽을 부수고 이동하는 것이 더 경로가 짧아진다면**, 벽을 한 개까지 부수고 이동하여도 된다.

5.  첫째 줄에 N(1 ≤ N ≤ 1,000), M(1 ≤ M ≤ 1,000)이 주어지고, 다음 N개의 줄에 M개의 숫자로 맵이 주어진다.  
    **(1, 1)과 (N, M)은 항상 0** 이라고 가정한다.

6.  첫째 줄에 최단 거리를 출력한다. **불가능할 때는 -1** 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 4
0100
1110
1000
0000
0111
0000
```

#### 실행결과 1

```py
15
```

#### 예제 2

```py
4 4
0111
1111
1111
1110
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  그냥 BFS 로는 안 되는 이유가 있다.  
    같은 칸이라도 **벽을 부수고 왔는지 아닌지에 따라 앞으로 할 수 있는 일이 다르기** 때문이다.

2.  그래서 상태를 `(x, y, c)` 세 개로 잡는다. `c` 는 **아직 벽을 부술 수 있으면 1, 다 썼으면 0** 이다.

3.  `visited` 도 같은 모양으로 3차원이다. 같은 칸을 두 가지 상태로 따로 기록한다.

    ```py
    visited = [[[0] * 2 for _ in range(m)] for __ in range(n)]
    visited[0][0][1] = 1
    ```

4.  시작 칸도 세므로 값을 1부터 시작한다.

5.  큐에서 꺼낸 좌표가 `(n-1, m-1)` 이면 그때의 `visited[x][y][c]` 가 답이다.

6.  이웃 칸이 **벽이고 아직 부술 기회가 남아 있으면**(`c == 1`) 부수고 들어간다.  
    들어간 뒤에는 기회가 없으므로 `c` 를 0으로 바꿔 큐에 넣는다.

    ```py
    if board[nx][ny] == 1 and c == 1:
        visited[nx][ny][0] = visited[x][y][1] + 1
        q.append([nx, ny, 0])
    ```

7.  이웃 칸이 **빈 칸이고 같은 상태로 아직 안 가 봤으면** 그냥 이동한다.  
    `visited[nx][ny][c]` 가 0인지 보는 게 방문 검사다.

8.  두 경우가 `if` / `elif` 로 갈리는데, 벽이면 두 번째 조건의 `board[nx][ny] == 0` 에서 걸러지므로 섞이지 않는다.

9.  큐가 다 빌 때까지 도착하지 못하면 -1 이다.

10. 칸이 100만 개이고 상태가 둘이라 최대 200만 개의 상태를 보지만, 각 상태를 한 번씩만 보므로 돌아간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, m = map(int, stdin.readline().split())
board = []
for _ in range(n):
    board.append(list(map(int, list(stdin.readline().rstrip()))))

dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def bfs():
    global res
    q = deque()
    q.append((0, 0, 1))
    visited = [[[0] * 2 for _ in range(m)] for __ in range(n)]
    visited[0][0][1] = 1

    while q:
        x, y, c = q.popleft()
        if (n-1, m-1) == (x, y):
            return visited[x][y][c]

        for pos in range(4):
            nx, ny = x + dx[pos], y + dy[pos]
            if -1 < nx < len(board) and -1 < ny < len(board[0]):
                if board[nx][ny] == 1 and c == 1:
                    visited[nx][ny][0] = visited[x][y][1] + 1
                    q.append([nx, ny, 0])

                elif visited[nx][ny][c] == 0 and board[nx][ny] == 0:
                    visited[nx][ny][c] = visited[x][y][c] + 1
                    q.append((nx, ny, c))

    return -1


print(bfs())
```

<br>

### 💾 느낀점

1.  **상태에 차원을 하나 더 붙이는** 발상이 이 문제의 전부였다.  
    좌표만으로는 부족하다는 걸 깨닫는 데 시간이 걸렸다.

2.  "벽을 부순 횟수"를 큐에만 넣고 방문 배열은 2차원으로 두면 답이 틀어진다.  
    **방문 기록도 상태 단위로 나눠야** 한다는 게 핵심이었다.

3.  벽을 부수고 들어가는 쪽은 `c == 1` 일 때만 가능하고, 들어간 뒤에는 되돌릴 수 없다.  
    이 단방향성 덕분에 상태가 2개로 끝나서 다행이었다.

4.  1,000 × 1,000 이면 상태가 200만 개라 메모리가 걱정됐는데 생각보다 여유가 있었다.  
    그래도 리스트 컴프리헨션으로 3차원 배열 만드는 건 매번 손이 꼬인다.
