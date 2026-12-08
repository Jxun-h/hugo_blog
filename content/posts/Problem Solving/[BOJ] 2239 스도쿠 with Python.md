---
author: ["Jxun-h"]
title: "[BOJ] 2239 스도쿠 with Python"
date: "2026-12-08 09:03:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "백트래킹", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2239" target="_blank">BOJ 2239 스도쿠</a>

<br>

### 💡 조건

1.  스도쿠는 9 × 9 크기의 보드에서 **각 행, 각 열, 그리고 9개의 3 × 3 보드**에 1부터 9까지의 숫자가 **중복 없이** 나타나도록 채우는 퍼즐이다.

2.  하다 만 스도쿠 퍼즐이 주어졌을 때 마저 끝내는 프로그램을 작성한다.

3.  9개의 줄에 9개의 숫자로 보드가 입력된다. 아직 숫자가 채워지지 않은 칸에는 **0** 이 주어진다.

4.  9개의 줄에 9개의 숫자로 답을 출력한다.

5.  답이 여러 개 있다면 그중 **사전식으로 앞서는 것**을 출력한다. 즉 81자리의 수가 제일 작은 경우를 출력한다.

6.  **백트래킹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
103000509
002109400
000704000
300502006
060000050
700803004
000401000
009205800
804000107
```

#### 실행결과 1

```py
143628579
572139468
986754231
391542786
468917352
725863914
237481695
619275843
854396127
```

<br>

### ⌨️ 문제 풀이

1.  빈 칸마다 1부터 9까지 넣어 보고 안 되면 되돌리는 **백트래킹**이다.  
    문제는 매번 "이 숫자를 써도 되나"를 확인하는 비용이다.

2.  그래서 **행·열·3×3 박스마다 어떤 숫자를 썼는지 표를 따로 들고 다닌다.**

    ```py
    c1 = [[False] * 10 for _ in range(9)]   # 행
    c2 = [[False] * 10 for _ in range(9)]   # 열
    c3 = [[False] * 10 for _ in range(9)]   # 3x3 박스
    ```

3.  박스 번호는 `(x // 3) * 3 + (y // 3)` 으로 계산한다. 0부터 8까지 나온다.

4.  칸 번호 `n` 을 0부터 80까지 하나로 세고, `x = n // 9`, `y = n % 9` 로 좌표를 뽑는다.  
    이렇게 하면 **왼쪽 위에서 오른쪽 아래 순서**로 자연스럽게 채워진다.

5.  이미 숫자가 있는 칸은 건너뛴다.

    ```py
    if arr[x][y]:
        return solve(n + 1)
    ```

6.  빈 칸이면 **1부터 9까지 작은 숫자부터** 시도한다.  
    앞쪽 칸에 작은 숫자가 먼저 들어가므로 **처음 찾은 답이 곧 사전순 최소**다.

7.  세 표를 모두 확인하고 통과하면 표를 켜고 내려간다. 실패하면 표를 끄고 칸도 0으로 되돌린다.

    ```py
    c1[x][i] = c2[y][i] = c3[calc(x, y)][i] = True
    arr[x][y] = i
    if solve(n + 1):
        return True
    c1[x][i] = c2[y][i] = c3[calc(x, y)][i] = False
    arr[x][y] = 0
    ```

8.  81번 칸까지 가면 완성이므로 출력하고 `True` 를 올려 보내 전체를 끝낸다.

9.  시작 전에 이미 채워진 숫자들로 세 표를 미리 켜 둔다. 이걸 빼먹으면 중복이 생긴다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 6)

arr = []
for _ in range(9):
    arr.append(list(map(int, list(stdin.readline().rstrip()))))
c1 = [[False] * 10 for _ in range(9)]
c2 = [[False] * 10 for _ in range(9)]
c3 = [[False] * 10 for _ in range(9)]


def calc(x, y):
    return (x // 3) * 3 + (y // 3)


def solve(n):
    if n == 81:
        for i in arr:
            print(''.join(map(str, i)))
        return True

    x = n // 9
    y = n % 9

    if arr[x][y]:
        return solve(n + 1)

    else:
        for i in range(1, 10):
            if not c1[x][i] and not c2[y][i] and not c3[calc(x, y)][i]:
                c1[x][i] = c2[y][i] = c3[calc(x, y)][i] = True
                arr[x][y] = i
                if solve(n + 1):
                    return True
                c1[x][i] = c2[y][i] = c3[calc(x, y)][i] = False
                arr[x][y] = 0

    return False


for i in range(9):
    for j in range(9):
        if arr[i][j]:
            c1[i][arr[i][j]] = True
            c2[j][arr[i][j]] = True
            c3[calc(i, j)][arr[i][j]] = True

solve(0)
```

<br>

### 💾 느낀점

1.  **검사 표를 미리 만들어 두는 것**이 스도쿠의 핵심이었다.  
    매번 행과 열과 박스를 훑으면 같은 일을 수없이 반복하게 된다.

2.  "사전순으로 가장 작은 답"이라는 조건이 까다로워 보였는데, **칸을 앞에서부터, 숫자를 작은 것부터** 보면 저절로 해결됐다.  
    처음 찾은 답을 그대로 내면 된다.

3.  박스 번호를 구하는 식 `(x // 3) * 3 + (y // 3)` 은 외워 두는 게 편하다.  
    매번 유도하려니 헷갈렸다.

4.  칸을 2차원 좌표가 아니라 0~80 번호 하나로 다루니 재귀가 깔끔해졌다.  
    "다음 칸"이 그냥 `n + 1` 이다.
