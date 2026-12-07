---
author: ["Jxun-h"]
title: "[BOJ] 7569 토마토 with Python"
date: "2026-12-07 17:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7569" target="_blank">BOJ 7569 토마토</a>

<br>

### 💡 조건

1.  토마토는 격자 모양 상자의 칸에 하나씩 넣은 다음, 상자들을 **수직으로 쌓아 올려서** 창고에 보관한다.

2.  보관 후 하루가 지나면 익은 토마토들의 **인접한 곳**에 있는 익지 않은 토마토들은 익게 된다.

3.  인접한 곳은 **위, 아래, 왼쪽, 오른쪽, 앞, 뒤 여섯 방향**을 의미한다.  
    대각선 방향에는 영향을 주지 못하며 토마토가 혼자 저절로 익는 경우는 없다.

4.  첫 줄에는 상자의 가로 칸의 수 M, 세로 칸의 수 N, 쌓아올려지는 상자의 수 H가 주어진다.  
    (2 ≤ M ≤ 100, 2 ≤ N ≤ 100, 1 ≤ H ≤ 100)

5.  둘째 줄부터 N개의 줄이 H번 반복된다. **1은 익은 토마토, 0은 익지 않은 토마토, -1은 토마토가 들어있지 않은 칸**이다.

6.  저장될 때부터 모든 토마토가 익어 있으면 **0**, 모두 익지는 못하는 상황이면 **-1** 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3 1
0 -1 0 0 0
-1 -1 0 1 1
0 0 0 1 1
```

#### 실행결과 1

```py
-1
```

#### 예제 2

```py
5 3 2
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 1 0 0
0 0 0 0 0
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
4 3 2
1 1 1 1
1 1 1 1
1 1 1 1
1 1 1 1
-1 -1 -1 -1
1 1 1 -1
```

#### 실행결과 3

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  익은 토마토가 여러 개라 **다중 시작점 BFS** 다. 전부 큐에 넣고 동시에 퍼뜨린다.

2.  입력을 받으면서 익은 토마토 좌표를 `tomato` 에 `(0, k, i, j)` 형태로 모은다.  
    맨 앞 0이 경과 일수다.

3.  익지 않은 토마토 개수는 `zero` 에 세어 둔다. 나중에 전부 익었는지 판정할 때 쓴다.

4.  방향은 여섯 개다. 같은 층의 네 방향은 `dx`, `dy` 로 처리하고, **위아래는 `i == 4`, `i == 5` 로 따로** 갈라 층 번호만 바꾼다.

    ```py
    if i == 4:
        nf, nx, ny = f - 1, x, y
    elif i == 5:
        nf, nx, ny = f + 1, x, y
    ```

5.  값이 0인 칸만 익힌다. -1 은 토마토가 없는 칸이라 건드리지 않는다.

6.  익힌 칸은 `visited` 에 넣어 **실제로 익힌 개수**를 센다.  
    `zero` 에서 이 개수를 빼서 0이 아니면 못 익은 토마토가 남았다는 뜻이라 -1 을 출력한다.

    ```py
    if zero - len(visited) != 0:
        print(-1)
    ```

7.  큐에서 마지막으로 꺼낸 `cost` 가 전체 경과 일수다. BFS 라 가장 늦게 꺼낸 것이 가장 오래 걸린 토마토다.

8.  처음부터 익지 않은 토마토가 하나도 없으면(`zero == 0`) BFS 를 돌릴 것도 없이 **0** 을 출력한다.

9.  칸이 100 × 100 × 100 이면 100만 개인데 각 칸을 한 번씩만 보므로 돌아간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

m, n, h = map(int, stdin.readline().split())
arr = []
tomato = []
dx, dy = [1, 0, 0, -1, 0, 0], [0, 1, -1, 0, 0, 0]
zero = 0
visited = set()

for k in range(h):
    temp = []
    for i in range(n):
        data = list(map(int, stdin.readline().split()))
        for j in range(m):
            if data[j] == 1:
                tomato.append((0, k, i, j))
            elif data[j] == 0:
                zero += 1
        temp.append(data)
    arr.append(temp)


def bfs():
    q = deque()
    q.extend(tomato)
    cost = 0

    while q:
        cost, f, x, y = q.popleft()

        for i in range(6):
            if i == 4:
                nf, nx, ny = f - 1, x, y
            elif i == 5:
                nf, nx, ny = f + 1, x, y
            else:
                nf, nx, ny = f, x + dx[i], y + dy[i]

            if -1 < nf < h and -1 < nx < n and -1 < ny < m:
                if arr[nf][nx][ny] == 0:
                    arr[nf][nx][ny] = 1
                    visited.add((nf, nx, ny))
                    q.append((cost + 1, nf, nx, ny))

    return cost


if zero > 0:
    res = bfs()
    if zero - len(visited) != 0:
        print(-1)
    else:
        print(res)


else:
    print(0)
```

<br>

### 💾 느낀점

1.  **2차원 토마토의 3차원 버전**이라 방향 배열만 늘리면 될 줄 알았는데,  
    층을 나타내는 축이 하나 더 생기니 인덱스 순서가 헷갈렸다.

2.  위아래 이동을 `dx`, `dy` 배열에 끼워 넣지 않고 `if` 로 따로 뺐다.  
    배열 세 개를 쓰는 것보다 어느 축이 움직이는지 눈에 잘 보여서 이 쪽이 나았다.

3.  "모두 익지 못하는 경우"를 판정하려고 **익혀야 할 개수와 실제로 익힌 개수를 비교**했다.  
    끝나고 전체를 다시 훑어도 되지만 100만 칸을 또 도는 건 아까웠다.

4.  입력 순서가 M(가로) N(세로) H(층)인데 줄은 N개씩 H번 들어온다.  
    이 구조를 종이에 그려 보고 나서야 반복문 순서를 제대로 잡을 수 있었다.
