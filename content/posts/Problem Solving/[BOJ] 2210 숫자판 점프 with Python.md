---
author: ["Jxun-h"]
title: "[BOJ] 2210 숫자판 점프 with Python"
date: "2026-12-08 08:36:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2210" target="_blank">BOJ 2210 숫자판 점프</a>

<br>

### 💡 조건

1.  5 × 5 크기의 숫자판이 있다. 각각의 칸에는 **0부터 9까지의 숫자**가 적혀 있다.

2.  숫자판의 **임의의 위치에서 시작**해서 인접해 있는 네 방향으로 **다섯 번 이동**하면서, 각 칸에 적혀있는 숫자를 차례로 붙이면 **6자리의 수**가 된다.

3.  이동을 할 때에는 **한 번 거쳤던 칸을 다시 거쳐도 되며**, 0으로 시작하는 `000123` 과 같은 수로 만들 수 있다.

4.  다섯 개의 줄에 다섯 개의 정수로 숫자판이 주어진다.

5.  만들 수 있는 **서로 다른 여섯 자리의 수들의 개수**를 출력한다.

6.  **DFS, BFS, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 1 1 1
1 1 1 1 1
1 1 1 1 1
1 1 1 2 1
1 1 1 1 1
```

#### 실행결과 1

```py
15
```

<br>

### ⌨️ 문제 풀이

1.  같은 칸을 다시 밟아도 되므로 **방문 처리를 하지 않는다.**  
    경로를 막지 않고 길이 6이 될 때까지 네 방향으로 다 뻗어 보면 된다.

2.  시작 칸이 25개, 이동이 5번에 매번 4방향이라 최대 25 × 4⁵ = 25,600가지다. 전부 만들어 봐도 가볍다.

3.  큐에 `(지금까지 붙인 자리 수, 행, 열, 지금까지의 문자열)` 을 담는다.  
    숫자를 문자열로 이어 붙이는 게 자릿수 계산보다 간단하다.

    ```py
    q.append((cnt, x, y, '' + str(arr[x][y])))
    ```

4.  `cnt` 가 6이 되는 순간이 수가 완성되는 시점이다.  
    그래서 `cnt + 1 == 6` 일 때는 큐에 넣지 않고 바로 센다.

5.  중복을 거르는 방법이 이 코드의 특징이다. **완성된 수를 그대로 인덱스로 쓰는 `visited` 배열**을 둔다.

    ```py
    visited = [1] * 1000001
    ...
    if visited[int(now + str(arr[nx][ny]))]:
        visited[int(now + str(arr[nx][ny]))] = 0
        ans += 1
    ```

6.  여섯 자리 수는 0부터 999,999 사이라 길이 1,000,001 배열이면 전부 담긴다.  
    `000123` 처럼 0으로 시작해도 정수로 바꾸면 123이 되어 같은 칸을 쓴다.

7.  집합을 써도 되지만 배열 인덱스가 더 빠르고, 범위가 작아서 메모리도 문제없다.

8.  처음 세는 수일 때만 `ans` 를 1 늘리고 그 자리를 0으로 꺼 둔다.

9.  25개 시작점을 모두 돌면서 `solve(i, j)` 를 부르면 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

visited = [1] * 1000001
arr = []
for _ in range(5):
    arr.append(list(map(int, stdin.readline().split())))
ans = 0
dx, dy = [1, 0, 0, -1], [0, -1, 1, 0]


def solve(x, y):
    q = deque()
    cnt = 1
    q.append((cnt, x, y, '' + str(arr[x][y])))

    while q:
        cnt, x, y, now = q.popleft()

        for i in range(4):
            nx, ny = x + dx[i], y + dy[i]
            if 0 <= nx < 5 and 0 <= ny < 5:
                if cnt < 6:
                    if cnt + 1 == 6:
                        if visited[int(now + str(arr[nx][ny]))]:
                            visited[int(now + str(arr[nx][ny]))] = 0
                            global ans
                            ans += 1
                    else:
                        q.append((cnt + 1, nx, ny, now + str(arr[nx][ny])))


for i in range(5):
    for j in range(5):
        solve(i, j)

print(ans)
```

<br>

### 💾 느낀점

1.  **방문 처리를 하지 않아도 되는 탐색**이 오랜만이었다.  
    "같은 칸을 다시 거쳐도 된다"는 한 줄이 코드를 많이 줄여 줬다.

2.  중복을 거르는 데 집합 대신 **100만 칸짜리 배열**을 쓴 게 과감했는데, 여섯 자리라는 범위가 보장되니 안전했다.

3.  `000123` 이 123과 같은 수로 취급되는지 한참 고민했다.  
    문제에서 "0으로 시작하는 수도 만들 수 있다"고만 했지 다르게 세라는 말은 없어서 정수로 묶었다.

4.  자릿수를 세는 변수와 문자열을 같이 들고 다니는 게 중복처럼 보였는데, `len(now)` 로 대신할 수도 있었겠다.
