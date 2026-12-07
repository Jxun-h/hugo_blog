---
author: ["Jxun-h"]
title: "[BOJ] 7576 토마토 with Python"
date: "2026-12-07 17:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7576" target="_blank">BOJ 7576 토마토</a>

<br>

### 💡 조건

1.  토마토는 격자 모양 상자의 칸에 하나씩 넣어서 창고에 보관한다.

2.  보관 후 하루가 지나면 익은 토마토들의 **인접한 곳**에 있는 익지 않은 토마토들은 익게 된다.

3.  인접한 곳은 **왼쪽, 오른쪽, 앞, 뒤 네 방향**을 의미한다.  
    대각선 방향에는 영향을 주지 못하며 토마토가 혼자 저절로 익는 경우는 없다.

4.  첫 줄에는 상자의 가로 칸의 수 M, 세로 칸의 수 N이 주어진다. (2 ≤ M, N ≤ 1,000)

5.  둘째 줄부터 N개의 줄에 토마토의 정보가 M개의 정수로 주어진다.  
    **1은 익은 토마토, 0은 익지 않은 토마토, -1은 토마토가 들어있지 않은 칸**이다.

6.  저장될 때부터 모든 토마토가 익어 있으면 **0**, 모두 익지는 못하는 상황이면 **-1** 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 4
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 1
```

#### 실행결과 1

```py
8
```

#### 예제 2

```py
6 4
0 -1 0 0 0 0
-1 0 0 0 0 0
0 0 0 0 0 0
0 0 0 0 0 1
```

#### 실행결과 2

```py
-1
```

#### 예제 3

```py
6 4
1 -1 0 0 0 0
0 -1 0 0 0 0
0 0 0 0 -1 0
0 0 0 0 -1 1
```

#### 실행결과 3

```py
6
```

#### 예제 4

```py
5 5
-1 1 0 0 0
0 -1 -1 -1 0
0 -1 -1 -1 0
0 -1 -1 -1 0
0 0 0 0 0
```

#### 실행결과 4

```py
14
```

<br>

### ⌨️ 문제 풀이

1.  익은 토마토가 여러 개이므로 **전부 큐에 넣고 한꺼번에 퍼뜨리는** 다중 시작점 BFS 다.

2.  입력을 받으면서 값이 1인 칸을 `data` 에 `(0, i, j)` 로 모은다. 맨 앞 0이 경과 일수다.

    ```py
    if temp[j] == 1:
        data.append((0, i, j))
    ```

3.  `bfs` 는 `data` 를 통째로 큐에 넣고 시작한다. 시작점이 여러 개여도 BFS 의 성질은 그대로다.

4.  꺼낸 `cost` 가 지금까지의 `p` 보다 크면 갱신한다. 마지막에 남는 `p` 가 **마지막 토마토가 익은 날**이다.

5.  네 방향 이웃 중 값이 **0인 칸만** 익힌다. -1 은 토마토가 없는 칸이라 지나갈 수도 없다.

6.  익히는 즉시 `arr[nx][ny]` 를 1로 바꾼다. 이게 방문 표시 역할을 한다.

7.  BFS 가 끝난 뒤 `check()` 로 **0이 남아 있는지** 확인한다.  
    하나라도 남아 있으면 익을 수 없는 토마토라 -1 을 출력한다.

    ```py
    if check():
        print(res)
    else:
        print(-1)
    ```

8.  처음부터 전부 익어 있으면 큐에서 꺼내는 `cost` 가 전부 0이라 `p` 가 0으로 남는다.  
    따로 조건을 달지 않아도 0이 출력된다.

9.  입력이 M(가로) N(세로) 순이라 배열은 N행 M열이 된다. 반복문 범위를 바꿔 쓰지 않도록 조심해야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n, m = map(int, stdin.readline().split())
arr = []
data = []

for i in range(m):
    temp = list(map(int, stdin.readline().split()))
    arr.append(temp)
    for j in range(n):
        if temp[j] == 1:
            data.append((0, i, j))

dx, dy = [1,0,0,-1], [0,1,-1,0]
res = 0


def bfs(cost, a, b):
    q = deque()
    q.extend(data)
    p = 0
    
    while q:
        cost, a, b = q.popleft()
        if cost > p:
            p = cost
            
        for i in range(4):
            nx, ny = dx[i] + a, dy[i] + b
            if -1<nx<m and -1<ny<n :
                if arr[nx][ny] == 0:
                    arr[nx][ny] = 1
                    q.append((cost+1, nx, ny))
    return p

res += bfs(0, i, j)

def check():
    for i in range(m):
        for j in range(n):
            if arr[i][j] == 0:
                return False
    return True
            
if check():
    print(res)
else:
    print(-1)
```

<br>

### 💾 느낀점

1.  다중 시작점 BFS 의 교과서 같은 문제였다.  
    시작점을 전부 큐에 넣는 것만으로 "동시에 번진다"가 표현된다는 게 깔끔했다.

2.  마지막으로 꺼낸 값이 최대 일수라는 성질을 쓰면 되는데, 혹시 몰라 `p` 로 최댓값을 따로 들고 다녔다.  
    BFS 를 믿어도 되지만 이쪽이 마음이 편했다.

3.  전부 익어 있는 경우를 따로 처리하지 않아도 0이 나온다는 걸 나중에 알았다.  
    조건을 추가하기 전에 **지금 코드로 어떤 값이 나오는지** 먼저 확인해 보는 습관을 들여야겠다.

4.  M과 N의 순서가 가로, 세로라 배열 인덱스와 반대인 건 이제 익숙해질 때도 됐는데 매번 한 번씩 멈칫한다.
