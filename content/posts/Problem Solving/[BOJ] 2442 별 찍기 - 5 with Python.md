---
author: ["Jxun-h"]
title: "[BOJ] 2442 별 찍기 - 5 with Python"
date: "2026-12-15 17:35:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2442" target="_blank">BOJ 2442 별 찍기 - 5</a>

<br>

### 💡 조건

1.  첫째 줄에 별 1개, 둘째 줄에 별 3개, ..., N번째 줄에 별 2×N-1개를 찍는다.

2.  별은 **가운데를 기준으로 대칭**이어야 한다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
```

#### 실행결과 1

```py
    *
   ***
  *****
 *******
*********
```

<br>

### ⌨️ 문제 풀이

1.  줄마다 별이 **2개씩 늘어나는** 삼각형이다.
    별 개수를 `stars` 에 담아 두고 줄을 찍을 때마다 2를 더했다.

2.  가운데를 맞추려면 앞 공백이 **N - (줄 번호)** 개여야 한다.
    0부터 세는 `step` 을 썼으므로 `n - (step + 1)` 이 된다.

    ```py
    print(' ' * (n-(step+1)) + '*' * stars)
    stars += 2
    ```

3.  마지막 줄은 공백이 0개, 별이 2N-1개로 가장 넓다.

4.  공백 수를 별 개수에서 역산하지 않고 줄 번호로 바로 구한 쪽이 읽기 쉬웠다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

stars = 1
for step in range(0, n):
    print(' ' * (n-(step+1)) + '*' * stars)
    stars += 2
```

<br>

### 💾 느낀점

별이 2개씩 늘어나는 동안 공백은 1개씩 줄어든다는 짝을 찾는 것이 핵심이었다.
대칭 모양은 가운데를 기준으로 생각하면 식이 단순해진다는 걸 다시 확인했다.
