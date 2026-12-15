---
author: ["Jxun-h"]
title: "[BOJ] 3085 사탕 게임 with Python"
date: "2026-12-15 18:12:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3085" target="_blank">BOJ 3085 사탕 게임</a>

<br>

### 💡 조건

1.  N × N 보드에 색이 있는 사탕이 채워져 있다.

2.  **색이 다른 인접한 두 칸**을 골라 사탕을 교환한다.

3.  교환 후 **같은 색으로 이루어진 가장 긴 연속 부분(행 또는 열)** 의 길이를 구한다.

4.  그 값의 최댓값을 출력한다. N은 3 이상 50 이하다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
CCP
CCP
PPC
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
4
PPPP
CYZY
CCPY
PPCC
```

#### 실행결과 2

```py
4
```

#### 예제 3

```py
5
YCPZY
CYZZP
CCPPP
YCYZC
CPPZZ
```

#### 실행결과 3

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  교환할 수 있는 칸 쌍이 많지 않으므로 **전부 해 보고 가장 좋은 값**을 고르면 된다.

2.  모든 칸에 대해 네 방향 이웃과 바꿔 본다.
    색이 같으면 바꿔도 달라지는 것이 없으니 **다를 때만** 교환한다.

    ```py
    if arr[nx][ny] != arr[i][j]:
        arr[i][j], arr[nx][ny] = arr[nx][ny], arr[i][j]
        res = max(res, solve())
        arr[i][j], arr[nx][ny] = arr[nx][ny], arr[i][j]
    ```

3.  확인이 끝나면 **원래대로 되돌린다.** 되돌리지 않으면 다음 경우가 어긋난 판에서 계산된다.

4.  `solve()` 는 행과 열을 각각 훑으며 **같은 색이 이어지는 최대 길이**를 센다.
    앞 칸과 색이 같으면 길이를 늘리고, 다르면 1로 되돌린다.

5.  보드가 50 × 50이고 교환이 칸마다 네 번, 매번 판 전체를 다시 세지만
    문제의 크기에서는 충분히 돌아간다.

6.  교환할 수 있는 쌍이 반드시 존재한다는 조건이 있어 답이 없는 경우를 따로 보지 않아도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = []
for _ in range(n):
    arr.append(list(stdin.readline().rstrip()))
dx, dy = [1, 0, 0, -1], [0, 1, -1, 0]


def solve():
    ans = 1

    for i in range(n):
        cnt = 1
        for j in range(1, n):
            if arr[i][j] == arr[i][j - 1]:
                cnt += 1
            else:
                cnt = 1

            ans = cnt if cnt > ans else ans

        cnt  = 1
        for j in range(1, n):
            if arr[j][i] == arr[j - 1][i]:
                cnt += 1
            else:
                cnt = 1

            ans = cnt if cnt > ans else ans

    return ans


res = -int(1e9)
for i in range(n):
    for j in range(n):
        for k in range(4):
            nx, ny = dx[k] + i, dy[k] + j
            if -1 < nx < n and -1 < ny < n:
                if arr[nx][ny] != arr[i][j]:
                    arr[i][j], arr[nx][ny] = arr[nx][ny], arr[i][j]
                    res = max(res, solve())
                    arr[i][j], arr[nx][ny] = arr[nx][ny], arr[i][j]

print(res)
```

<br>

### 💾 느낀점

전부 해 보는 풀이라 생각할 거리는 적지만, 교환한 뒤 되돌리는 것을 빠뜨리면 조용히 틀린다.
`solve()` 를 따로 떼어 두니 "바꿔 보고 재고 되돌린다"는 흐름이 그대로 읽혀서 좋았다.
