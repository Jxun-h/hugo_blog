---
author: ["Jxun-h"]
title: "[BOJ] 18290 NM과 K (1) with Python"
date: "2026-12-08 09:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18290" target="_blank">BOJ 18290 NM과 K (1)</a>

<br>

### 💡 조건

1.  크기가 N × M인 격자판의 각 칸에 정수가 하나씩 들어있다.

2.  이 격자판에서 **칸 K개를 선택**하고, 선택한 칸에 들어있는 수를 모두 더한 값의 **최댓값**을 구한다.

3.  단, **선택한 두 칸이 인접하면 안 된다.**  
    (r-1, c), (r+1, c), (r, c-1), (r, c+1)에 있는 칸이 인접한 칸이다.

4.  1 ≤ N, M ≤ 10, **1 ≤ K ≤ min(4, N×M)**

5.  격자판에 들어있는 수는 -10,000 이상 10,000 이하의 정수이다.

6.  항상 K개의 칸을 선택할 수 있는 경우만 입력으로 주어진다.

7.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 1 1
1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2 2 2
1 2
3 4
```

#### 실행결과 2

```py
5
```

#### 예제 3

```py
2 2 2
5 4
4 5
```

#### 실행결과 3

```py
10
```

#### 예제 4

```py
5 5 3
1 9 8 -2 0
-1 9 8 -3 0
-5 1 9 -1 0
0 0 0 9 8
9 9 9 0 0
```

#### 실행결과 4

```py
27
```

<br>

### ⌨️ 문제 풀이

1.  칸이 많아야 100개이고 **K가 4 이하**라 C(100, 4) = 약 390만 가지다.  
    인접 조건으로 걸러 내면 훨씬 줄어든다.

2.  음수가 섞여 있으므로 **큰 것만 골라서는 안 된다.** K개를 반드시 채워야 하기 때문이다.

3.  `solve(cnt, res, px, py)` 는 지금까지 고른 개수와 합, 그리고 **직전에 고른 칸의 좌표**를 들고 다닌다.

4.  직전 좌표를 들고 다니는 이유는 **같은 조합을 순서만 바꿔 여러 번 보지 않기 위해서**다.  
    항상 직전 칸보다 뒤에 있는 칸만 고른다.

    ```py
    for i in range(px, n):
        for j in range(py if px == i else 0, m):
    ```

5.  `visited` 는 True 가 "아직 안 고름"이다. 고른 칸은 False 가 된다.

6.  고르기 전에 **네 방향에 이미 고른 칸이 있는지** 확인한다. 하나라도 있으면 건너뛴다.

    ```py
    if visited[nx][ny] is False:
        in_tf = False
        break
    ```

7.  통과하면 고르고 내려갔다가 돌아와서 되돌린다.

8.  K개를 다 고르면 합을 `ans` 와 비교한다. 음수가 있을 수 있으므로 `ans` 의 초깃값은 아주 작은 수로 둔다.

9.  문제가 K개를 고를 수 있는 입력만 준다고 보장하므로 실패 처리는 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().split())
ans = -int(1e9)
arr = []
for _ in range(n):
    arr.append(list(map(int, stdin.readline().split())))
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]
visited = [[True] * m for _ in range(n)]


def solve(cnt, res, px, py):
    global ans
    if cnt == k:
        ans = max(ans, res)
        return

    else:
        for i in range(px, n):
            for j in range(py if px == i else 0, m):
                if visited[i][j] is False:
                    continue

                in_tf = True
                for idx in range(4):
                    nx, ny = i + dx[idx], j + dy[idx]
                    if -1 < nx < n and -1 < ny < m:
                        if visited[nx][ny] is False:
                            in_tf = False
                            break

                if in_tf:
                    visited[i][j] = False
                    solve(cnt + 1, res + arr[i][j], i, j)
                    visited[i][j] = True


solve(0, 0, 0, 0)
print(ans)
```

<br>

### 💾 느낀점

1.  **음수가 섞여 있다**는 점이 이 문제를 단순한 탐욕으로 풀 수 없게 만든다.  
    K개를 꼭 채워야 하니 손해를 보더라도 골라야 할 때가 있다.

2.  직전 좌표를 들고 다니며 "그 뒤의 칸만" 고르는 방식으로 **중복 조합을 막았다.**  
    이게 없으면 같은 집합을 K! 번 보게 된다.

3.  `py if px == i else 0` 이라는 조건이 처음엔 눈에 안 들어왔다.  
    같은 행이면 직전 열 이후부터, 다음 행이면 처음부터라는 뜻이다.

4.  인접 검사에서 "이미 고른 칸"만 보면 된다는 게 핵심이었다.  
    아직 안 고른 칸은 제약이 되지 않는다.
