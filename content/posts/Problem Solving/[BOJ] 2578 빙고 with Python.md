---
author: ["Jxun-h"]
title: "[BOJ] 2578 빙고 with Python"
date: "2026-12-15 17:52:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2578" target="_blank">BOJ 2578 빙고</a>

<br>

### 💡 조건

1.  5 × 5 빙고판에 1부터 25까지의 수가 적혀 있다.

2.  사회자가 부르는 수를 차례로 지우다가, 가로·세로·대각선 중
    **다섯 칸이 모두 지워진 줄**이 생기면 그 줄에 선을 긋는다.

3.  선이 **세 개 이상** 그어지는 순간, 그때까지 사회자가 부른 수의 개수를 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
11 12 2 24 10
16 1 13 3 25
6 20 5 21 17
19 4 8 14 9
22 15 7 23 18
5 10 7 16 2
4 22 8 17 13
3 18 1 6 25
12 19 23 14 21
11 24 9 20 15
```

#### 실행결과 1

```py
15
```

<br>

### ⌨️ 문제 풀이

1.  빙고판과 같은 크기의 **지워짐 표시판**(`bingo_tf`)을 따로 두고 True/False로 관리했다.

2.  부른 수의 위치를 매번 찾으면 느리므로, 처음에 **수 → 좌표 딕셔너리**를 만들어 뒀다.

    ```py
    num_xy[data[j]] = (i, j)
    ```

3.  수를 부를 때마다 해당 칸을 True로 바꾸고 줄 수를 센다.

4.  줄 세기는 네 갈래다.
    가로 다섯 줄은 `False in bingo_tf[i]` 로 한 번에 확인하고,
    세로 다섯 줄과 대각선 두 줄은 다섯 칸을 돌며 하나라도 False면 중단한다.

5.  선이 세 개가 되려면 적어도 **12개**를 불러야 하므로,
    그 전에는 줄 세기를 아예 하지 않도록 했다.

    ```py
    if ans >= 12:
        if find_bingo():
    ```

6.  조건을 만족하는 순간 개수를 출력하고 `exit()` 로 바로 끝낸다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

bingo_tf = [[False] * 5 for _ in range(5)]
bingo_board = []
num_xy = {}


def find_bingo():
    cnt = 0
    for i in range(5):
        if False in bingo_tf[i]:
            continue
        else:
            cnt += 1

    for i in range(5):
        state = True
        for j in range(5):
            if bingo_tf[j][i] is False:
                state = False
                break
        if state:
            cnt += 1

    state = True
    for i in range(5):
        if bingo_tf[i][i] is False:
            state = False
            break

    if state:
        cnt += 1

    state = True
    for i, j in zip(range(5), range(4, -1, -1)):
        if bingo_tf[i][j] is False:
            state = False
            break

    if state:
        cnt += 1

    return True if cnt >= 3 else False


for i in range(5):
    data = list(map(int, stdin.readline().split()))
    bingo_board.append(data)
    for j in range(5):
        num_xy[data[j]] = (i, j)

ans = 0
for i in range(5):
    data = list(map(int, stdin.readline().split()))
    for j in range(5):
        call_number = data[j]
        x, y = num_xy[call_number]
        bingo_tf[x][y] = True

        ans += 1
        if ans >= 12:
            if find_bingo():
                print(ans)
                exit()
```

<br>

### 💾 느낀점

줄을 세는 조건이 가로·세로·대각선 네 갈래라 함수로 묶지 않으면 본문이 금방 지저분해진다.
12개 전에는 빙고가 될 수 없다는 점을 이용해 불필요한 검사를 건너뛰도록 한 부분이 마음에 든다.
