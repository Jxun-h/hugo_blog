---
author: ["Jxun-h"]
title: "[BOJ] 15961 회전 초밥 with Python"
date: "2026-12-15 22:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "슬라이딩 윈도우", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15961" target="_blank">BOJ 15961 회전 초밥</a>

<br>

### 💡 조건

1.  **원형 벨트**에 초밥 N개가 있고, 연속한 **k개**를 먹는다.

2.  쿠폰으로 초밥 **c번**을 하나 더 먹을 수 있다.

3.  먹을 수 있는 **초밥 종류의 최대 수**를 출력한다.

4.  **슬라이딩 윈도우 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 30 4 30
7
9
7
30
2
7
9
25
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
8 50 4 7
2
7
9
25
7
9
7
30
```

#### 실행결과 2

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  2531(회전 초밥)과 같은 문제이고, 범위만 더 크다.

2.  원형이므로 배열을 **두 배로 이어 붙여** 직선처럼 다룬다.

3.  딕셔너리에 **쿠폰 초밥을 미리 하나 넣어 두면**, 종류 수를 따로 보정하지 않아도 된다.

    ```py
    dict_ = defaultdict(int)
    dict_[c] += 1
    ```

4.  창을 옮길 때는 **빠지는 초밥과 들어오는 초밥**만 갱신한다.
    개수가 0이 되면 키를 지워 종류 수를 정확히 유지한다.

    ```py
    if dict_[sushi[l]] == 0:
        del dict_[sushi[l]]
    ```

5.  `len(dict_)` 이 곧 종류 수가 되므로 따로 세지 않아도 된다.

6.  2531에서는 쿠폰을 조건문으로 처리했는데, 미리 넣어 두는 쪽이 코드가 짧다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import defaultdict

n, d, k, c = map(int, stdin.readline().split())
sushi = []
for _ in range(n):
    sushi.append(int(stdin.readline()))

sushi *= 2
answer = 0
l, r, ans = 0, 0, 0
dict_ = defaultdict(int)
dict_[c] += 1

while r < k:
    dict_[sushi[r]] += 1
    r += 1


while r < n * 2:
    ans = max(ans, len(dict_))
    dict_[sushi[l]] -= 1
    if dict_[sushi[l]] == 0:
        del dict_[sushi[l]]

    dict_[sushi[r]] += 1
    l += 1
    r += 1

print(ans)
```

<br>

### 💾 느낀점

같은 문제를 두 번째로 풀면서 쿠폰 처리를 조건문 대신 초기값으로 옮기는 방법을 쓰게 됐다.
딕셔너리의 크기를 종류 수로 쓰려면 0이 된 키를 반드시 지워야 한다는 점이 핵심이었다.
