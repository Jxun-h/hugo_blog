---
author: ["Jxun-h"]
title: "[BOJ] 19698 헛간 청약 with Python"
date: "2026-12-15 23:38:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/19698" target="_blank">BOJ 19698 헛간 청약</a>

<br>

### 💡 조건

1.  **W × H** 크기의 헛간에 **L × L** 공간을 배정한다.

2.  소는 **N마리**이고, 들어갈 수 있는 최대 마릿수를 출력한다.

3.  배정 공간의 변은 헛간의 변과 나란해야 한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 17 11 5
```

#### 실행결과 1

```py
6
```

<br>

### ⌨️ 문제 풀이

1.  가로와 세로를 각각 L로 나눠 **버림**하면 들어가는 칸 수가 나온다.

    ```py
    w //= l
    h //= l
    x = w * h
    ```

2.  칸을 쪼갤 수 없으므로 남는 자투리는 버린다.

3.  소가 칸 수보다 적으면 **소의 수**가 답이고, 많으면 칸 수가 답이다.

    ```py
    print(n if n < x else x)
    ```

4.  `min(n, x)` 로 한 줄에 쓸 수도 있다.

5.  넓이를 L²으로 나누면 틀린다. **변마다 따로 버림**해야 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, w, h, l = map(int, stdin.readline().split())
w //= l
h //= l

x = w * h

if n < x:
    print(n)
else:
    print(x)
```

<br>

### 💾 느낀점

13136(CCTV)에서와 같은 함정이 있는 문제로, 넓이가 아니라 변마다 나눠야 한다.
마지막에 소의 수와 비교하는 조건 하나만 더 붙은 형태였다.
