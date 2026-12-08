---
author: ["Jxun-h"]
title: "[BOJ] 18428 감시 피하기 with Python"
date: "2026-12-08 09:12:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18428" target="_blank">BOJ 18428 감시 피하기</a>

<br>

### 💡 조건

1.  N × N 크기의 복도가 있다. 특정한 위치에는 **선생님(T), 학생(S), 장애물(O)** 이 위치할 수 있다.

2.  각 선생님들은 자신의 위치에서 **상, 하, 좌, 우 4가지 방향**으로 감시를 진행한다.

3.  복도에 **장애물이 위치한 경우 선생님은 장애물 뒤편의 학생들은 볼 수 없다.**  
    장애물로 막히기 전까지는 아무리 멀어도 모두 볼 수 있다.

4.  학생들은 복도의 **빈 칸 중에서 정확히 3개**의 장애물을 설치해야 한다.

5.  첫째 줄에 자연수 N이 주어진다. (3 ≤ N ≤ 6) 둘째 줄부터 N개의 줄에 복도의 정보가 주어진다.  
    학생은 `S`, 선생님은 `T`, 빈 칸은 `X` 이다.

6.  장애물 3개를 설치해 **모든 학생이 감시를 피할 수 있으면 `YES`**, 아니면 `NO` 를 출력한다.

7.  **백트래킹, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
X S X X T
T X S X X
X X X X X
X T X X X
X X T X X
```

#### 실행결과 1

```py
YES
```

#### 예제 2

```py
4
S S S T
X X X X
X X X X
T T T X
```

#### 실행결과 2

```py
NO
```

<br>

### ⌨️ 문제 풀이

1.  N이 **6 이하**라 빈 칸이 많아야 36개다.  
    그중 3개를 고르는 경우가 C(36, 3) = 7,140 가지라 전부 해 봐도 된다.

2.  입력을 받으면서 **선생님 좌표를 `tc` 에 모아** 둔다. 검사할 때 선생님만 보면 되기 때문이다.

3.  `check(t, board)` 는 선생님 한 명이 **네 방향으로 쭉 보면서** 학생을 발견하는지 확인한다.

4.  방향마다 **장애물 `O` 를 만나면 거기서 끊고**, **학생 `S` 를 만나면 들킨 것**이라 `False` 를 돌려준다.

    ```py
    for a in range(x + 1, n):
        if board[a][y] == 'O':
            break
        if board[a][y] == 'S':
            return False
    ```

5.  네 방향을 각각 따로 적었다. 아래, 오른쪽, 위, 왼쪽 순서다.

6.  `solutions(cnt)` 는 빈 칸에 장애물을 하나씩 놓는다. 3개를 다 놓으면 **모든 선생님을 검사**한다.

    ```py
    if cnt == 3:
        for t in tc:
            if not check(t, board):
                return False
        return True
    ```

7.  한 명이라도 학생을 보면 실패다. 전부 통과해야 `True` 다.

8.  놓았다가 실패하면 다시 `X` 로 되돌리는 백트래킹이다.

9.  `cnt` 를 함수 안에서 직접 늘렸다 줄이는 방식이라 인자로 `cnt + 1` 을 넘기는 것과 결과는 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
board = []
tc = []
for i in range(n):
    data = list(stdin.readline().split())
    board.append(data)
    for j in range(n):
        if data[j] == 'T':
            tc.append((i, j))


def check(t, board):
    x, y = t

    for a in range(x + 1, n):
        if board[a][y] == 'O':
            break

        if board[a][y] == 'S':
            return False

    for b in range(y + 1, n):
        if board[x][b] == 'O':
            break

        if board[x][b] == 'S':
            return False

    for c in range(x - 1, -1, -1):
        if board[c][y] == 'O':
            break
        if board[c][y] == 'S':
            return False

    for d in range(y - 1, -1, -1):
        if board[x][d] == 'O':
            break
        if board[x][d] == 'S':
            return False

    return True


def solutions(cnt):
    if cnt == 3:
        for t in tc:
            if not check(t, board):
                return False

        return True

    else:
        for i in range(n):
            for j in range(n):
                if board[i][j] == 'X':
                    board[i][j] = 'O'
                    cnt += 1
                    if solutions(cnt):
                        return True
                    board[i][j] = 'X'
                    cnt -= 1
        return False


if solutions(0):
    print('YES')
else:
    print('NO')
```

<br>

### 💾 느낀점

1.  **"정확히 3개"** 라는 조건 덕분에 경우의 수가 작게 묶였다.  
    개수가 가변이었으면 훨씬 복잡했을 것이다.

2.  감시 방향을 네 개 함수로 나눌까 하다가 한 함수 안에 네 개의 반복문으로 적었다.  
    방향 배열로 묶는 것보다 길지만, 어디서 끊기는지는 더 잘 보였다.

3.  장애물을 더 놓는 게 손해인 경우는 없으므로 "정확히 3개"와 "3개 이하"가 같은 답을 낸다.  
    그래도 문제가 정확히 3개라고 했으니 그대로 따랐다.

4.  빈 칸을 중복 없이 고르도록 제한하지 않아서 같은 조합을 순서만 바꿔 여러 번 본다.  
    N이 6뿐이라 그대로 통과했지만 정리할 여지가 있는 코드다.
