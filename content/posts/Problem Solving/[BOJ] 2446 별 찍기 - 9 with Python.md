---
author: ["Jxun-h"]
title: "[BOJ] 2446 별 찍기 - 9 with Python"
date: "2026-12-15 17:35:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2446" target="_blank">BOJ 2446 별 찍기 - 9</a>

<br>

### 💡 조건

1.  예제를 보고 규칙을 찾아 별을 찍는다.

2.  첫 줄의 별 2×N-1개에서 1개까지 줄었다가 다시 2×N-1개까지 늘어나는 **모래시계** 모양이다.

3.  별은 가운데를 기준으로 대칭이고, N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
*********
 *******
  *****
   ***
    *
   ***
  *****
 *******
*********
```

<br>

### ⌨️ 문제 풀이

1.  2444(마름모)를 **위아래로 뒤집은** 모양이다. 넓은 줄에서 시작해 좁아졌다가 다시 넓어진다.

2.  시작 별 개수를 `2 * n - 1` 로 바로 구해 두고,
    `step` 을 N부터 1까지 줄이며 공백 `n - step` 개와 별 `stars` 개를 찍는다.

    ```py
    stars = n * 2 - 1
    for step in reversed(range(1, n+1)):
        print(' ' * (n - step) + '*' * stars)
        stars -= 2
    ```

3.  위쪽이 끝나면 별 1개짜리 가운데 줄까지 찍혀 있다.
    아래쪽은 별 3개부터 시작하므로 `stars` 를 3으로 다시 두었다.

4.  아래쪽 공백은 `n - (step + 2)` 개다. 위쪽과 식이 한 칸 다른 것은
    가운데 줄을 건너뛰고 시작하기 때문이다.

5.  이번에는 반복 범위를 정확히 잡아 군더더기 줄이 붙지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

stars = n * 2 - 1

for step in reversed(range(1, n+1)):
    print(' ' * (n - step) + '*' * stars)
    stars -= 2

stars = 3
for step in range(0, n-1):
    print(' ' * (n - (step + 2)) + '*' * stars)
    stars += 2
```

<br>

### 💾 느낀점

앞선 문제들에서 범위를 넉넉히 잡아 공백 줄이 붙었던 것과 달리, 이번에는 딱 맞게 돌았다.
같은 모양을 여러 번 그리다 보니 공백 식을 줄 번호로 세우는 습관이 붙은 것 같다.
