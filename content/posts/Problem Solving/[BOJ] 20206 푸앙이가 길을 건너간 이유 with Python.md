---
author: ["Jxun-h"]
title: "[BOJ] 20206 푸앙이가 길을 건너간 이유 with Python"
date: "2026-12-16 08:55:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "기하학", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20206" target="_blank">BOJ 20206 푸앙이가 길을 건너간 이유</a>

<br>

### 💡 조건

1.  직선 **Ax + By + C = 0** 과 축에 평행한 **직사각형**이 주어진다.

2.  직선이 직사각형을 **통과하면 `Poor`**, 아니면 `Lucky` 를 출력한다.

3.  **모서리만 지나거나 테두리 위로만** 지나는 경우는 통과하지 않는 것으로 본다.

4.  **기하, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 4 5
-1 0 -1 0
```

#### 실행결과 1

```py
Poor
```

#### 예제 2

```py
1 1 -2
-1 1 -1 1
```

#### 실행결과 2

```py
Lucky
```

<br>

### ⌨️ 문제 풀이

1.  직선이 직사각형을 가로지르려면, **네 꼭짓점이 직선의 양쪽에 나뉘어** 있어야 한다.

2.  그래서 꼭짓점마다 `Ax + By + C` 의 **부호**를 본다.

    ```py
    r = a * x + b * y + c
    ```

3.  부호가 **모두 같으면** 직선이 직사각형을 자르지 않으므로 `Lucky` 다.

4.  값이 **정확히 0**이면 그 꼭짓점이 직선 위에 있다는 뜻이고,
    문제에서 모서리만 지나는 경우는 통과가 아니라고 했으므로 `Lucky` 로 처리했다.

5.  부호가 갈리는 순간 `Poor` 를 출력하고 끝낸다.

6.  직선과 도형의 위치 관계는 **대입한 값의 부호**로 판정하는 것이 기본이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

a, b, c = list(map(int, stdin.readline().rstrip("\n").split()))
x1, x2, y1, y2 = list(map(int, stdin.readline().rstrip("\n").split()))
X = [x1, x2]
Y = [y1, y2]


def solve(sign):
    for x in X:
        for y in Y:
            r = a * x + b * y + c
            if r == 0:
                print("Lucky")
                return
            if sign == 0 and r > 0:
                sign = 1
            elif sign == 0 and r < 0:
                sign = -1
            if r * sign < 0:
                print("Poor")
                return
    print("Lucky")


solve(0)
```

<br>

### 💾 느낀점

직선이 도형을 자르는지는 꼭짓점을 대입해 부호를 보는 것으로 끝난다는 점이 핵심이었다.
"모서리만 지나면 통과가 아니다"라는 조건 덕분에 0을 어느 쪽으로 처리할지가 정해졌다.
