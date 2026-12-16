---
author: ["Jxun-h"]
title: "[BOJ] 20410 추첨상 사수 대작전! (Easy) with Python"
date: "2026-12-16 09:02:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "브루트포스", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20410" target="_blank">BOJ 20410 추첨상 사수 대작전! (Easy)</a>

<br>

### 💡 조건

1.  난수생성기는 **다음 값 = (a × 현재값 + c) mod m** 으로 동작한다.

2.  **m, 시드, 처음 두 출력값**이 주어질 때 **a와 c**를 구한다.

3.  **브루트포스, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
13 5 2 9
```

#### 실행결과 1

```py
2 5
```

#### 예제 2

```py
13 6 5 3
```

#### 실행결과 2

```py
2 6
```

#### 예제 3

```py
11 9 9 9
```

#### 실행결과 3

```py
2 2
```

<br>

### ⌨️ 문제 풀이

1.  a와 c의 범위가 **1부터 m-1** 로 좁으므로 전부 대입해 본다.

2.  두 식을 **동시에** 만족해야 한다.

    ```py
    if (a * seed + c) % m == x1 and (a * x1 + c) % m == x2:
    ```

3.  첫 식만 보면 후보가 여러 개 나오므로 두 식을 함께 확인해야 한다.

4.  찾으면 바로 출력하고 반복을 끊는다.

5.  m이 크지 않아 m² 번 확인해도 통과한다.
    두 식을 빼면 `a(x1 - seed) ≡ x2 - x1 (mod m)` 이 되어 a를 먼저 좁힐 수도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

m, seed, x1, x2 = map(int, stdin.readline().rstrip().split())

bp = False

for a in range(1, m):
    for c in range(1, m):
        if (a * seed + c) % m == x1 and (a * x1 + c) % m == x2:
            bp = True
            print(a, c)
            break

    if bp:
        break
```

<br>

### 💾 느낀점

선형 합동 생성기의 계수를 역으로 찾는 문제라, 식 두 개를 동시에 만족시키는 것이 전부였다.
범위가 작아 전부 대입했지만, 두 식을 빼면 미지수가 하나로 줄어든다는 점도 보였다.
