---
author: ["Jxun-h"]
title: "[BOJ] 19532 수학은 비대면강의입니다 with Python"
date: "2026-12-15 23:38:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/19532" target="_blank">BOJ 19532 수학은 비대면강의입니다</a>

<br>

### 💡 조건

1.  두 일차방정식 **ax + by = c**, **dx + ey = f** 가 주어진다.

2.  해 **x, y**를 출력한다.

3.  계수는 모두 절댓값이 999 이하이고, 해도 그 범위 안에 있다.

4.  **브루트포스, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 3 -1 4 1 7
```

#### 실행결과 1

```py
2 -1
```

#### 예제 2

```py
2 5 8 3 -4 -11
```

#### 실행결과 2

```py
-1 2
```

<br>

### ⌨️ 문제 풀이

1.  해의 범위가 -999에서 999 사이로 좁다.
    그래서 **x와 y를 모두 대입해** 두 식을 만족하는 쌍을 찾았다.

    ```py
    if c == a * i + b * j and f == d * i + e * j:
        return i, j
    ```

2.  경우가 2,000 × 2,000 = 400만 번이라 그대로 돌려도 된다.

3.  크라메르 공식으로 바로 구할 수도 있다.
    `x = (ce - bf) / (ae - bd)`, `y = (af - cd) / (ae - bd)` 다.

4.  그 방법은 **분모가 0인 경우**를 따로 봐야 하는데, 대입은 그런 처리가 필요 없다.

5.  답이 반드시 존재한다고 문제에서 보장한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def chk():
    for i in range(-999, 1000):
        for j in range(-999, 1000):
            if c == a * i + b * j and f == d * i + e * j:
                return i, j


arr = list(map(int, stdin.readline().split()))
a, b, c = arr[:3]
d, e, f = arr[3:]

x, y = chk()
print(x, y)
```

<br>

### 💾 느낀점

공식을 쓰면 나눗셈과 예외 처리가 따라오는데, 범위가 좁아 전부 대입하는 쪽이 오히려 안전했다.
"범위를 먼저 재 보고 완전 탐색이 되는지 판단한다"는 순서가 이 문제에서도 통했다.
