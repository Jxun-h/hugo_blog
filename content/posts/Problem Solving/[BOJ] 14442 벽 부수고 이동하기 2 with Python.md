---
author: ["Jxun-h"]
title: "[BOJ] 14442 벽 부수고 이동하기 2 with Python"
date: "2026-12-07 18:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14442" target="_blank">BOJ 14442 벽 부수고 이동하기 2</a>

<br>

### 💡 조건

1.  N × M 의 행렬로 표현되는 맵이 있다. **0은 이동할 수 있는 곳**, **1은 이동할 수 없는 벽**이다.

2.  (1, 1)에서 (N, M)의 위치까지 **최단 경로로 이동**하려 한다.  
    최단경로는 가장 적은 개수의 칸을 지나는 경로이며 **시작하는 칸과 끝나는 칸도 포함해서 센다.**

3.  이동하는 도중에 벽을 부수고 이동하는 것이 더 경로가 짧아진다면 **벽을 K개까지** 부수고 이동해도 된다.

4.  한 칸에서 이동할 수 있는 칸은 **상하좌우로 인접한 칸**이다.

5.  첫째 줄에 N(1 ≤ N ≤ 1,000), M(1 ≤ M ≤ 1,000), **K(1 ≤ K ≤ 10)** 가 주어진다.  
    (1, 1)과 (N, M)은 항상 0이라고 가정한다.

6.  첫째 줄에 최단 거리를 출력하고 **불가능할 때는 -1** 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 4 1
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
6 4 2
0100
1110
1000
0000
0111
0000
```

#### 실행결과 2

```py
9
```

#### 예제 3

```py
4 4 3
0111
1111
1111
1110
```

#### 실행결과 3

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  벽을 한 개까지 부수던 문제의 확장판이다.  
    이번에는 **K개까지** 부술 수 있으니 상태에 "지금까지 몇 개 부쉈는지"를 넣어야 한다.

2.  그래서 방문 배열 `V` 를 **`[부순 개수][행][열]`** 세 겹으로 잡는다.  
    K가 10 이하라 층이 많아야 11개다.

    ```py
    V = [[[0] * M for _ in range(N)] for k in range(K + 1)]
    ```

3.  큐에는 `[행, 열, 부순 개수, 지나온 칸 수]` 를 넣는다. 시작 칸도 세므로 `depth` 를 1부터 시작한다.

4.  꺼낸 좌표가 `(N-1, M-1)` 이면 그때의 `depth` 가 답이다.

5.  다음 칸이 **벽이고 아직 부술 기회가 남아 있으면**(`brk_cnt < K`) 부수고 들어간다.  
    이때 방문 검사는 **`V[brk_cnt + 1]`** 층에서 한다.

    ```py
    if A[nxt_r][nxt_c] == 1 and brk_cnt < K and not V[brk_cnt + 1][nxt_r][nxt_c]:
    ```

6.  다음 칸이 **빈 칸**이면 부순 개수를 그대로 둔 채 이동한다. 검사도 같은 층에서 한다.

7.  층을 나누는 이유는 분명하다. 같은 칸이라도 **몇 개를 아껴 뒀는지에 따라 앞으로 할 수 있는 일이 다르기** 때문이다.

8.  큐가 다 비도록 도착하지 못하면 -1 이다.

9.  칸이 100만 개에 층이 11개면 상태가 1,100만 개다. 각 상태를 한 번씩만 보는 구조라야 버틴다.

<br>

### 🖥 소스 코드

```py
import collections


def bfs(cur_r, cur_c):
    q = collections.deque()
    q.append([cur_r, cur_c, 0, 1])
    V[0][cur_r][cur_c] = 1
    while q:
        cur_r, cur_c, brk_cnt, depth = q.popleft()
        if cur_r == N - 1 and cur_c == M - 1:
            return depth
        for dx, dy in dr:
            nxt_r, nxt_c = cur_r + dx, cur_c + dy
            if 0 <= nxt_r <= N - 1 and 0 <= nxt_c <= M - 1:
                if A[nxt_r][nxt_c] == 1 and brk_cnt < K and not V[brk_cnt + 1][nxt_r][nxt_c]:
                    q.append([nxt_r, nxt_c, brk_cnt + 1, depth + 1])
                    V[brk_cnt + 1][nxt_r][nxt_c] = 1
                elif A[nxt_r][nxt_c] == 0 and not V[brk_cnt][nxt_r][nxt_c]:
                    q.append([nxt_r, nxt_c, brk_cnt, depth + 1])
                    V[brk_cnt][nxt_r][nxt_c] = 1
    return -1


N, M, K = map(int, input().split())
A = [list(map(int, input())) for _ in range(N)]
V = [[[0] * M for _ in range(N)] for k in range(K + 1)]
dr = [[-1, 0], [1, 0], [0, -1], [0, 1]]
print(bfs(0, 0))
```

<br>

### 💾 느낀점

1.  벽 부수고 이동하기 1편을 풀어 봤다면 **층 개수만 2에서 K+1 로 바꾸면 되는** 문제였다.  
    상태에 차원을 더하는 패턴이 이렇게 일반화된다는 게 깔끔했다.

2.  K가 10으로 작게 묶여 있는 이유가 보였다. 층이 늘어나는 만큼 상태가 그대로 곱해지기 때문이다.

3.  `V[brk_cnt + 1]` 처럼 **검사하는 층과 기록하는 층을 맞추는** 게 제일 실수하기 쉬운 부분이었다.  
    벽을 부수고 들어가면 다음 층에 기록해야 한다.

4.  1,000 × 1,000 × 11 짜리 배열을 만드는 게 부담스러웠는데, 파이썬에서도 생각보다 버텨 줬다.
