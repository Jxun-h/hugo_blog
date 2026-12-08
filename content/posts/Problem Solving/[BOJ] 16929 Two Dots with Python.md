---
author: ["Jxun-h"]
title: "[BOJ] 16929 Two Dots with Python"
date: "2026-12-08 08:54:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "DFS", "백트래킹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16929" target="_blank">BOJ 16929 Two Dots</a>

<br>

### 💡 조건

1.  크기가 N × M인 게임판 위에서 **같은 색으로 이루어진 사이클**을 찾는다.

2.  점 k개 d₁, d₂, ..., dₖ 로 이루어진 사이클의 정의는 아래와 같다.

3.  모든 k개의 점은 **서로 다르다.**

4.  **k는 4보다 크거나 같다.**

5.  모든 점의 **색은 같다.**

6.  모든 1 ≤ i ≤ k-1 에 대해 dᵢ와 dᵢ₊₁은 인접하고, **dₖ와 d₁도 인접**해야 한다.

7.  첫째 줄에 게임판의 크기 N, M이 주어지고 둘째 줄부터 게임판의 상태가 대문자 알파벳으로 주어진다.

8.  사이클이 존재하면 **Yes**, 없으면 **No** 를 출력한다.

9.  **DFS, 백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4
AAAA
ABCA
AAAA
```

#### 실행결과 1

```py
Yes
```

#### 예제 2

```py
3 4
AAAA
ABCA
AADA
```

#### 실행결과 2

```py
No
```

#### 예제 3

```py
4 4
YYYR
BYBY
BBBY
BBBY
```

#### 실행결과 3

```py
Yes
```

#### 예제 4

```py
7 6
AAAAAB
ABBBAB
ABAAAB
ABABBB
ABAAAB
ABBBAB
AAAAAB
```

#### 실행결과 4

```py
Yes
```

<br>

### ⌨️ 문제 풀이

1.  **출발한 칸으로 다시 돌아오되, 길이가 4 이상**이면 사이클이다.  
    그래서 출발 좌표 `(gr, gc)` 를 재귀 인자로 들고 다닌다.

2.  `dfs(depth, r, c, char, gr, gc)` 는 지금 깊이와 위치, 색, 그리고 **출발점**을 받는다.

3.  들어오자마자 **출발점으로 돌아왔는지** 확인한다. 깊이가 4 이상이어야 인정한다.

    ```py
    if (r, c) == (gr, gc) and depth >= 4:
        print("Yes")
        exit()
    ```

4.  깊이 조건이 없으면 바로 옆 칸에 갔다가 돌아오는 것도 사이클로 세어 버린다.

5.  네 방향 중 **격자 안이고 색이 같은 칸**으로만 간다. 색이 다르면 건너뛴다.

    ```py
    if not (0 <= nr < R and 0 <= nc < C) or board[nr][nc] != char:
        continue
    ```

6.  `check` 로 방문 표시를 하되 **돌아올 때 되돌린다.** 경로마다 다시 시도해야 하기 때문이다.

    ```py
    check[nr][nc] = 1
    dfs(depth+1, nr, nc, board[nr][nc], gr, gc)
    check[nr][nc] = 0
    ```

7.  출발 칸은 일부러 `check` 를 켜지 않는다. 그래야 다시 밟아서 사이클을 닫을 수 있다.

8.  모든 칸을 출발점으로 삼아 한 번씩 돌린다. 사이클이 어디에 있을지 모르기 때문이다.

9.  하나라도 찾으면 `exit()` 로 끝나므로, 반복이 전부 끝났다는 건 사이클이 없다는 뜻이라 `No` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
input = stdin.readline

dr = (1, 0, -1, 0)
dc = (0, 1, 0, -1)

def dfs(depth, r, c, char, gr, gc):
    if (r, c) == (gr, gc) and depth >= 4:
        print("Yes")
        exit()

    for d in range(4):
        nr = r + dr[d]
        nc = c + dc[d]
        # 격자 밖이거나 다른 문자이면
        if not (0 <= nr < R and 0 <= nc < C) or board[nr][nc] != char:
            continue
        # 방문할 수 있다면
        if not check[nr][nc]:
            check[nr][nc] = 1		# 방문 표시
            dfs(depth+1, nr, nc, board[nr][nc], gr, gc)
            check[nr][nc] = 0		# 복원

# main
R, C = map(int, input().split())
board = [list(input().rstrip()) for _ in range(R)]
check = [[0] * C for _ in range(R)]
for sr in range(R):
    for sc in range(C):
        dfs(0, sr, sc, board[sr][sc], sr, sc)
print("No")
```

<br>

### 💾 느낀점

1.  **출발점을 인자로 들고 다니면서 돌아왔는지 보는** 방식이 사이클 찾기에서 제일 직관적이었다.

2.  `depth >= 4` 조건이 없으면 두 칸을 왔다 갔다 하는 것도 사이클이 된다.  
    문제에서 k ≥ 4 를 못 박아 둔 이유가 여기 있었다.

3.  출발 칸만 방문 표시를 하지 않는 게 처음엔 어색했는데, **사이클을 닫으려면 그 칸은 열어 둬야** 한다.

4.  모든 칸에서 출발해 보는 게 낭비 같았지만, 색이 다르면 바로 끊기기 때문에 생각보다 빨리 끝났다.
