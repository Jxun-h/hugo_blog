---
author: ["Jxun-h"]
title: "[BOJ] 15684 사다리 조작 with Python"
date: "2026-12-08 09:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15684" target="_blank">BOJ 15684 사다리 조작</a>

<br>

### 💡 조건

1.  사다리 게임은 N개의 세로선과 M개의 가로선으로 이루어져 있다.  
    가로선을 놓을 수 있는 위치의 개수는 **H** 이고 모든 세로선이 같은 위치를 갖는다.

2.  가로선은 **인접한 두 세로선**을 연결해야 하고, **두 가로선이 연속하거나 서로 접하면 안 된다.**

3.  세로선의 가장 위에서 아래로 내려가다가 가로선을 만나면 옆 세로선으로 이동한다.

4.  **i번 세로선의 결과가 i번이 되도록** 사다리에 가로선을 추가하려고 한다.

5.  첫째 줄에 N, M, H가 주어진다. (2 ≤ N ≤ 10, 1 ≤ H ≤ 30, 0 ≤ M ≤ (N-1)×H)

6.  추가해야 하는 가로선 개수의 **최솟값**을 출력한다. **3보다 큰 값이면 -1** 을 출력한다.

7.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 0 3
```

#### 실행결과 1

```py
0
```

#### 예제 2

```py
2 1 3
1 1
```

#### 실행결과 2

```py
1
```

#### 예제 3

```py
5 5 6
1 1
3 2
2 3
5 1
5 4
```

#### 실행결과 3

```py
3
```

#### 예제 4

```py
6 5 6
1 1
3 2
1 3
2 5
5 5
```

#### 실행결과 4

```py
3
```

<br>

### ⌨️ 문제 풀이

1.  **추가하는 개수가 0, 1, 2, 3 중 하나**다. 4 이상이면 -1 이므로 범위가 아주 좁다.

2.  그래서 **0개부터 차례로 시도해 보고 성공하는 순간 멈추면** 그게 최솟값이다.

    ```py
    for i in range(4):
        dfs(0, 0, i)
        if res != 1e9:
            print(res)
            ...
            break
    ```

3.  `arr[i][j]` 는 **i번째 높이에서 j번 세로선과 j+1번 세로선 사이**에 가로선이 있는지를 뜻한다.

4.  `move()` 는 모든 세로선에서 내려가 보고 **출발 번호와 도착 번호가 같은지** 확인한다.

    ```py
    if arr[j][num]:
        num += 1
    elif arr[j][num - 1]:
        num -= 1
    ```

5.  오른쪽에 가로선이 있으면 오른쪽으로, 왼쪽에 있으면 왼쪽으로 간다. 하나라도 어긋나면 0을 돌려준다.

6.  `dfs(cnt, idx, r)` 는 가로선을 `r` 개 놓을 때까지 재귀로 내려간다.  
    `idx` 는 **같은 조합을 여러 번 보지 않도록** 시작 높이를 제한하는 역할이다.

7.  놓을 수 있는 자리는 **이미 가로선이 없고, 양옆에도 없는 곳**이다. 접하면 안 되기 때문이다.

    ```py
    if arr[i][j]:
        continue
    if (j + 1 <= n and arr[i][j + 1]) or (j - 1 < 0 and arr[i][j - 1]):
        continue
    ```

8.  놓았다가 재귀를 돌리고 다시 치우는 백트래킹이다.

9.  `r` 이 0일 때는 아무것도 놓지 않고 바로 `move()` 를 확인한다. 이미 조건을 만족하면 답이 0이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, h = map(int, stdin.readline().rstrip().split())
arr = [[0] * n for _ in range(h)]

for _ in range(m):
    a, b = map(int, stdin.readline().rstrip().split())
    arr[a - 1][b - 1] = 1


def move():
    for i in range(n):
        num = i
        for j in range(h):
            if arr[j][num]:
                num += 1
            elif arr[j][num - 1]:
                num -= 1
        if num != i:
            return 0
    return 1


def dfs(cnt, idx, r):
    global res

    if cnt == r:
        if move():
            res = cnt
        return

    for i in range(idx, h):
        for j in range(n - 1):
            if arr[i][j]:
                continue

            if (j + 1 <= n and arr[i][j + 1]) or (j - 1 < 0 and arr[i][j - 1]):
                continue

            arr[i][j] = 1
            dfs(cnt + 1, i, r)
            arr[i][j] = 0


res, flag = 1e9, 1

for i in range(4):
    dfs(0, 0, i)
    if res != 1e9:
        print(res)
        flag = 0
        break

if flag:
    print(-1)
```

<br>

### 💾 느낀점

1.  **답의 상한이 3** 이라는 조건 덕분에 완전탐색이 가능해진 문제였다.  
    상한이 없었으면 경우의 수가 감당이 안 된다.

2.  0개부터 차례로 늘려 가며 시도하는 구조가 "최솟값"이라는 요구를 자연스럽게 해결했다.  
    처음 성공하는 개수가 곧 최솟값이다.

3.  가로선이 접하면 안 된다는 조건을 놓고 **왼쪽과 오른쪽을 모두** 봐야 했다.  
    한쪽만 보면 잘못된 사다리가 만들어진다.

4.  `move()` 에서 세로선 번호를 그대로 인덱스로 쓰다 보니 경계에서 한 번 헷갈렸다.  
    맨 오른쪽 세로선에는 오른쪽 가로선이 없다는 걸 염두에 둬야 한다.
