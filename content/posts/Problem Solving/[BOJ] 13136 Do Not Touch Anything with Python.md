---
author: ["Jxun-h"]
title: "[BOJ] 13136 Do Not Touch Anything with Python"
date: "2026-12-15 19:16:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13136" target="_blank">BOJ 13136 Do Not Touch Anything</a>

<br>

### 💡 조건

1.  대회장 좌석이 **R행 C열**로 배치돼 있다.

2.  CCTV 한 대는 **N행 N열**의 정사각형 영역을 촬영한다.

3.  모든 좌석을 촬영하려면 **최소 몇 대**가 필요한지 출력한다.

4.  R, C, N은 1,000,000 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 9 3
```

#### 실행결과 1

```py
9
```

<br>

### ⌨️ 문제 풀이

1.  가로와 세로를 각각 N으로 나눠 **올림**하면 줄 수와 칸 수가 나온다.
    그 둘을 곱한 값이 답이다.

2.  제출한 코드는 R과 C를 먼저 **N의 배수로 올려** 두고 넓이를 N²으로 나눴다.

    ```py
    if r % n != 0:
        r += (n - (r % n))
    print(int((r * c) / n ** 2))
    ```

3.  `-(-r // n) * -(-c // n)` 처럼 올림 나눗셈 두 번으로 바로 구할 수도 있다.

4.  **각 변을 따로 올림해야** 한다. 전체 넓이를 N²으로 나눠 올림하면 틀린다.
    남는 줄과 남는 칸이 각각 CCTV를 요구하기 때문이다.

5.  R, C가 100만이라 곱하면 1조가 되지만 파이썬에서는 그대로 다룰 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

r, c, n = map(int, stdin.readline().rstrip().split())

if r % n != 0:
    r += (n - (r % n))

if c % n != 0:
    c += (n - (c % n))

print(int((r * c) / n ** 2))
```

<br>

### 💾 느낀점

넓이로 접근하면 틀리고 변마다 따로 올림해야 한다는 점이 이 문제의 함정이었다.
그림으로 가장자리에 남는 줄을 그려 보고 나서야 왜 그런지 분명해졌다.
