---
author: ["Jxun-h"]
title: "[BOJ] 1986 체스 with Python"
date: "2026-12-10 10:10:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1986" target="_blank">BOJ 1986 체스</a>

<br>

### 💡 조건

1.  n×m 체스판에 상대팀의 **퀸·나이트·폰**의 위치가 주어진다.

2.  퀸은 가로·세로·대각선으로 멀리 갈 수 있지만 **중간에 말이 있으면 막힌다.**

3.  나이트는 L자 여덟 방향으로 가며 **중간에 말이 있어도 넘어간다.**

4.  폰은 움직이지 않고 **장애물 역할**만 한다.

5.  어떤 말에게도 잡히지 않는 **안전한 칸의 수**를 출력한다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 4
2 1 4 2 4
1 1 2
1 2 3
```

#### 실행결과 1

```py
6
```

#### 예제 2

```py
2 3
1 1 2
1 1 1
0
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  칸마다 **공격받는 횟수**를 세어 두고, 마지막에 0인 칸을 세는 방식으로 풀었다.

2.  입력이 `개수 행 열 행 열 ...` 형태라, 두 칸씩 끊어 읽어 격자에 말을 놓는다.

    ```py
    if i % 2 == 0:
        grid[q_info[i] - 1][q_info[i + 1] - 1] = 'Q'
    ```

3.  퀸은 여덟 방향으로 한 칸씩 나아가다가 **판을 벗어나거나 말을 만나면** 그 방향을 멈춘다.

    ```py
    if not (0 <= ni < n and 0 <= nj < m) or grid[ni][nj] != '':
        break
    ```

4.  나이트는 여덟 자리를 한 번씩만 보면 되고, 중간에 막히는 개념이 없다.

5.  말이 서 있는 칸 자체도 안전하지 않으므로 자기 자리도 표시해 둔다.

6.  마지막에 표시가 하나도 없는 칸을 세면 답이 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())

q_info = list(map(int, stdin.readline().split()))
k_info = list(map(int, stdin.readline().split()))
p_info = list(map(int, stdin.readline().split()))

q_info, k_info, p_info = q_info[1:], k_info[1:], p_info[1:]

grid = [['' for _ in range(m)] for _ in range(n)]
qdy, qdx = [0, 1, 1, 1, 0, -1, -1, -1], [1, 1, 0, -1, -1, -1, 0, 1]
kdy, kdx = [-1, 1, 2, 2, -1, 1, -2, -2], [2, 2, 1, -1, -2, -2, -1, 1]

mxln = max(n, m)

chk = [[0 for _ in range(m)] for _ in range(n)]

for i in range(len(q_info)):
    if i % 2 == 0:
        grid[q_info[i] - 1][q_info[i + 1] - 1] = 'Q'

for i in range(len(k_info)):
    if i % 2 == 0:
        grid[k_info[i] - 1][k_info[i + 1] - 1] = 'K'
for i in range(len(p_info)):
    if i % 2 == 0:
        grid[p_info[i] - 1][p_info[i + 1] - 1] = 'P'

for i in range(n):
    for j in range(m):
        if grid[i][j] == 'Q':
            chk[i][j] += 1
            for d in range(8):
                for ln in range(1, mxln):
                    ni, nj = i + (ln * qdy[d]), j + (ln * qdx[d])
                    if not (0 <= ni < n and 0 <= nj < m) or grid[ni][nj] != '':
                        break
                    chk[ni][nj] += 1

        if grid[i][j] == 'K':
            chk[i][j] += 1
            for d in range(8):
                ni, nj = i + kdy[d], j + kdx[d]
                if 0 <= ni < n and 0 <= nj < m and grid[ni][nj] == '':
                    chk[ni][nj] += 1

        if grid[i][j] == 'P':
            chk[i][j] += 1

answer = 0

for i in range(n):
    for j in range(m):
        if chk[i][j] == 0:
            answer += 1

print(answer)
```

<br>

### 💾 느낀점

말마다 움직이는 규칙이 달라서, 각각을 따로 처리하되 결과를 같은 격자에 쌓는 구조가 편했다.
퀸의 "막힌다" 와 나이트의 "넘어간다" 를 구분하는 것이 이 문제의 전부라고 봐도 될 것 같다.
