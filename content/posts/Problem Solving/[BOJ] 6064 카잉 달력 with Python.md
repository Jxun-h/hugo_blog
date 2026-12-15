---
author: ["Jxun-h"]
title: "[BOJ] 6064 카잉 달력 with Python"
date: "2026-12-15 20:48:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6064" target="_blank">BOJ 6064 카잉 달력</a>

<br>

### 💡 조건

1.  해를 `<x:y>` 로 표현하는데, 매년 x는 1부터 **M까지**, y는 1부터 **N까지** 순환한다.

2.  첫 해가 `<1:1>` 일 때, **`<x:y>` 가 몇 번째 해**인지 구한다.

3.  그런 해가 없으면 **-1** 을 출력한다. M, N은 40,000 이하다.

4.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 12 3 9
10 12 7 2
13 11 5 6
```

#### 실행결과 1

```py
33
-1
83
```

<br>

### ⌨️ 문제 풀이

1.  답이 되는 해 k는 **k ≡ x (mod M)** 이고 **k ≡ y (mod N)** 이어야 한다.

2.  그래서 x에서 시작해 **M씩 더해 가며** y 조건을 만족하는지 본다.

    ```py
    while x <= m * n:
        if (x - y) % n == 0:
            return x
        x += m
    ```

3.  `(x - y) % N == 0` 이면 그 해의 y 값이 맞다는 뜻이다.

4.  전체 주기는 **M과 N의 최소공배수**이고, 그보다 커지면 답이 없으므로 -1이다.
    코드는 넉넉하게 `M × N` 까지 본다.

5.  확인하는 횟수는 최대 N번이라 M, N이 4만이어도 금방 끝난다.

6.  중국인의 나머지 정리로 바로 구할 수도 있지만, 이 방식이 쓰기 간단하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solve(m, n, x, y):
    while x <= m * n:
        if (x - y) % n == 0:
            return x
        x += m
    return -1


for _ in range(int(stdin.readline())):
    m, n, x, y = map(int, stdin.readline().split())
    print(solve(m, n, x, y))
```

<br>

### 💾 느낀점

두 주기가 동시에 맞는 지점을 찾는 문제라, 한쪽 주기로 건너뛰며 다른 쪽을 확인하는 방법이 자연스러웠다.
전부 세어 보면 16억 번이 되는데, 한쪽을 고정하면 4만 번으로 줄어든다는 점이 이 문제의 핵심이었다.
