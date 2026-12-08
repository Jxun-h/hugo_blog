---
author: ["Jxun-h"]
title: "[BOJ] 20207 달력 with Python"
date: "2026-12-08 19:51:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20207" target="_blank">BOJ 20207 달력</a>

<br>

### 💡 조건

1.  1일부터 365일까지의 달력에 일정 N개가 있고, 각 일정은 시작일과 종료일을 포함한다.

2.  **연속된 두 일자에 각각 일정이 하나 이상** 있으면 그 일정들은 이어진 것으로 보고
    **하나의 직사각형**에 함께 들어간다.

3.  직사각형의 가로는 그 구간의 **길이**, 세로는 그 구간에서 **겹친 일정 수의 최댓값**이다.
    모든 직사각형의 면적의 합을 출력한다.

4.  N은 1,000 이하이고 1 ≤ S ≤ E ≤ 365 이다.

5.  **그리디 알고리즘, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
2 4
4 5
5 6
5 7
7 9
11 12
12 12
```

#### 실행결과 1

```py
28
```

#### 예제 2

```py
5
1 9
8 9
4 6
3 4
2 5
```

#### 실행결과 2

```py
36
```

<br>

### ⌨️ 문제 풀이

1.  날짜가 365까지뿐이므로 **하루 단위 배열**에 일정 수를 그대로 쌓는 것이 가장 단순하다.

    ```py
    for i in range(s, e + 1):
        board[i] += 1
    ```

2.  1일부터 훑으면서 일정이 있는 날이 이어지는 동안
    가로 `col` 을 하나씩 늘리고 세로 `row` 에는 그 구간의 최댓값을 기록한다.

3.  일정이 없는 날을 만나면 구간이 끊긴 것이므로 `row * col` 을 더하고 둘 다 0으로 되돌린다.

    ```py
    else:
        res += row * col
        row = 0
        col = 0
    ```

4.  **마지막 구간은 반복문 안에서 더해지지 않는다.**
    달력의 끝까지 일정이 이어지면 빈 날을 만나지 못하기 때문이다. 그래서 밖에서 한 번 더 더해 준다.

5.  붙어 있는 날짜(앞 일정의 끝 다음 날에 다른 일정이 시작)도 **연속**으로 본다는 점을 놓치면 안 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
board = [0] * 366
last_days = 0

for _ in range(n):
    s, e = map(int, input().split(' '))
    last_days = max(last_days, e)
    for i in range(s, e + 1):
        board[i] += 1

row, col, res = 0, 0, 0

for i in range(1, last_days + 1):
    if board[i] != 0:
        row = max(row, board[i])
        col += 1
    else:
        res += row * col
        row = 0
        col = 0

res += row * col
print(res)
```

<br>

### 💾 느낀점

직사각형이라는 말에 2차원 배열을 떠올렸는데, 실제로 필요한 것은 하루당 개수 하나였다.
마지막 구간을 반복문 밖에서 더하는 부분이 전형적인 실수 자리라 특히 신경 썼다.
