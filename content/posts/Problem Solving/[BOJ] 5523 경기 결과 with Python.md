---
author: ["Jxun-h"]
title: "[BOJ] 5523 경기 결과 with Python"
date: "2026-12-15 18:33:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5523" target="_blank">BOJ 5523 경기 결과</a>

<br>

### 💡 조건

1.  N번의 라운드마다 A와 B의 점수가 주어진다.

2.  점수가 더 큰 쪽이 그 라운드의 승자이고, 같으면 아무도 이기지 않는다.

3.  **A가 이긴 횟수와 B가 이긴 횟수**를 차례로 출력한다.

4.  N은 1,000,000 이하이고 점수는 100 이하다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4
100 0
5 6
40 50
74 75
```

#### 실행결과 1

```py
1 3
```

#### 예제 2

```py
5
20 20
3 95
60 59
40 40
20 19
```

#### 실행결과 2

```py
2 1
```

<br>

### ⌨️ 문제 풀이

1.  라운드마다 두 점수를 비교해 **이긴 쪽의 횟수만 늘리면** 된다.

    ```py
    if x > y:
        xw += 1
    elif x < y:
        yw += 1
    ```

2.  같을 때는 아무것도 하지 않는다. `else` 를 두지 않아 자연히 넘어간다.

3.  N이 100만까지 가므로 `input()` 대신 `stdin.readline()` 으로 읽었다.
    입력 줄이 많은 문제에서는 이 차이가 크다.

4.  점수를 저장할 필요 없이 읽으면서 세기만 하면 되므로 메모리도 들지 않는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

xw, yw = 0, 0
for step in range(n):
    x, y = map(int, stdin.readline().rstrip().split())

    if x > y:
        xw += 1
    elif x < y:
        yw += 1

print(xw, yw)
```

<br>

### 💾 느낀점

비교 두 줄이 전부인 문제지만, 입력이 100만 줄이라 읽는 방법을 신경 써야 했다.
줄 수가 많은 문제에서 `sys.stdin` 을 쓰는 것은 이제 조건 반사처럼 하게 된다.
