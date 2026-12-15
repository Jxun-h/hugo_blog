---
author: ["Jxun-h"]
title: "[BOJ] 15973 두 박스 with Python"
date: "2026-12-15 19:42:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15973" target="_blank">BOJ 15973 두 박스</a>

<br>

### 💡 조건

1.  축에 평행한 **직사각형 두 개**가 좌표로 주어진다.

2.  두 박스가 **내부까지 겹치면 FACE**, **선분에서 만나면 LINE**,
    **한 점에서 만나면 POINT**, **만나지 않으면 NULL** 을 출력한다.

3.  좌표는 10억 이하의 정수다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 2 3 5
3 5 8 11
```

#### 실행결과 1

```py
POINT
```

#### 예제 2

```py
3 5 9 10
5 4 8 11
```

#### 실행결과 2

```py
FACE
```

#### 예제 3

```py
1 2 3 5
9 3 12 7
```

#### 실행결과 3

```py
NULL
```

#### 예제 4

```py
3 5 9 10
9 3 12 7
```

#### 실행결과 4

```py
LINE
```

<br>

### ⌨️ 문제 풀이

1.  겹치는 영역의 **가로 길이와 세로 길이**를 구하면 네 경우가 한 번에 갈린다.
    겹치는 가로는 `min(bx, dx) - max(ax, cx)`, 세로는 `min(by, dy) - max(ay, cy)` 다.

2.  둘 다 양수면 FACE, 하나가 0이고 하나가 양수면 LINE,
    둘 다 0이면 POINT, 하나라도 음수면 NULL이다.

3.  제출한 코드는 이 식을 쓰지 않고 **경우를 하나씩 나열해** 판정한다.
    `line`, `point`, `null` 함수를 차례로 확인하고 모두 아니면 FACE로 본다.

    ```py
    if line(...):
        print('LINE')
    elif point(...):
        print('POINT')
    elif null(...):
        print('NULL')
    else:
        print('FACE')
    ```

4.  확인하는 **순서가 중요하다.** 선분에서 만나는 경우는 꼭짓점도 공유하므로,
    POINT보다 LINE을 먼저 봐야 한다.

5.  경우를 나열하는 방식은 빠뜨리기 쉬워서, 겹치는 길이로 판정하는 쪽이 훨씬 짧고 안전하다.

<br>

### 🖥 소스 코드

```py
ax, ay = 0, 0
bx, by = 0, 0

cx, cy = 0, 0
dx, dy = 0, 0


def point(ax, ay, bx, by, cx, cy, dx, dy):
    if ((ax, ay) == (dx, dy) or (bx, by) == (cx, cy) or (bx, ay) == (cx, dy) or (ax, by) == (dx, cy)):
        return True

    else:
        return False


def line(ax, ay, bx, by, cx, cy, dx, dy):
    if (((bx, by) == (cx, dy) and by > cy) or (((bx, ay) == (cx, cy) and dy > ay))
            or ((dx, cy) == (ax, ay) and by > cy) or ((dx, dy) == (ax, by) and dy > ay)

            or ((bx, by) == (cx, dy) and (bx, ay) == (cx, cy)) or ((ax, ay) == (dx, cy) and (dx, dy) == (ax, by))
            or ((cx, cy) == (ax, by) and (bx, by) == (dx, cy)) or ((ax, ay) == (cx, dy) and (dx, dy) == (bx, ay))

            or (ax == dx and (ay < cy < by or ay < dy < by)) or (bx == cx and (ay < cy < by or ay < dy < by))
            or (by == cy and (ax < cx < bx or ax < dx < bx)) or (ay == dy and (ax < cx < bx or ax < dx < bx))

            or (ax == dx and (cy < ay < dy or cy < by < dy)) or (bx == cx and (cy < ay < dy or cy < by < dy))
            or (by == cy and (cx < ax < dx or cx < bx < dx)) or (ay == dy and (cx < ax < dx or cx < bx < dx))

    ):
        return True
    else:
        return False


def null(ax, ay, bx, by, cx, cy, dx, dy):
    if bx < cx or dx < ax or by < cy or dy < ay:
        return True

    elif (bx - ax < dx - cx and by - ay < dy - cy and (cx < ax < dx and cx < bx < dx) and (
            cy < ay < dy and cy < by < dy)):
        return True
    elif (bx - ax > dx - cx and by - ay > dy - cy and (ax < cx < bx and ax < dx < bx) and (
            ay < cy < by and ay < dy < by)):
        return True
    else:
        return False


ax, ay, bx, by = map(int, input().split())
cx, cy, dx, dy = map(int, input().split())

if line(ax, ay, bx, by, cx, cy, dx, dy):
    print('LINE')
elif point(ax, ay, bx, by, cx, cy, dx, dy):
    print('POINT')
elif null(ax, ay, bx, by, cx, cy, dx, dy):
    print('NULL')
else:
    print('FACE')
```

<br>

### 💾 느낀점

네 가지 결과를 조건문으로 늘어놓다 보니 코드가 길어졌고, 순서를 잘못 두면 LINE이 POINT로 나온다.
겹치는 구간의 길이를 구해 부호로 판정하는 방법을 알고 나니, 같은 문제를 몇 줄로 줄일 수 있다는 것이 보였다.
