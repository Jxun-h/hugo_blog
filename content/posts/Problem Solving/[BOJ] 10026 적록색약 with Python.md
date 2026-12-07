---
author: ["Jxun-h"]
title: "[BOJ] 10026 적록색약 with Python"
date: "2026-12-07 18:04:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10026" target="_blank">BOJ 10026 적록색약</a>

<br>

### 💡 조건

1.  적록색약은 **빨간색과 초록색의 차이를 거의 느끼지 못한다.**

2.  크기가 N × N인 그리드의 각 칸에 R(빨강), G(초록), B(파랑) 중 하나를 색칠한 그림이 있다.

3.  그림은 몇 개의 구역으로 나뉘어져 있는데, 구역은 같은 색으로 이루어져 있다.  
    같은 색상이 **상하좌우로 인접**해 있으면 같은 구역에 속한다.

4.  첫째 줄에 N이 주어진다. (1 ≤ N ≤ 100) 둘째 줄부터 N개 줄에 그림이 주어진다.

5.  **적록색약이 아닌 사람**이 봤을 때의 구역의 개수와 **적록색약인 사람**이 봤을 때의 구역의 수를 공백으로 구분해 출력한다.

6.  **DFS, BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
RRRBB
GGBBB
BBBRR
BBRRR
RRRRR
```

#### 실행결과 1

```py
4 3
```

<br>

### ⌨️ 문제 풀이

1.  같은 그림을 **두 가지 기준으로 두 번** 세면 되는 문제다.  
    그래서 지도를 두 개 만들어 두고 각각 연결 요소를 센다.

2.  `deepcopy` 로 지도를 하나 더 만든 뒤 색을 숫자로 바꾼다.

3.  적록색약이 아닌 사람이 보는 `nr_arr` 은 **R → 1, G → 2, B → 3** 세 가지다.

4.  적록색약인 사람이 보는 `arr` 은 **R과 G를 같은 1**, **B를 2** 로 둔다.  
    색을 합치는 작업을 지도 자체에 반영해 버리는 방식이다.

    ```py
    if arr[x][y] == 'R' or arr[x][y] == 'G':
        arr[x][y] = 1
    if arr[x][y] == 'B':
        arr[x][y] = 2
    ```

5.  `dfs` 는 `normal` 플래그로 **어느 지도를 볼지** 고른다.  
    True 면 `nr_arr`, False 면 `arr` 을 타고 퍼진다.

6.  방문한 칸은 **9** 로 덮는다. 색 번호와 겹치지 않는 값이면 된다.

7.  바깥에서 `chk` 를 1부터 3까지 돌리면서 그 색의 구역을 센다.  
    적록색약 지도에는 3이 없으므로 `chk == 3` 일 때는 `rg` 가 늘지 않는다.

    ```py
    for chk in range(1, 4):
    ```

8.  색마다 따로 도는 대신 "아직 안 간 칸이면 그 칸의 색으로 센다"로 짜도 되는데, 이쪽이 조건을 단순하게 유지할 수 있었다.

9.  N이 100이면 1만 칸이고 한 구역이 통째로 이어질 수 있어 재귀 한도를 크게 올려 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10000000)
from copy import deepcopy

n = int(stdin.readline().rstrip())
arr = []
for step in range(n):
    arr.append(list(stdin.readline().rstrip()))

nr_arr = deepcopy(arr)

for x in range(n):
    for y in range(n):
        if arr[x][y] == 'R' or arr[x][y] == 'G':
            arr[x][y] = 1
        if arr[x][y] == 'B':
            arr[x][y] = 2

        if nr_arr[x][y] == 'R':
            nr_arr[x][y] = 1
        elif nr_arr[x][y] == 'G':
            nr_arr[x][y] = 2
        if nr_arr[x][y] == 'B':
            nr_arr[x][y] = 3


def dfs(x, y, chk, normal=True):
    if x < 0 or y < 0 or x >= n or y >= n:
        return False

    if normal and nr_arr[x][y] == chk:
        nr_arr[x][y] = 9
        dfs(x - 1, y, chk)
        dfs(x, y - 1, chk)
        dfs(x + 1, y, chk)
        dfs(x, y + 1, chk)

        return True

    elif not normal and arr[x][y] == chk:
        arr[x][y] = 9
        dfs(x - 1, y, chk, False)
        dfs(x, y - 1, chk, False)
        dfs(x + 1, y, chk, False)
        dfs(x, y + 1, chk, False)

        return True

    return False


nr, rg = 0, 0
for chk in range(1, 4):
    for x in range(n):
        for y in range(n):
            if dfs(x, y, chk):
                nr += 1

            if dfs(x, y, chk, False):
                rg += 1

print(nr, rg)
```

<br>

### 💾 느낀점

1.  **같은 탐색을 기준만 바꿔서 두 번** 돌리는 문제였다.  
    지도를 복사해 두고 색을 미리 합쳐 버리니 탐색 코드는 건드릴 게 없었다.

2.  `normal` 플래그로 두 지도를 한 함수에서 처리한 건 지금 보니 좀 복잡하다.  
    함수를 두 개로 나누거나 지도를 인자로 받게 했으면 더 읽기 쉬웠을 것 같다.

3.  방문 표시를 9로 한 건 색 번호가 1, 2, 3 이라 겹치지 않아서였다.  
    이런 식으로 "쓰지 않는 값"을 방문 표시로 쓰는 건 편하지만, 나중에 값이 늘어나면 위험하다.

4.  적록색약 지도에서 색이 두 가지뿐인데 `chk` 를 3까지 돌리는 게 낭비 같았지만, 조건을 나누는 것보다 깔끔해 보여서 그대로 뒀다.
