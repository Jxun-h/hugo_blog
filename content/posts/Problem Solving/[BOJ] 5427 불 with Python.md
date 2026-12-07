---
author: ["Jxun-h"]
title: "[BOJ] 5427 불 with Python"
date: "2026-12-07 17:40:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5427" target="_blank">BOJ 5427 불</a>

<br>

### 💡 조건

1.  상근이는 빈 공간과 벽으로 이루어진 건물에 갇혀 있다. 건물의 일부에는 불이 났고 상근이는 출구를 향해 뛰고 있다.

2.  매 초마다 **불은 동서남북 방향으로 인접한 빈 공간으로 퍼져나간다.** 벽에는 불이 붙지 않는다.

3.  상근이는 동서남북 인접한 칸으로 이동할 수 있으며 **1초가 걸린다.**

4.  상근이는 벽을 통과할 수 없고, **불이 옮겨진 칸 또는 이제 불이 붙으려는 칸으로 이동할 수 없다.**

5.  상근이가 있는 칸에 불이 옮겨옴과 동시에 다른 칸으로 이동할 수 있다.

6.  첫째 줄에 테스트 케이스의 개수가 주어진다. 각 테스트 케이스의 첫째 줄에는 너비와 높이 w, h가 주어진다. (1 ≤ w, h ≤ 1000)

7.  `.` 은 빈 공간, `#` 은 벽, `@` 은 상근이의 시작 위치, `*` 은 불이다.

8.  탈출하는 데 가장 빠른 시간을 출력하고, 탈출할 수 없는 경우에는 **IMPOSSIBLE** 을 출력한다.

9.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
4 3
####
#*@.
####
7 6
###.###
#*#.#*#
#.....#
#.....#
#..@..#
#######
7 4
###.###
#....*#
#@....#
.######
5 5
.....
.***.
.*@*.
.***.
.....
3 3
###
#@#
###
```

#### 실행결과 1

```py
2
5
IMPOSSIBLE
IMPOSSIBLE
IMPOSSIBLE
```

<br>

### ⌨️ 문제 풀이

1.  상근이와 불을 **같은 초 단위로 번갈아 번지게** 하는 문제다.  
    한 초에 상근이가 먼저 움직이고, 그다음 불이 번진다.

2.  그래서 큐를 두 개 둔다. `hq` 는 상근이, `fq` 는 불이다.

3.  `solve()` 바깥 `while hq` 가 **1초**에 해당한다.  
    안쪽에서는 `hq` 에 들어 있던 위치를 전부 꺼내고, 새로 간 자리는 `next_pos` 에 모아 뒀다가 `hq` 에 넣는다.

    ```py
    hq = next_pos
    ```

4.  상근이가 **테두리 칸에 서 있으면 탈출**이다. 거기서 한 걸음만 더 나가면 건물 밖이다.

    ```py
    if (x == row - 1 or y == col - 1 or x == 0 or y == 0) and board[x][y] != '*':
        return board[x][y]
    ```

5.  거리 배열을 따로 두지 않고 **`board` 에 숫자를 직접 적는다.**  
    시작 위치 `@` 를 0으로 바꾸고, 이동할 때마다 `board[x][y] + 1` 을 적는다.

6.  그래서 돌려받은 값은 **테두리까지 간 걸음 수**다. 밖으로 나가는 한 걸음을 더해야 하므로 출력할 때 1을 더한다.

    ```py
    print(ans + 1 if ans is not None else 'IMPOSSIBLE')
    ```

7.  상근이를 다 옮긴 **다음에** 불을 한 겹 번지게 한다. 불이 간 칸은 `board` 를 `'*'` 로 덮는다.  
    순서가 이래야 "불이 붙으려는 칸으로는 못 간다"가 지켜진다.

8.  `visited` 는 불이 이미 다녀간 칸을 막는 용도다. 벽 `#` 이 아니면 불은 어디든 번진다.

9.  큐가 다 비어 `solve()` 가 아무것도 돌려주지 않으면 `None` 이 되어 `IMPOSSIBLE` 이 출력된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def solve():
    global hq, fq
    while hq:
        next_pos = deque()
        while hq:
            x, y = hq.popleft()

            if (x == row - 1 or y == col - 1 or x == 0 or y == 0) and board[x][y] != '*':
                return board[x][y]

            for i in range(4):
                nx, ny = x + dx[i], y + dy[i]
                if -1 < nx < row and -1 < ny < col:
                    if board[nx][ny] == '.' and board[x][y] != '*':
                        next_pos.append((nx, ny))
                        board[nx][ny] = board[x][y] + 1

        hq = next_pos

        next_pos = deque()
        while fq:
            x, y = fq.popleft()

            for i in range(4):
                nx, ny = dx[i] + x, dy[i] + y
                if -1 < nx < row and -1 < ny < col:
                    if board[nx][ny] != '#' and visited[nx][ny]:
                        next_pos.append((nx, ny))
                        visited[nx][ny] = 0
                        board[nx][ny] = '*'

        fq = next_pos


for _ in range(int(stdin.readline())):
    col, row = map(int, stdin.readline().split())
    board = []
    hq, fq = deque(), deque()
    visited = [[1] * col for _ in range(row)]

    for x in range(row):
        data = list(stdin.readline().rstrip())
        board.append(data)
        for y in range(col):
            if data[y] == '@':
                data[y] = 0
                hq.append((x, y))

            if data[y] == '*':
                fq.append((x, y))
                visited[x][y] = 0

    ans = solve()
    print(ans + 1 if ans is not None else 'IMPOSSIBLE')
```

<br>

### 💾 느낀점

1.  **상근이와 불이 번갈아 한 겹씩** 번지는 구조를 큐 두 개로 나눠 쓰는 게 핵심이었다.  
    한 큐에 섞어 넣었으면 순서를 맞추기 어려웠을 것이다.

2.  거리 배열을 따로 안 만들고 `board` 에 숫자를 그대로 적는 방식을 썼다.  
    문자와 숫자가 한 배열에 섞이는 게 찜찜했지만, 조건에서 `.` 과 `*` 만 구분하면 돼서 문제가 없었다.

3.  **테두리에 도착한 시간 + 1** 이 답이라는 걸 놓치면 전부 1씩 작게 나온다.  
    "탈출"이 건물 밖으로 나가는 것까지라는 걸 그림으로 그려 보고 알았다.

4.  시작부터 테두리에 서 있으면 답이 1이다. 이런 경우가 예제에 없어서 따로 확인해 봐야 했다.
