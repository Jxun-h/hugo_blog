---
author: ["Jxun-h"]
title: "[BOJ] 2630 색종이 만들기 with Python"
date: "2026-12-15 21:56:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분할 정복", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2630" target="_blank">BOJ 2630 색종이 만들기</a>

<br>

### 💡 조건

1.  N × N 색종이가 **하얀색(0)과 파란색(1)** 으로 칠해져 있다.

2.  전체가 같은 색이 아니면 **네 등분**해 같은 과정을 반복한다.

3.  최종적으로 남는 **하얀색 종이와 파란색 종이의 개수**를 출력한다.

4.  N은 2의 거듭제곱이다.

5.  **분할 정복, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8
1 1 0 0 0 0 1 1
1 1 0 0 0 0 1 1
0 0 0 0 1 1 0 0
0 0 0 0 1 1 0 0
1 0 0 0 1 1 1 1
0 1 0 0 1 1 1 1
0 0 1 1 1 1 1 1
0 0 1 1 1 1 1 1
```

#### 실행결과 1

```py
9
7
```

<br>

### ⌨️ 문제 풀이

1.  구간의 **합을 보면 색이 하나인지** 알 수 있다.
    모두 1이면 합이 칸 수와 같고, 모두 0이면 합이 0이다.

    ```py
    if (b_sum != mode ** 2 and code == 1) or (b_sum != 0 and code == 0):
    ```

2.  색이 섞여 있으면 **네 조각으로 나눠** 각각 다시 확인한다.

3.  칸이 하나가 되면 그 칸의 색을 세고 끝낸다.

4.  하얀색과 파란색을 각각 한 번씩 세어 두 줄로 출력한다.

5.  1780(종이의 개수)과 같은 구조이고, 9등분이 4등분으로 바뀐 형태다.

6.  조각마다 리스트를 새로 만들면 메모리를 더 쓰므로, 좌표 범위만 넘기는 쪽이 가볍다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 9)

n = int(stdin.readline())
board = []
for _ in range(n):
    board.append(list(map(int, stdin.readline().split())))


def solve(code, mode, new_board):
    temp = 0
    b_sum = 0
    for i in range(mode):
        b_sum += sum(new_board[i])

    if mode == 1:
        for i in range(mode):
            for j in range(mode):
                if new_board[i][j] == code:
                    temp += 1
        return temp

    if (b_sum != mode ** 2 and code == 1) or (b_sum != 0 and code == 0):
        sep_board_1 = [x[:mode // 2] for x in new_board[:mode // 2]]
        sep_board_2 = [x[mode // 2:] for x in new_board[:mode // 2]]
        sep_board_3 = [x[:mode // 2] for x in new_board[mode // 2:]]
        sep_board_4 = [x[mode // 2:] for x in new_board[mode // 2:]]

        temp += solve(code, mode // 2, sep_board_1)
        temp += solve(code, mode // 2, sep_board_2)
        temp += solve(code, mode // 2, sep_board_3)
        temp += solve(code, mode // 2, sep_board_4)
    else:
        return temp + 1

    return temp


mode = n
res0 = solve(0, mode, board)
res1 = solve(1, mode, board)

print(res0)
print(res1)
```

<br>

### 💾 느낀점

2차원 분할 정복의 기본 문제라, 앞서 푼 9등분 문제와 나란히 보면 틀이 같다는 것이 분명하다.
색이 하나인지를 합으로 판정하는 요령 덕분에 조건문이 짧아졌다.
