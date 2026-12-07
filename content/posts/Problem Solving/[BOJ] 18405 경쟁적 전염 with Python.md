---
author: ["Jxun-h"]
title: "[BOJ] 18405 경쟁적 전염 with Python"
date: "2026-12-07 18:44:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18405" target="_blank">BOJ 18405 경쟁적 전염</a>

<br>

### 💡 조건

1.  N × N 크기의 시험관이 있다. 모든 바이러스는 **1번부터 K번까지**의 바이러스 종류 중 하나에 속한다.

2.  시험관에 존재하는 모든 바이러스는 **1초마다 상, 하, 좌, 우의 방향으로 증식**해 나간다.

3.  단, 매 초마다 **번호가 낮은 종류의 바이러스부터 먼저 증식**한다.

4.  증식 과정에서 특정한 칸에 **이미 어떠한 바이러스가 존재한다면 다른 바이러스가 들어갈 수 없다.**

5.  첫째 줄에 N, K가 주어진다. (1 ≤ N ≤ 200, 1 ≤ K ≤ 1,000)  
    둘째 줄부터 N개의 줄에 시험관의 정보가 주어지며 바이러스가 없으면 0이다.

6.  N+2번째 줄에 S, X, Y가 주어진다. (0 ≤ S ≤ 10,000, 1 ≤ X, Y ≤ N)

7.  **S초 뒤에 (X, Y)에 존재하는 바이러스의 종류**를 출력하고, 없으면 0을 출력한다.

8.  **BFS, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3
1 0 2
0 0 0
3 0 0
2 3 2
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  바이러스가 여러 개라 **다중 시작점 BFS** 인데, 여기에 **번호가 작은 것부터 퍼진다**는 우선순위가 붙었다.

2.  해결 방법은 간단하다. 처음에 큐에 넣을 때 **`(번호, 행, 열)` 로 정렬**해서 넣으면 된다.

    ```py
    virus_xy.sort()
    q.extend(virus_xy)
    ```

3.  BFS 는 큐에 넣은 순서대로 꺼내므로, 한 번 정렬해 두면 이후로도 번호 순서가 유지된다.  
    번호가 작은 바이러스가 먼저 퍼지면서 빈 칸을 먼저 차지하기 때문이다.

4.  `insfection(vnum, a, b)` 는 네 방향 중 **값이 0인 칸**에만 번진다.  
    이미 다른 바이러스가 있는 칸은 건드리지 않는다는 조건이 이 하나로 끝난다.

5.  시간을 세어야 하므로 **초 단위로 끊어서** 돌린다.  
    바깥 `for _ in range(s)` 한 바퀴가 1초고, 그 안에서 **지금 큐에 있는 것만** 꺼낸다.

    ```py
    for _ in range(s):
        virus_xy = list(q)
        for _ in virus_xy:
            v, a, b = q.popleft()
            insfection(v, a, b)
    ```

6.  더 퍼질 곳이 없으면 큐가 비고, 그때는 안쪽 반복이 아예 돌지 않아 안전하게 넘어간다.  
    S가 10,000이어도 문제가 없다.

7.  마지막에 `board[x-1][y-1]` 을 출력한다. 좌표가 1부터라 1을 빼 준다.

8.  칸이 200 × 200 이면 4만 개인데 각 칸은 한 번만 채워지므로 전체 비용은 칸 수에 비례한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, k = map(int, stdin.readline().split())
board = []
virus_xy = []
idx = len(virus_xy)

for i in range(n):
    data = list(map(int, stdin.readline().split()))
    board.append(data)
    for j in range(n):
        if data[j] != 0 and data[j] not in virus_xy:
            virus_xy.append((data[j], i, j))

virus_xy.sort()

s, x, y = map(int, stdin.readline().split())
q = deque()
q.extend(virus_xy)
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def insfection(vnum, a, b):
    for j in range(4):
        nx, ny = a + dx[j], b + dy[j]
        if -1 < nx < n and -1 < ny < n and board[nx][ny] == 0:
            q.append((vnum, nx, ny))
            board[nx][ny] = vnum


for _ in range(s):
    virus_xy = list(q)
    for _ in virus_xy:
        v, a, b = q.popleft()
        insfection(v, a, b)

print(board[x-1][y-1])
```

<br>

### 💾 느낀점

1.  **우선순위가 붙은 다중 시작점 BFS** 를 정렬 한 줄로 해결할 수 있다는 게 좋았다.  
    매 초마다 번호별로 따로 돌릴 생각부터 했는데 그럴 필요가 없었다.

2.  큐에 넣는 순서가 곧 처리 순서라는 BFS 의 성질을 제대로 써먹은 문제였다.

3.  S가 10,000인데 바이러스는 훨씬 일찍 다 퍼진다.  
    큐가 비면 안쪽 반복이 그냥 넘어가도록 짜 둬서 따로 끊지 않아도 됐다.

4.  좌표가 1부터 시작한다는 걸 마지막 출력에서만 신경 쓰면 돼서 다행이었다.  
    중간에 섞였으면 훨씬 헷갈렸을 것이다.
