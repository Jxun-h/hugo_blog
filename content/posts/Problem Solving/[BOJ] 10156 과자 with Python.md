---
author: ["Jxun-h"]
title: "[BOJ] 10156 과자 with Python"
date: "2026-12-15 19:00:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10156" target="_blank">BOJ 10156 과자</a>

<br>

### 💡 조건

1.  과자 한 개의 가격 K, 사려는 개수 N, 가진 돈 M이 주어진다.

2.  **모자란 돈**을 출력한다.

3.  돈이 충분하면 0을 출력한다.

4.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
300 4 1000
```

#### 실행결과 1

```py
200
```

#### 예제 2

```py
250 2 140
```

#### 실행결과 2

```py
360
```

#### 예제 3

```py
20 6 120
```

#### 실행결과 3

```py
0
```

#### 예제 4

```py
20 10 320
```

#### 실행결과 4

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  필요한 돈은 `K × N` 이고, 모자란 돈은 거기서 가진 돈을 뺀 값이다.

2.  가진 돈이 더 많으면 결과가 음수가 되므로 **0으로 맞춰** 줘야 한다.

    ```py
    if p * n >= m:
        print(p * n - m)
    else:
        print(0)
    ```

3.  `max(p * n - m, 0)` 으로 쓰면 한 줄로 끝난다.

4.  정확히 맞아떨어지면 0이 출력되고, 조건을 `>=` 로 둬서 그 경우가 위쪽으로 들어간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

p, n, m = map(int, stdin.readline().rstrip().split())


if p * n >= m:
    print(p * n - m)
else:
    print(0)
```

<br>

### 💾 느낀점

음수가 나올 수 있는 뺄셈에서 0으로 막아 주는 처리가 전부인 문제였다.
`max` 로 쓰면 조건문이 사라지는 자리를 조건문으로 적은 것이 눈에 띈다.
