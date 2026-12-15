---
author: ["Jxun-h"]
title: "[BOJ] 2527 직사각형 with Python"
date: "2026-12-15 21:51:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "기하학", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2527" target="_blank">BOJ 2527 직사각형</a>

<br>

### 💡 조건

1.  직사각형 두 개가 **왼쪽 아래**와 **오른쪽 위** 좌표로 주어진다.

2.  두 직사각형의 관계를 **a(겹침)·b(선분에서 만남)·c(점에서 만남)·d(만나지 않음)** 로 판정한다.

3.  네 줄이 주어진다.

4.  **기하, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 10 50 60 100 100 200 300
45 50 600 600 400 450 500 543
11 120 120 230 50 40 60 440
35 56 67 90 67 80 500 600
```

#### 실행결과 1

```py
d
a
a
b
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **만나지 않는 경우**를 걸러 낸다.
    한쪽의 오른쪽 끝이 다른 쪽의 왼쪽 끝보다 작거나, 위아래가 어긋나면 d다.

    ```py
    if p1 < x2 or p2 < x1 or y1 > q2 or q1 < y2:
        print('d')
    ```

2.  그다음 **x 방향에서 딱 맞닿는지**(한쪽의 오른쪽 끝 = 다른 쪽의 왼쪽 끝) 본다.

3.  x와 y가 **둘 다 맞닿으면 꼭짓점 하나에서 만나는 것**이므로 c다.

4.  하나만 맞닿으면 선분에서 만나는 것이므로 b다.

5.  둘 다 아니면 내부가 겹치므로 a다.

6.  겹치는 구간의 길이를 구해 **0인지 양수인지**로 판정하면 조건을 더 단순하게 쓸 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(4):
    x1, y1, p1, q1, x2, y2, p2, q2 = map(int, stdin.readline().split())
    if p1 < x2 or p2 < x1 or y1 > q2 or q1 < y2:
        print('d')
        continue

    elif x1 == p2 or x2 == p1:
        if q1 == y2 or q2 == y1:
            print('c')
            continue

        else:
            print('b')
            continue
    elif q1 == y2 or q2 == y1:
        print('b')
        continue

    else:
        print('a')
        continue
```

<br>

### 💾 느낀점

경우를 네 가지로 나누는 문제라 확인 순서를 정하는 것이 중요했다.
겹치는 길이를 구해 부호로 판정하는 방법을 알고 나면 조건문이 절반으로 줄어든다.
