---
author: ["Jxun-h"]
title: "[BOJ] 18111 마인크래프트 with Python"
date: "2026-12-10 10:00:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18111" target="_blank">BOJ 18111 마인크래프트</a>

<br>

### 💡 조건

1.  N×M 땅의 각 칸 높이와, 인벤토리에 든 블록 수 B가 주어진다.

2.  블록을 **제거하면 2초**가 걸리고 인벤토리에 들어가며, **놓으면 1초**가 걸리고 인벤토리에서 하나 빠진다.

3.  땅의 높이를 모두 같게 만드는 **최소 시간**과 그때의 **높이**를 출력한다.

4.  시간이 같으면 **높이가 가장 높은 쪽**을 출력한다. 높이는 0 이상 256 이하다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 99
0 0 0 0
0 0 0 0
0 0 0 1
```

#### 실행결과 1

```py
2 0
```

#### 예제 2

```py
3 4 1
64 64 64 64
64 64 64 64
64 64 64 63
```

#### 실행결과 2

```py
1 64
```

#### 예제 3

```py
3 4 0
64 64 64 64
64 64 64 64
64 64 64 63
```

#### 실행결과 3

```py
22 63
```

<br>

### ⌨️ 문제 풀이

1.  가능한 높이가 **0부터 최대 높이까지**뿐이므로, 모든 높이를 후보로 두고 걸리는 시간을 재면 된다.

    ```py
    for h in range(height + 1):
        k = solve(arr, h, b)
    ```

2.  한 칸이 목표보다 낮으면 **블록을 놓아야** 하므로 1초씩, 높으면 **깎아야** 하므로 2초씩 걸린다.

3.  놓는 작업은 인벤토리가 모자랄 수 있으므로, 당장 모자라면 필요한 양을 따로 모아 두었다가 **깎아서 생긴 블록까지 합쳐** 마지막에 확인한다.

    ```py
    inven -= nc
    t += nc
    ```

4.  마지막에 인벤토리가 음수면 그 높이로는 만들 수 없으므로 -1을 돌려준다.

5.  시간이 같을 때 더 높은 쪽을 고르도록, 비교를 `<=` 로 두고 높이도 함께 갱신했다.

6.  높이가 256까지이고 칸이 500×500 이라 전체는 넉넉히 들어간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, b = map(int, stdin.readline().split())
arr = []
height = 0

for i in range(n):
    data = list(map(int, stdin.readline().split()))
    arr.append(data)
    k = max(data)
    height = max(height, k)


def solve(new_board, height, inven):
    t = 0
    blocks = n * m
    nc = 0
    for i in range(n):
        for j in range(m):
            y = height - new_board[i][j]
            if y > 0:
                if inven >= y:
                    t += 1 * y
                    inven -= 1 * y
                    blocks -= 1
                    continue
                else:
                    nc += y
                    blocks -= 1
                    continue

            elif y < 0:
                y = new_board[i][j] - height
                t += 2 * y
                inven += y
                blocks -= 1
                continue

            else:
                blocks -= 1
                continue

    inven -= nc
    t += nc

    if blocks == 0 and inven >= 0:
        return t
    else:
        return -1


res = [int(1e9), 0]
for h in range(height + 1):
    k = solve(arr, h, b)
    if k == -1:
        continue

    if k <= res[0]:
        res[0] = k
        if res[1] < h:
            res[1] = h


print(*res)
```

<br>

### 💾 느낀점

후보가 될 높이가 256개뿐이라는 점이 이 문제의 열쇠였고, 그걸 알고 나면 각 높이마다 시간을 재는 단순한 문제가 된다.
깎아서 생긴 블록을 다시 쓸 수 있다는 점 때문에, 모자란 양을 미뤄 두었다가 마지막에 한 번에 확인하는 구조가 필요했다.
