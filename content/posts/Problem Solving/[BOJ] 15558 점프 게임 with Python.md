---
author: ["Jxun-h"]
title: "[BOJ] 15558 점프 게임 with Python"
date: "2026-12-07 18:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "BFS", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15558" target="_blank">BOJ 15558 점프 게임</a>

<br>

### 💡 조건

1.  지도는 총 **2개의 줄**로 나누어져 있으며 각 줄은 N개의 칸으로 나누어져 있다.  
    **0은 위험한 칸, 1은 안전한 칸**이다.

2.  가장 처음에 유저는 **왼쪽 줄의 1번 칸** 위에 서 있으며, 매 초마다 아래 세 가지 행동 중 하나를 해야 한다.

3.  **한 칸 앞으로** 이동한다. (i → i+1)

4.  **한 칸 뒤로** 이동한다. (i → i-1)

5.  **반대편 줄로 점프**한다. 이때 원래 있던 칸보다 **k칸 앞의 칸**으로 이동해야 한다.

6.  **N번 칸보다 더 큰 칸으로 이동하는 경우에는 게임을 클리어**한 것이다.

7.  1초에 한 칸씩 **각 줄의 첫 칸이 사라진다.** 1초가 지나면 1번 칸, 2초가 지나면 2번 칸이 사라진다.  
    유저가 먼저 움직이고 칸이 사라진다.

8.  첫째 줄에 N과 k가 주어진다. (1 ≤ N, k ≤ 100,000) 왼쪽 줄의 1번 칸은 항상 안전한 칸이다.

9.  클리어할 수 있으면 **1**, 없으면 **0** 을 출력한다.

10. **BFS 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 3
1110110
1011001
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
6 2
110101
011001
```

#### 실행결과 2

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  상태는 `(줄, 칸)` 두 개지만 **시간이 지날수록 갈 수 있는 칸이 줄어든다**는 점이 다르다.  
    그래서 BFS 를 **초 단위로 끊어서** 돌려야 한다.

2.  `board` 는 두 줄을 숫자 리스트로 받고 **맨 뒤에 1을 하나 붙여** 둔다.  
    끝 칸을 넘어가는 경우를 범위 검사 없이 넘길 수 있다.

    ```py
    board.append(list(map(int, list(stdin.readline().rstrip()))) + [1])
    ```

3.  바깥 `while q` 한 바퀴가 **1초**다. 안쪽에서는 `len(q)` 만큼만 꺼내서 그 초에 있던 위치만 처리한다.

4.  한 바퀴를 시작할 때 **`sec` 번째 칸을 두 줄 모두 지운다.** 지운 칸은 `board` 를 0으로 만들어 두면 다시 못 들어간다.

    ```py
    visited[0][sec] = 0
    board[0][sec] = 0
    ```

5.  유저가 먼저 움직이고 칸이 사라지는 규칙 때문에, **`sec` 초가 지난 뒤의 위치는 반드시 `sec` 번째 칸보다 뒤**여야 한다.  
    칸을 먼저 지우고 이동을 검사하는 순서가 이 규칙을 그대로 표현한다.

6.  이동은 `[(0, 1), (0, -1), (1, k)]` 세 가지다. 앞의 값이 1이면 **줄을 바꾼다**는 뜻이다.

    ```py
    if tf == 1:
        pos = (pos + 1) % 2
    ```

7.  `now + mv > n` 이면 N번 칸을 넘어선 것이므로 바로 1을 돌려준다.

8.  안전한 칸이고 아직 안 간 곳이면 큐에 넣고 방문 표시를 한다.

9.  큐가 다 비면 더 이상 갈 데가 없다는 뜻이라 0을 돌려준다.  
    칸이 계속 사라지므로 큐는 반드시 언젠가 빈다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, k = map(int, stdin.readline().split())
board = []
for p in range(2):
    board.append(list(map(int, list(stdin.readline().rstrip()))) + [1])


def bfs(pos, num):
    q = deque()
    sec = 0
    q.append((pos, num))
    visited = [[1] * (n + 1) for _ in range(2)]

    while q:
        visited[0][sec] = 0
        board[0][sec] = 0
        visited[1][sec] = 0
        board[1][sec] = 0

        for _ in range(len(q)):
            pos, now = q.popleft()

            for tf, mv in [(0, 1), (0, -1), (1, k)]:

                if tf == 1:
                    pos = (pos + 1) % 2

                if now + mv > n:
                    return 1

                if now + mv > -1 and board[pos][now + mv] == 1:
                    if visited[pos][now + mv] == 1:
                        q.append((pos, now + mv))
                        visited[pos][now + mv] = 0

        sec += 1

    return 0


print(bfs(0, 0))
```

<br>

### 💾 느낀점

1.  **시간이 지나면 지도가 바뀌는** 문제라 평소의 BFS 와 감각이 달랐다.  
    초 단위로 끊어서 돌려야 한다는 걸 알고 나니 틀은 금방 잡혔다.

2.  "유저가 먼저 움직이고 칸이 사라진다"는 문장이 **칸을 먼저 지우느냐 나중에 지우느냐**를 가른다.  
    한 칸 차이로 답이 달라져서 예제를 손으로 따라가며 맞춰 봤다.

3.  `board` 뒤에 1을 하나 붙여 둔 건 사소한 요령인데 조건문이 한결 깔끔해졌다.

4.  큐가 반드시 빈다는 보장이 있어서 종료 조건을 따로 걱정하지 않아도 됐다.  
    칸이 계속 사라지는 설정이 오히려 도움이 된 셈이다.
