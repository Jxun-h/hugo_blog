---
author: ["Jxun-h"]
title: "[BOJ] 2480 주사위 세개 with Python"
date: "2026-12-15 17:45:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2480" target="_blank">BOJ 2480 주사위 세개</a>

<br>

### 💡 조건

1.  주사위 3개의 눈이 주어진다.

2.  같은 눈 3개면 **10,000 + (같은 눈) × 1,000**, 같은 눈 2개면 **1,000 + (같은 눈) × 100**,
    모두 다르면 **(가장 큰 눈) × 100** 이 상금이다.

3.  상금을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 3 6
```

#### 실행결과 1

```py
1300
```

#### 예제 2

```py
2 2 2
```

#### 실행결과 2

```py
12000
```

#### 예제 3

```py
6 2 5
```

#### 실행결과 3

```py
600
```

<br>

### ⌨️ 문제 풀이

1.  2476과 같은 규칙인데 **한 사람만** 계산하면 되는 문제다.

2.  `Counter` 로 센 개수 중 **가장 큰 값**을 보면 어떤 경우인지 바로 갈린다.

    ```py
    equal_nums = max(cc(arr).values())
    ```

3.  가장 큰 개수가 1이면 모두 다른 경우, 3이면 셋 다 같은 경우, 나머지는 두 개가 같은 경우다.

4.  셋 다 같을 때는 `arr[0]` 이 곧 그 눈이고,
    두 개가 같을 때는 개수가 가장 많은 눈을 `max(item, key=...)` 로 찾았다.

5.  분기 순서를 1 → 3 → 나머지로 두어 두 개가 같은 경우를 `else` 로 받았다.

<br>

### 🖥 소스 코드

```py
from collections import Counter as cc
from sys import stdin
arr = list(map(int, stdin.readline().split()))

equal_nums = max(cc(arr).values())
item = list(cc(arr).items())
sort_arr = max(item, key=lambda x:x[1])[0]

if equal_nums == 1:
    print(max(arr) * 100)
elif equal_nums == 3:
    print(10000 + arr[0] * 1000)
else:
    print(1000 + sort_arr*100)
```

<br>

### 💾 느낀점

같은 규칙을 한 번만 적용하는 문제라 개수의 최댓값만 보면 세 경우가 깔끔하게 갈렸다.
`Counter` 를 두 번 만든 부분은 한 번만 만들어 두고 쓰는 쪽이 나았을 것 같다.
