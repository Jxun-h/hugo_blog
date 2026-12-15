---
author: ["Jxun-h"]
title: "[BOJ] 2476 주사위 게임 with Python"
date: "2026-12-15 17:45:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2476" target="_blank">BOJ 2476 주사위 게임</a>

<br>

### 💡 조건

1.  주사위 3개를 던져 상금을 받는다.
    같은 눈 3개면 **10,000 + (같은 눈) × 1,000**, 같은 눈 2개면 **1,000 + (같은 눈) × 100**,
    모두 다르면 **(가장 큰 눈) × 100** 이다.

2.  N명이 참여했을 때 **가장 많은 상금**을 출력한다.

3.  N은 2 이상 1,000 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3 3 6
2 2 2
6 2 5
```

#### 실행결과 1

```py
12000
```

<br>

### ⌨️ 문제 풀이

1.  사람마다 상금을 계산하고 **가장 큰 값만 남기면** 된다.

2.  같은 눈이 몇 개인지는 `collections.Counter` 로 센다.
    `values()` 에 3이 있으면 세 개가 같고, 2가 있으면 두 개가 같다.

    ```py
    chk = cc(arr)
    if 3 in chk.values():
        ...
    elif 2 in chk.values():
        ...
    ```

3.  세 개가 같은 경우는 눈이 한 종류뿐이므로 `items()` 의 첫 항목을 그대로 쓴다.
    두 개가 같은 경우는 **개수가 가장 많은 눈**을 골라야 하므로 `max` 에 `key` 를 줬다.

4.  모두 다른 경우는 `max(arr)` 이 곧 가장 큰 눈이다.

5.  N이 1,000이라 한 사람씩 계산해도 넉넉하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

step = int(stdin.readline().rstrip())
p = 0

for s in range(step):
    arr = list(map(int, stdin.readline().rstrip().split()))
    chk = cc(arr)
    
    if 3 in chk.values():
        num = list(chk.items())[0][0]
        tmp = 10000 + num * 1000

    elif 2 in chk.values():
        num = max(chk.items(), key=lambda x: x[1])[0]
        tmp = 1000 + num * 100

    else:
        tmp = max(arr) * 100

    if p < tmp:
        p = tmp

print(p)
```

<br>

### 💾 느낀점

조건이 세 갈래뿐이라 `Counter` 로 개수만 세면 분기가 그대로 코드가 된다.
같은 눈이 두 개일 때 어떤 눈을 쓰는지 헷갈려서, 개수 기준으로 고르도록 명확히 적어 뒀다.
