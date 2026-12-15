---
author: ["Jxun-h"]
title: "[BOJ] 2523 별 찍기 - 13 with Python"
date: "2026-12-15 17:50:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2523" target="_blank">BOJ 2523 별 찍기 - 13</a>

<br>

### 💡 조건

1.  예제를 보고 규칙을 찾아 별을 찍는다.

2.  별이 1개에서 N개까지 늘었다가 다시 1개까지 줄어드는 모양이고,
    **왼쪽 기준으로 정렬**돼 전체가 2×N-1줄이다.

3.  N은 1 이상 100 이하이다.

4.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
```

#### 실행결과 1

```py
*
**
***
**
*
```

<br>

### ⌨️ 문제 풀이

1.  왼쪽 정렬이라 **공백을 찍을 일이 없다.** 줄마다 별 개수만 정하면 된다.

2.  위쪽은 1부터 N까지 늘려 가며 찍는다.

    ```py
    for x in range(1, n+1):
        print('*' * x)
    ```

3.  아래쪽은 N-1부터 1까지 줄여 가며 찍는다.
    가운데 줄이 두 번 나오지 않도록 `range(1, n)` 을 뒤집어 썼다.

    ```py
    for x in reversed(range(1, n)):
        print('*' * x)
    ```

4.  앞선 별 찍기들과 달리 공백 보정이 없어 식이 짧다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for x in range(1, n+1):
    print('*' * x)

for x in reversed(range(1, n)):
    print('*' * x)
```

<br>

### 💾 느낀점

오른쪽 정렬 문제들을 먼저 풀고 와서인지 공백이 없는 것만으로 이렇게 간단해지나 싶었다.
가운데 줄을 두 번 찍지 않도록 범위를 한 칸 줄이는 부분만 챙기면 되는 문제였다.
