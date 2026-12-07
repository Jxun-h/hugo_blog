---
author: ["Jxun-h"]
title: "[BOJ] 2146 다리 만들기 with Python"
date: "2026-12-07 16:45:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "DFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2146" target="_blank">BOJ 2146 다리 만들기</a>

<br>

### 💡 조건

1.  여러 섬으로 이루어진 나라가 있다. 이 나라의 대통령은 섬을 잇는 **다리를 하나 만들기로** 하였다.

2.  다리를 놓을 때는 **다리의 길이를 최소**로 하고자 한다.  
    다리는 **바다에만** 놓을 수 있고, 다리의 방향은 **가로 또는 세로**로만 놓을 수 있다.

3.  다리의 길이는 다리가 놓인 **바다 칸의 수**이다. 다리의 양 끝은 **서로 다른 섬**에 닿아야 한다.

4.  첫 줄에는 지도의 크기 N(100 이하의 자연수)이 주어진다.

5.  그 다음 N줄에는 N개의 숫자가 빈칸을 사이에 두고 주어지며, **0은 바다, 1은 육지**를 나타낸다.

6.  항상 **두 개 이상의 섬**이 있는 데이터만 입력으로 주어진다.

7.  첫째 줄에 가장 짧은 다리의 길이를 출력한다.

8.  **BFS, DFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
1 1 1 0 0 0 0 1 1 1
1 1 1 1 0 0 0 0 1 1
1 0 1 1 0 0 0 0 1 1
0 0 1 1 1 0 0 0 0 1
0 0 0 1 0 0 0 0 0 1
0 0 0 0 0 0 0 0 0 1
0 0 0 0 0 0 0 0 0 0
0 0 0 0 1 1 0 0 0 0
0 0 0 0 1 1 1 0 0 0
0 0 0 0 0 0 0 0 0 0
```

#### 실행결과 1

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  두 단계로 나뉘는 문제다. **① 섬에 번호를 매기고 ② 섬마다 바다로 퍼뜨려서 다른 섬에 닿는 거리를 잰다.**

2.  섬 번호는 `island_cnt` 라는 DFS 로 매긴다.  
    숫자 대신 `chr(num)` 으로 문자를 넣어서 **원래 값 1과 확실히 구분**되게 했다.

    ```py
    num = 97
    arr[x][y] = chr(num)
    ```

3.  바깥 이중 반복에서 아직 1인 칸을 만나면 그 섬 전체를 같은 문자로 칠하고 `num` 을 1 늘린다.  
    섬 하나가 끝날 때마다 문자가 바뀌니 섬마다 다른 번호가 붙는다.

4.  섬이 최대 100 × 100 칸까지 한 덩어리가 될 수 있어서 `setrecursionlimit(10 ** 6)` 으로 재귀 한도를 올려 두었다.

5.  두 번째 단계인 `bfs(k)` 는 **섬 k의 모든 칸을 한꺼번에 큐에 넣고** 출발한다.  
    이렇게 하면 섬 전체에서 동시에 퍼져 나가 가장 가까운 거리를 바로 얻는다.

    ```py
    for x in range(n):
        for y in range(n):
            if arr[x][y] == k:
                q.append((x, y))
                dist[x][y] = 0
    ```

6.  퍼뜨리다가 **0도 아니고 자기 섬도 아닌 칸**을 만나면 다른 섬에 닿은 것이다.  
    그 순간 `dist[x][y]` 가 지나온 바다 칸 수라 `res` 를 갱신하고 바로 끝낸다.

7.  바다 칸은 `dist` 가 -1 일 때만 `dist[x][y] + 1` 로 채우고 큐에 넣는다.

8.  섬 번호를 97부터 매겼으므로 마지막에 `chr(97)` 부터 섬 개수만큼 돌면서 `bfs` 를 부른다.

9.  `res` 는 `1e9` 로 시작하고 모든 섬에 대해 최솟값을 모으면 그것이 가장 짧은 다리다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
from collections import deque
setrecursionlimit(10 ** 6)


n = int(stdin.readline().strip())
arr = []
for _ in range(n):
    arr.append(list(map(int, stdin.readline().strip().split())))

dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]
num = 97
res = 1e9


def island_cnt(x, y):
    if 0 > x or x >= n or 0 > y or y >= n:
        return False

    if arr[x][y] == 1:
        arr[x][y] = chr(num)
        for i in range(4):
            island_cnt(x + dx[i], y + dy[i])

        return True
    return False


def bfs(k):
    global res
    dist = [[-1] * n for _ in range(n)]
    q = deque()
    for x in range(n):
        for y in range(n):
            if arr[x][y] == k:
                q.append((x, y))
                dist[x][y] = 0

    while q:
        x, y = q.popleft()
        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 > nx or nx >= n or 0 > ny or ny >= n:
                continue

            if arr[nx][ny] != 0 and arr[nx][ny] != k:
                res = min(res, dist[x][y])
                return

            if arr[nx][ny] == 0 and dist[nx][ny] == -1:
                dist[nx][ny] = dist[x][y] + 1
                q.append((nx, ny))


island_ea = 0
for x in range(n):
    for y in range(n):
        if arr[x][y] == 1 and island_cnt(x, y):
            island_ea += 1
            num += 1


for i in range(97, 97 + island_ea):
    bfs(chr(i))


print(res)
```

<br>

### 💾 느낀점

1.  **섬 전체를 큐에 넣고 동시에 퍼뜨리는** 다중 시작점 BFS 를 제대로 써 본 문제였다.  
    칸 하나하나에서 따로 BFS 를 돌렸으면 훨씬 느렸을 것이다.

2.  섬 번호를 숫자 대신 문자로 넣은 건 지도에 원래 들어 있는 0과 1을 건드리지 않기 위해서였다.  
    2부터 매겨도 되지만 비교할 때 실수할 것 같아 아예 타입을 다르게 뒀다.

3.  "다리의 길이는 바다 칸의 수"라는 정의 때문에 거리 계산이 헷갈렸다.  
    섬 칸을 0으로 두고 출발하니 다른 섬에 닿는 순간의 값이 그대로 바다 칸 수가 돼서 깔끔했다.

4.  DFS 와 BFS 를 한 문제 안에서 역할을 나눠 쓴 게 재미있었다.  
    번호 매기기는 순서가 상관없으니 DFS, 거리 재기는 BFS 라는 구분이 자연스러웠다.
