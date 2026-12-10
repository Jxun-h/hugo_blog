---
author: ["Jxun-h"]
title: "[BOJ] 16924 십자가 찾기 with Python"
date: "2026-12-10 09:45:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16924" target="_blank">BOJ 16924 십자가 찾기</a>

<br>

### 💡 조건

1.  N×M 격자에 `*` 와 `.` 이 주어진다.

2.  십자가는 가운데 `*` 를 중심으로 **상하좌우로 같은 길이**의 `*` 가 뻗은 모양이다. 크기는 그 길이다.

3.  십자가만으로 격자를 만들 수 없으면 **-1** 을 출력한다.

4.  만들 수 있으면 십자가의 수 k와, 각 십자가의 **중심 좌표와 크기**를 출력한다.

5.  답이 여러 가지면 **아무거나** 출력해도 된다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 8
....*...
...**...
..*****.
...**...
....*...
........
```

#### 실행결과 1

```py
3
3 4 1
3 5 1
3 5 2
```

#### 예제 2

```py
5 5
.*...
****.
.****
..**.
.....
```

#### 실행결과 2

```py
3
2 2 1
3 3 1
3 4 1
```

#### 예제 3

```py
5 5
.*...
***..
.*...
.*...
.....
```

#### 실행결과 3

```py
-1
```

#### 예제 4

```py
3 3
*.*
.*.
*.*
```

#### 실행결과 4

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  모든 `*` 칸을 중심으로 삼아 **상하좌우로 뻗을 수 있는 만큼** 십자가를 만들어 보는 방식으로 풀었다.

2.  네 방향이 모두 `*` 이면 크기 1인 십자가가 되고, 그 상태에서 네 방향을 한 칸씩 더 늘려 본다.

    ```py
    while len(q) == 4:
        ans.append((x + 1, y + 1, length))
    ```

3.  네 방향 중 하나라도 끊기면 큐의 길이가 4보다 작아져 반복이 끝난다.

4.  십자가에 쓰인 칸은 모두 표시해 두고, 마지막에 **표시된 칸의 수와 전체 `*` 의 수**를 비교한다.

5.  수가 다르면 어떤 십자가로도 덮지 못한 `*` 가 있다는 뜻이므로 -1을 출력한다.

6.  크기가 겹치는 십자가를 여러 개 적어도 되므로, 가능한 것을 모두 모아 그대로 출력했다.

7.  답이 여러 가지인 문제라 아래 「실행결과」 의 줄 순서가 예제와 다르지만, 둘 다 정답으로 인정된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, m = map(int, stdin.readline().split())
board = []
for _ in range(n):
    board.append(list(stdin.readline().rstrip()))

cross_cnt, cross_ans = 0, []
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]
star_n = 0
visited = [[0] * m for _ in range(n)]
ans = []


def bfs(x, y):
    q = deque()

    for i in range(4):
        nx, ny = dx[i] + x, dy[i] + y
        if 0 <= nx < n and 0 <= ny < m and board[nx][ny] == '*':
            q.append((nx, ny, i))

        if len(q) == 4:
            visited[x][y] = 1

    length = 1
    while len(q) == 4:
        ans.append((x + 1, y + 1, length))

        for k in range(4):
            i, j, d = q.popleft()
            visited[i][j] = 1
            nx, ny = dx[d] + i, dy[d] + j
            if 0 <= nx < n and 0 <= ny < m and board[nx][ny] == '*':
                q.append((nx, ny, k))

        length += 1


for i in range(n):
    for j in range(m):
        if board[i][j] == '*':
            star_n += 1
            bfs(i, j)

star_sum = 0
for i in visited:
    star_sum += sum(i)

if len(ans) == 0 or star_n != star_sum:
    print(-1)
else:
    print(len(ans))
    for i in ans:
        print(*i)
```

<br>

### 💾 느낀점

덮을 수 있는지를 따로 확인하지 않고, 쓰인 칸을 세어 전체와 비교하는 방식이 깔끔했다.
십자가를 겹쳐 그려도 된다는 조건 덕분에 가능한 것을 모두 모으는 단순한 풀이가 통했다.
