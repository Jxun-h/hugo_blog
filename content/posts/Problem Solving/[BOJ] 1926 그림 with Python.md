---
author: ["Jxun-h"]
title: "[BOJ] 1926 그림 with Python"
date: "2026-12-07 16:35:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1926" target="_blank">BOJ 1926 그림</a>

<br>

### 💡 조건

1.  어떤 큰 도화지에 그림이 그려져 있을 때, 그 그림의 개수와 그 그림 중 넓이가 가장 넓은 것의 넓이를 출력한다.

2.  **그림이란 번호가 같은 변을 공유하는 1이 모여 있는 것**을 뜻한다.  
    가로나 세로로만 연결된 것은 연결이 된 것이고 대각선으로 연결이 된 것은 떨어진 그림이다.

3.  그림의 넓이란 그림에 포함된 **1의 개수**이다.

4.  첫째 줄에 도화지의 세로 크기 n(1 ≤ n ≤ 500)과 가로 크기 m(1 ≤ m ≤ 500)이 주어진다.

5.  두 번째 줄부터 n+1 줄까지 그림의 정보가 0과 1로 공백을 두고 주어진다.

6.  첫째 줄에는 그림의 개수, 둘째 줄에는 그중 가장 넓은 그림의 넓이를 출력한다.  
    **그림이 하나도 없는 경우 가장 넓은 그림의 넓이는 0이다.**

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 5
1 1 0 1 1
0 1 1 0 0
0 0 0 0 0
1 0 1 1 1
0 0 1 1 1
0 0 1 1 1
```

#### 실행결과 1

```py
4 9
```

<br>

### ⌨️ 문제 풀이

1.  연결된 1 덩어리의 **개수**와 **가장 큰 덩어리의 크기**를 같이 구하는 문제다.  
    덩어리 하나를 BFS 로 훑으면서 칸 수를 세면 된다.

2.  `visited` 를 전부 1로 채워 두고 방문하면 0으로 바꾸는 방식을 썼다.  
    "아직 안 갔다"가 1이라 `board` 와 조건을 나란히 쓰기 편하다.

    ```py
    visited = [[1] * m for _ in range(n)]
    ```

3.  방향은 `dx`, `dy` 두 리스트로 만들어 네 방향을 한 번에 돈다.  
    대각선은 연결로 치지 않으므로 네 방향만 보면 된다.

4.  `bfs(x, y, width)` 는 시작 칸을 포함해서 세야 하므로 **`width` 를 1로 받아** 시작한다.

5.  큐에서 꺼낸 칸의 네 이웃 중 **범위 안이고, 아직 안 갔고, 값이 1인** 칸만 큐에 넣는다.  
    넣는 즉시 `visited` 를 0으로 바꾸고 `width` 를 1 늘린다.

6.  큐에 넣을 때 바로 방문 표시와 카운트를 같이 해야 같은 칸이 두 번 세어지지 않는다.

7.  바깥 이중 반복에서 아직 안 간 1 칸을 만나면 `cnt` 를 1 늘리고 `bfs` 를 부른다.  
    돌려받은 넓이로 `ans` 를 갱신한다.

    ```py
    cnt += 1
    ans = max(ans, bfs(i, j, 1))
    ```

8.  그림이 하나도 없으면 `bfs` 가 한 번도 불리지 않아 `ans` 가 초기값 0 그대로 나온다.  
    조건을 따로 달지 않아도 된다.

9.  500 × 500 이면 25만 칸이라 BFS 한 번으로 전부 훑어도 충분히 빠르다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, m = map(int, stdin.readline().split())
board = []
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]

visited = [[1] * m for _ in range(n)]
for _ in range(n):
    board.append(list(map(int, stdin.readline().split())))


def bfs(x, y, width):
    q = deque()
    q.append((x, y))
    visited[x][y] = 0

    while q:
        x, y = q.popleft()

        for i in range(4):
            nx, ny = dx[i] + x, dy[i] + y
            if -1 < nx < n and -1 < ny < m:
                if visited[nx][ny] == 1 and board[nx][ny] == 1:
                    q.append((nx, ny))
                    visited[nx][ny] = 0
                    width += 1

    return width


ans, cnt = 0, 0
for i in range(n):
    for j in range(m):
        if visited[i][j] == 1 and board[i][j] == 1:
            cnt += 1
            ans = max(ans, bfs(i, j, 1))

print(cnt, ans, end='\n')
```

<br>

### 💾 느낀점

1.  연결 요소 개수와 최대 크기를 한 번에 구하는 틀은 거의 정해져 있다.  
    `cnt` 와 `ans` 두 변수만 들고 다니면 된다는 게 깔끔했다.

2.  방문 배열을 1로 채워 두고 0으로 지우는 방식을 써 봤는데, 익숙한 True/False 보다 헷갈렸다.  
    `board` 의 1과 `visited` 의 1이 의미가 반대라 조건을 읽을 때 한 번 더 생각하게 된다.

3.  `width` 를 인자로 받아서 1로 시작하는 게 처음엔 어색했는데, 시작 칸을 빼먹지 않는다는 점에서는 안전했다.

4.  그림이 없을 때 0을 출력해야 한다는 조건이 따로 적혀 있었는데, 초기값을 0으로 두면 저절로 해결됐다.  
    이런 건 조건을 미리 읽어 두면 코드가 줄어드는 것 같다.
