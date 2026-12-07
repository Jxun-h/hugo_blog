---
author: ["Jxun-h"]
title: "[BOJ] 16174 점프왕 쩰리 (Large) with Python"
date: "2026-12-07 04:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "그래프 이론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16174" target="_blank">BOJ 16174 점프왕 쩰리 (Large)</a>

<br>

### 💡 조건

1.  쩰리는 **정사각형 구역 내부에서만** 움직일 수 있고, 밖으로 나가면 패배한다.

2.  출발점은 항상 **가장 왼쪽 가장 위 칸**이다.

3.  이동 가능한 방향은 **오른쪽과 아래뿐**이다.

4.  **가장 오른쪽 가장 아래 칸에 도달하는 순간 승리**로 게임이 끝난다.

5.  한 번에 이동할 수 있는 칸의 수는 **현재 밟고 있는 칸에 쓰여 있는 수만큼**이다.  
    그보다 많거나 적게 움직일 수 없다.

6.  도달할 수 있으면 `HaruHaru`, 없으면 `Hing` 을 출력한다.

7.  **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 1 10
1 5 1
2 2 -1
```

#### 실행결과 1

```py
HaruHaru
```

#### 예제 2

```py
3
2 2 1
2 2 2
1 2 -1
```

#### 실행결과 2

```py
Hing
```

<br>

### ⌨️ 문제 풀이

1.  칸마다 **뛰는 거리가 정해져 있으므로** 갈 수 있는 곳은 오른쪽 하나, 아래 하나뿐이다.  
    선택지가 둘뿐이라 **BFS 로 퍼뜨리면서** 도착 칸에 닿는지 보면 된다.

2.  큐에 **좌표와 그 칸의 값**을 함께 넣는다.  
    값은 그 자리에서 몇 칸을 뛸지를 정한다.

    ```py
    q.append((0, 0, board[0][0]))
    ```

3.  다음 칸은 두 가지다.

    ```py
    아래쪽 : (x + mv, y)
    오른쪽 : (x, y + mv)
    ```

4.  **구역을 벗어나면 그 길은 버린다.** 범위를 확인하는 조건 하나로 처리된다.

5.  **이미 가 본 칸은 다시 가지 않는다.**  
    같은 칸에 두 번 와도 그 뒤는 똑같기 때문에 다시 볼 필요가 없다.  
    그래서 방문 표를 두고 한 번씩만 큐에 넣는다.

6.  꺼낸 칸이 **오른쪽 맨 아래**면 바로 승리다.  
    도착 칸의 값이 -1 이라도 도착하는 순간 끝나므로 신경 쓰지 않아도 된다.

7.  큐가 빌 때까지 도착하지 못하면 갈 수 있는 길이 없다는 뜻이므로 `Hing` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n = int(stdin.readline())
board = []
for _ in range(n):
    board.append(list(map(int, stdin.readline().split())))


def bfs():
    q = deque()
    q.append((0, 0, board[0][0]))
    visited = [[1] * n for _ in range(n)]
    visited[0][0] = 0

    while q:
        x, y, mv = q.popleft()

        if x == n - 1 == y:
            return True

        for i in range(2):
            if i == 0:
                nx, ny = mv + x, y
            else:
                nx, ny = x, mv + y

            if -1 < nx < n and -1 < ny < n:
                if visited[nx][ny] == 1:
                    visited[nx][ny] = 0
                    q.append((nx, ny, board[nx][ny]))

    return False


if bfs():
    print("HaruHaru")
else:
    print("Hing")
```

<br>

### 💾 느낀점

1.  **뛰는 거리가 칸마다 정해져 있다**는 조건 덕분에 갈림길이 둘뿐이라 BFS 가 바로 맞았다.  
    거리를 자유롭게 고를 수 있었다면 훨씬 복잡해졌을 것이다.

2.  방문 표를 두지 않으면 같은 칸을 반복해서 큐에 넣게 된다.  
    **같은 상태를 두 번 보지 않는다**는 원칙이 여기서도 그대로 적용됐다.

3.  도착 칸의 -1 을 어떻게 처리할지 고민했는데,  
    **도착하는 순간 끝난다**는 조건을 다시 읽고 나니 아무것도 안 해도 된다는 걸 알았다.
