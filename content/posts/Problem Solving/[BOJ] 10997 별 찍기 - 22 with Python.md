---
author: ["Jxun-h"]
title: "[BOJ] 10997 별 찍기 - 22 with Python"
date: "2026-12-09 17:00:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "재귀", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10997" target="_blank">BOJ 10997 별 찍기 - 22</a>

<br>

### 💡 조건

1.  첫째 줄에 N이 주어진다. (1 ≤ N ≤ 100)

2.  예제를 보고 규칙을 유추해 별을 찍는다.

3.  **소용돌이 모양**으로, 바깥 테두리 안에 한 칸 건너 다음 테두리가 들어가는 구조가 N겹 반복된다.

4.  각 테두리는 왼쪽 위에서 입구가 한 칸 뚫려 안쪽으로 이어진다.

5.  **구현, 재귀 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1
```

#### 실행결과 1

```py
*
```

#### 예제 2

```py
2
```

#### 실행결과 2

```py
*****
*
* ***
* * *
* * *
*   *
*****
```

#### 예제 3

```py
3
```

#### 실행결과 3

```py
*********
*
* *******
* *     *
* * *** *
* * * * *
* * * * *
* *   * *
* ***** *
*       *
*********
```

#### 예제 4

```py
4
```

#### 실행결과 4

```py
*************
*
* ***********
* *         *
* * ******* *
* * *     * *
* * * *** * *
* * * * * * *
* * * * * * *
* * *   * * *
* * ***** * *
* *       * *
* ********* *
*           *
*************
```

<br>

### ⌨️ 문제 풀이

1.  줄 단위로 규칙을 찾기 어려운 모양이라, **격자를 공백으로 채워 두고 좌표에 별을 찍는** 방식으로 풀었다.

2.  N겹일 때 격자의 크기는 가로 `4(N-1)+1`, 세로 `4(N-1)+3` 이다.

    ```py
    row = 4 * (n - 1) + 1
    col = 4 * (n - 1) + 3
    Map = [[' '] * row for _ in range(col)]
    ```

3.  `draw_stars(depth, idx)` 가 한 겹을 그린다.
    `idx` 는 그 겹이 시작하는 좌표이고, 위아래 가로줄과 좌우 세로줄을 각각 채운다.

4.  테두리를 다 그린 뒤 **입구 한 칸을 공백으로 지우고**, 안쪽으로 이어지는 별 하나를 찍는다.

    ```py
    Map[idx + 1][idx + r - 1] = ' '
    Map[idx + 2][idx + r - 2] = '*'
    ```

5.  그리고 `draw_stars(depth - 1, idx + 2)` 로 **두 칸 안쪽에서 다음 겹**을 그린다.
    `depth` 가 1이 되면 세로로 별 세 개만 찍고 멈춘다.

6.  출력할 때 두 번째 줄은 별 하나만 남는 줄이라 따로 처리했고, 나머지는 격자를 그대로 이어 붙여 찍는다.

7.  N이 1이면 격자를 만들 것도 없이 별 하나만 출력하고 끝낸다.

<br>

### 🖥 소스 코드

```py
import sys


def draw_stars(depth, idx):
    if depth == 1:
        Map[idx][idx] = '*'
        Map[idx + 1][idx] = '*'
        Map[idx + 2][idx] = '*'
        return

    r = 4 * (depth - 1) + 1
    c = 4 * (depth - 1) + 3

    for i in range(idx, r + idx):
        Map[idx][i] = '*'
        Map[idx + r + 1][i] = '*'
    for i in range(idx, c + idx):
        Map[i][idx] = '*'
        Map[i][idx + r - 1] = '*'

    Map[idx + 1][idx + r - 1] = ' '
    Map[idx + 2][idx + r - 2] = '*'

    draw_stars(depth - 1, idx + 2)
    return


n = int(input())

if n == 1:
    print('*')
    sys.exit()

row = 4 * (n - 1) + 1
col = 4 * (n - 1) + 3

Map = [[' '] * row for _ in range(col)]

draw_stars(n, 0)

for i in range(col):
    if i == 1:
        print('*')
        continue
    for j in range(row):
        print(Map[i][j], end="")
    print("")
```

<br>

### 💾 느낀점

별 찍기 중에서는 손에 꼽게 까다로웠다. 줄마다 규칙을 세우려다 포기하고 격자에 좌표로 찍는 쪽으로 방향을 바꿨다.
한 겹을 그리는 함수를 만들고 좌표만 안쪽으로 밀어 재귀로 넘기니 겹의 수와 상관없이 같은 코드로 처리됐다.
