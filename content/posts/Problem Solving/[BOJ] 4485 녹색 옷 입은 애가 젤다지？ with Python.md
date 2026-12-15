---
author: ["Jxun-h"]
title: "[BOJ] 4485 녹색 옷 입은 애가 젤다지？ with Python"
date: "2026-12-15 22:03:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "다익스트라", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4485" target="_blank">BOJ 4485 녹색 옷 입은 애가 젤다지?</a>

<br>

### 💡 조건

1.  N × N 동굴의 각 칸에 **잃는 금액**이 적혀 있다.

2.  왼쪽 위에서 오른쪽 아래까지 가며 **잃는 금액을 최소**로 한다.

3.  테스트 케이스마다 `Problem N: 금액` 형식으로 출력한다.

4.  **다익스트라 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
5 5 4
3 9 1
3 2 7
5
3 7 2 0 1
2 8 0 9 1
1 2 1 8 1
9 8 9 2 0
3 6 5 1 5
7
9 0 5 1 1 5 3
4 1 2 1 6 5 3
0 7 6 1 6 8 5
1 1 7 8 3 2 3
9 4 0 7 6 4 1
5 8 3 2 4 8 3
7 4 8 4 8 3 4
0
```

#### 실행결과 1

```py
Problem 1: 20
Problem 2: 19
Problem 3: 36
```

<br>

### ⌨️ 문제 풀이

1.  칸을 정점으로, **그 칸의 금액을 가중치**로 보면 최단 경로 문제가 된다.

2.  가중치가 모두 0 이상이므로 **다익스트라**를 쓴다.

    ```py
    heapq.heappush(q, (now + arr[nx][ny], nx, ny))
    ```

3.  시작 칸의 금액도 포함되므로 처음 비용을 그 값으로 두고 시작한다.

4.  우선순위 큐에서 꺼낸 칸이 도착지면 그때의 비용이 답이다.

5.  방문 표시를 두어 같은 칸을 여러 번 넣지 않게 했다.

6.  0이 입력되면 입력이 끝난다. 테스트 케이스 번호를 세어 출력에 넣는다.

<br>

### 🖥 소스 코드

```py
import heapq
from sys import stdin
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def solve(now, x, y):
    q = []
    heapq.heappush(q, (now, x, y))
    visited = [[1] * n for _ in range(n)]
    visited[x][y] = 0

    while q:
        now, x, y = heapq.heappop(q)

        if x == y == n - 1:
            return now

        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]

            if -1 < nx < n and -1 < ny < n:
                if visited[nx][ny]:
                    visited[nx][ny] = 0
                    heapq.heappush(q, (now + arr[nx][ny], nx, ny))


case = 1
while 1:
    n = int(stdin.readline())
    if n == 0:
        break

    arr = [list(map(int, stdin.readline().split())) for _ in range(n)]

    ans = solve(arr[0][0], 0, 0)
    print('Problem {}:'.format(case), ans)
    case += 1
```

<br>

### 💾 느낀점

격자에서의 최단 경로라 BFS를 떠올리기 쉽지만, 칸마다 비용이 달라 다익스트라가 필요했다.
1261(알고스팟)과 같은 구조이고, 가중치가 0과 1이 아니라 임의의 값이라는 점만 다르다.
