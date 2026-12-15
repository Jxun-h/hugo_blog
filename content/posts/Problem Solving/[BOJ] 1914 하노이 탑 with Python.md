---
author: ["Jxun-h"]
title: "[BOJ] 1914 하노이 탑 with Python"
date: "2026-12-15 21:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "재귀", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1914" target="_blank">BOJ 1914 하노이 탑</a>

<br>

### 💡 조건

1.  **하노이 탑** 문제다. 원판 n개를 1번 장대에서 3번 장대로 옮긴다.

2.  **최소 이동 횟수**를 출력하고, **n이 20 이하면 이동 순서**도 출력한다.

3.  **재귀, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
7
1 3
1 2
3 2
1 3
2 1
2 3
1 3
```

<br>

### ⌨️ 문제 풀이

1.  n개를 옮기려면 **위의 n-1개를 보조 장대로 옮기고**, 가장 큰 원판을 옮긴 뒤,
    다시 n-1개를 목적지로 옮기면 된다.

    ```py
    solve(N - 1, start, end, mid)
    print(start, end)
    solve(N - 1, mid, start, end)
    ```

2.  이동 횟수는 **2^n - 1** 이다. n이 100까지 가므로 값이 매우 커진다.

3.  제출한 코드는 **2를 곱하고 1을 더하기**를 n번 반복해 그 값을 만들었다.
    `2 ** n - 1` 로 바로 구해도 파이썬에서는 문제없다.

    ```py
    temp *= 2
    temp += 1
    ```

4.  이동 순서는 횟수만큼 줄이 나오므로 **n이 20 이하일 때만** 출력한다.
    21 이상이면 백만 줄이 넘어 출력할 수 없다.

5.  재귀 깊이가 n까지 가므로 한도를 올려 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 6)

n = int(stdin.readline())


def solve(N, start, mid, end):
    if N == 1:
        print(start, end)
        return

    solve(N - 1, start, end, mid)
    print(start, end)
    solve(N - 1, mid, start, end)


temp = 0
for i in range(n):
    temp *= 2
    temp += 1

print(temp)

if n < 21:
    solve(n, 1, 2, 3)
```

<br>

### 💾 느낀점

하노이 탑은 재귀의 교과서 같은 문제라, 세 줄짜리 구조를 다시 확인하기 좋았다.
이동 횟수는 커도 되지만 이동 순서는 출력할 수 없다는 조건이 붙어 있어, 두 가지를 나눠 처리해야 했다.
