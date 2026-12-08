---
author: ["Jxun-h"]
title: "[BOJ] 10971 외판원 순회 2 with Python"
date: "2026-12-08 09:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10971" target="_blank">BOJ 10971 외판원 순회 2</a>

<br>

### 💡 조건

1.  **외판원 순회 문제**는 1번부터 N번까지 번호가 매겨진 도시들이 있고, 도시들 사이에 길이 있을 때,  
    모든 도시를 거쳐 다시 원래 도시로 돌아오는 **순회 경로 중 가장 적은 비용**을 구하는 문제다.

2.  각 도시를 **한 번씩만** 방문해야 하고, 한 번 이동한 길은 다시 이동할 수 있다.

3.  첫째 줄에 도시의 수 N이 주어진다. (2 ≤ N ≤ 10)

4.  다음 N개의 줄에 비용 행렬이 주어진다. 각 성분은 1,000,000 이하의 양의 정수이며 **갈 수 없는 경우는 0** 이 주어진다.

5.  W[i][j]는 도시 i에서 j로 가기 위한 비용을 나타낸다. 항상 순회할 수 있는 경우만 입력으로 주어진다.

6.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
0 10 15 20
5 0 9 10
6 13 0 12
8 8 9 0
```

#### 실행결과 1

```py
35
```

<br>

### ⌨️ 문제 풀이

1.  N이 **10 이하**라 순열을 전부 만들어 봐도 된다. 많아야 9! = 362,880 가지다.

2.  `visited` 에 지금까지 들른 도시를 순서대로 담고, 재귀로 한 도시씩 늘려 나간다.

3.  `solve(start, k, res)` 는 **출발 도시 `start`**, **지금 있는 도시 `k`**, **지금까지의 비용 `res`** 를 들고 다닌다.

4.  아직 안 간 도시 중 **길이 있는 곳**으로만 간다. 비용이 0이면 길이 없는 것이다.

    ```py
    if i not in visited and board[k][i] != 0:
        visited.append(i)
        solve(start, i, res + board[k][i])
        visited.pop()
    ```

5.  `visited.pop()` 으로 되돌리는 게 백트래킹이다.

6.  모든 도시를 다 들렀으면 **마지막 도시에서 출발 도시로 돌아가는 길**이 있는지 확인한다.

    ```py
    if board[visited[-1]][start] != 0:
        res += board[visited[-1]][start]
        ans = min(ans, res)
    ```

7.  돌아가는 길이 없으면 순회가 완성되지 않으므로 그 경로는 버린다.

8.  출발 도시를 0번부터 N-1번까지 바꿔 가며 전부 돌린다.  
    사실 순회라 어디서 출발하든 같은 답이 나오지만, 이렇게 두면 생각할 게 줄어든다.

9.  `ans` 는 아주 큰 값으로 시작해서 최솟값으로 갱신한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
arr = [x for x in range(n)]
board = []
ans = int(1e11)
for _ in range(n):
    board.append(list(map(int, stdin.readline().split())))


def solve(start, k, res):
    if len(visited) == n:
        global ans
        if board[visited[-1]][start] != 0:
            res += board[visited[-1]][start]
            ans = min(ans, res)
        return

    for i in range(n):
        if i not in visited and board[k][i] != 0:
            visited.append(i)
            solve(start, i, res + board[k][i])
            visited.pop()


for i in range(n):
    visited = [i]
    solve(i, i, 0)

print(ans)
```

<br>

### 💾 느낀점

1.  **N이 10이면 9!** 이라는 계산이 먼저 나와야 하는 문제였다.  
    36만 가지라 파이썬으로도 충분히 돈다.

2.  순회라서 **출발점을 고정해도 된다**는 걸 나중에 알았다.  
    그렇게 하면 시간이 N배 줄어드는데, 돌아가니까 그대로 뒀다.

3.  마지막에 출발점으로 돌아가는 길을 확인하는 부분을 빼먹기 쉽다.  
    "순회"라는 단어에 돌아오는 것까지 들어 있다.

4.  비용 0이 "길 없음"이라는 게 처음엔 헷갈렸다.  
    비용이 0인 길이 아니라 아예 길이 없다는 뜻이다.
