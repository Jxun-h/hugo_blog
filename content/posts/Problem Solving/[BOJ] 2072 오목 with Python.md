---
author: ["Jxun-h"]
title: "[BOJ] 2072 오목 with Python"
date: "2026-12-10 10:10:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2072" target="_blank">BOJ 2072 오목</a>

<br>

### 💡 조건

1.  19×19 바둑판에 돌을 놓는 좌표가 차례로 주어진다. 홀수 번째가 흑, 짝수 번째가 백이다.

2.  **가로·세로·대각선으로 다섯 개**가 연속되면 게임이 끝난다.

3.  게임이 **몇 수만에 끝나는지** 출력하고, 끝나지 않으면 -1을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
25
3 3
2 3
3 4
2 2
3 2
3 1
3 5
2 4
2 5
2 1
1 5
4 1
4 5
5 5
1 4
5 1
1 3
1 1
5 3
5 2
1 2
5 4
4 2
4 4
4 3
```

#### 실행결과 1

```py
18
```

<br>

### ⌨️ 문제 풀이

1.  돌을 하나 놓을 때마다 **다섯 개가 이어졌는지** 확인하는 방식으로 풀었다.

2.  다섯 수까지는 끝날 수 없으므로 아홉 수가 지난 뒤부터 확인을 시작한다.

    ```py
    if i > 8:
        for player in range(1, 3):
            if check_win(player):
    ```

3.  확인은 그 색의 돌들을 하나씩 기준으로 삼아 **여덟 방향으로 같은 색이 몇 개 이어지는지** 세는 방식이다.

4.  같은 줄을 여러 번 세지 않도록 방향별로 방문 표시를 따로 두었다.

    ```py
    while ... and board[nx][ny] == p and visited[nx][ny] != i:
    ```

5.  연속한 개수가 정확히 5가 되는 순간 승리로 판정한다.

6.  끝까지 승부가 나지 않으면 -1을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

board = [[0] * 20 for _ in range(20)]
dx, dy = [1, 0, 0, -1,
          1, -1, -1, 1], \
         [0, 1, -1, 0,
          1, -1, 1, -1]
players = [[], []]


def check_win(p):
    visited = [[-1] * 20 for _ in range(20)]
    for x, y in sorted(players[p - 1]):
        for i in range(8):
            cnt = 0
            nx, ny = x, y
            while 0 < nx < 20 and 0 < ny < 20 and board[nx][ny] == p and visited[nx][ny] != i:
                visited[nx][ny] = i
                cnt += 1
                nx += dx[i]
                ny += dy[i]

            if cnt == 5:
                return True

    return False


for i in range(1, int(stdin.readline()) + 1):
    a, b = map(int, stdin.readline().split())
    board[a][b] = 1 if i % 2 != 0 else 2
    players[(i + 1) % 2].append((a, b))

    if i > 8:
        for player in range(1, 3):
            if check_win(player):
                print(i)
                exit()

print(-1)
```

<br>

### 💾 느낀점

오목 판정은 방향을 어떻게 훑느냐에 따라 중복 계산이 생기기 쉬운데, 방향별 방문 표시로 그 문제를 막았다.
돌을 놓을 때마다 전체를 다시 보는 방식이라 느리긴 하지만, 19×19 판에서는 충분했다.
