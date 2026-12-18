---
author: ["Jxun-h"]
title: "[BOJ] 25377 빵 with Python"
date: "2026-12-18 10:57:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25377" target="_blank">BOJ 25377 빵</a>

<br>

### 💡 조건

1.  가게의 수 **N** (1 ≤ N ≤ 100)과 각 가게까지 가는 시간 **A**, 빵이 들어올 때까지 남은 시간 **B**가 주어진다.

2.  **A ≤ B** 인 가게에서만 빵을 살 수 있으며, 이때 빵을 얻는 시각은 **B**다.

3.  빵을 구할 수 있는 가장 빠른 시각을 출력하고, 어느 가게에서도 살 수 없으면 `-1` 을 출력한다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 20
15 18
20 15
```

#### 실행결과 1

```py
18
```

#### 예제 2

```py
3
15 13
17 14
20 15
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  최소 시간을 저장할 `ans = int(1e9)` 로 초기화한다.

2.  각 가게의 `a, b` 를 읽어 도착 시간이 빵 입고 시간 이하(`a <= b`)인 경우에만 `ans = min(ans, b)` 로 갱신한다.

    ```py
    for _ in range(int(stdin.readline())):
        a, b = map(int, stdin.readline().split())
        if a <= b:
            ans = min(ans, b)
    ```

3.  반복이 끝난 뒤 `ans` 가 초기값 그대로면 살 수 있는 가게가 없으므로 `-1`, 아니면 `ans` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ans = int(1e9)

for _ in range(int(stdin.readline())):
    a, b = map(int, stdin.readline().split())
    if a <= b:
        ans = min(ans, b)

print(ans if ans != int(1e9) else -1)
```

<br>

### 💾 느낀점

가게에 미리 도착해도 빵이 들어오는 시각 B까지 기다려야 하므로, `a <= b` 조건을 만족하는 가게 중 `b` 의 최솟값을 고르는 것이 핵심이었다.
가능한 가게가 하나도 없을 때 `-1` 을 출력하는 분기만 챙겨 깔끔하게 마무리했다.
