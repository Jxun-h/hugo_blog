---
author: ["Jxun-h"]
title: "[BOJ] 25186 INFP 두람 with Python"
date: "2026-12-18 10:48:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "애드 혹", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/25186" target="_blank">BOJ 25186 INFP 두람</a>

<br>

### 💡 조건

1.  옷의 종류 **N** (1 ≤ N ≤ 10⁵)과 각 종류별 옷의 개수 **d₁, ..., dₙ**이 주어진다.

2.  총인원(옷의 총개수)이 원형으로 설 때, **모든 사람이 양옆 사람과 다른 옷**을 입도록 배치할 수 있으면 `Happy`, 없으면 `Unhappy` 를 출력한다.

3.  **그리디 알고리즘, 애드 혹 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 5 4 1 2
```

#### 실행결과 1

```py
Happy
```

#### 예제 2

```py
5
7 1 5 7 4
```

#### 실행결과 2

```py
Happy
```

#### 예제 3

```py
7
1 13 2 4 1 1 1
```

#### 실행결과 3

```py
Unhappy
```

<br>

### ⌨️ 문제 풀이

1.  전체 인원 `people = sum(arr)` 와 가장 많은 옷 종류의 개수 `max_value = max(arr)` 를 구한다.

2.  원형 배치에서 가장 많은 종류의 옷을 입은 사람들끼리 이웃하지 않으려면, 나머지 종류의 옷을 입은 사람 수(`people - max_value`)가 최소 `max_value` 명 이상이어야 사이사이에 끼워 넣을 수 있다.

3.  단, **전체 인원이 1명뿐인 경우**(`len(arr) == 1 and arr[0] == 1`)에는 이웃한 다른 사람이 없으므로 예외적으로 `'Happy'` 다.

    ```py
    if len(arr) == 1 and arr[0] == 1:
        print('Happy')

    elif people - max_value < max_value:
        print('Unhappy')
    else:
        print('Happy')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin


n = int(stdin.readline())
arr = list(map(int, stdin.readline().split()))
people = sum(arr)
max_value = max(arr)

if len(arr) == 1 and arr[0] == 1:
    print('Happy')

elif people - max_value < max_value:
    print('Unhappy')
else:
    print('Happy')
```

<br>

### 💾 느낀점

원형 배치라 최다 빈도 옷이 전체의 절반을 넘지 않으면 항상 교차 배치할 수 있다는 비둘기집 원리 성질이 핵심이었다.
인원이 딱 1명인 경우만 따로 `Happy` 로 처리하는 경계 조건을 챙겨 마무리했다.
