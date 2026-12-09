---
author: ["Jxun-h"]
title: "[BOJ] 20126 교수님의 기말고사 with Python"
date: "2026-12-09 09:08:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/20126" target="_blank">BOJ 20126 교수님의 기말고사</a>

<br>

### 💡 조건

1.  강의실은 0분부터 S분까지 쓸 수 있고, 기말고사는 **M분** 동안 쉬지 않고 진행한다.

2.  이미 잡혀 있는 시험 N개는 서로 겹치지 않으며, 각각 xi분에 시작해 yi분 동안 진행한다.
    한 시험이 끝난 직후 다음 시험이 시작되는 것은 겹치지 않는 것으로 본다.

3.  시험을 시작할 수 있는 **가장 이른 시각**을 출력하고, 불가능하면 -1을 출력한다.

4.  N은 100,000 이하, M ≤ S ≤ 10억이다.

5.  **정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 3 5
0 1
4 1
```

#### 실행결과 1

```py
1
```

#### 예제 2

```py
2 3 5
0 2
4 1
```

#### 실행결과 2

```py
-1
```

<br>

### ⌨️ 문제 풀이

1.  기존 시험을 **시작 시각 순으로 정렬**하면 빈틈이 차례대로 보인다.

2.  확인할 곳은 세 군데뿐이다.

    - **첫 시험 앞** — `time_table[0][0] >= m`
    - **시험과 시험 사이** — `다음 시작 - 현재 끝 >= m`
    - **마지막 시험 뒤** — `마지막 끝 + m <= s`

    ```py
    for i in range(len(time_table) - 1):
        data = sum(time_table[i])
        if time_table[i+1][0] - data >= m:
            return data
    ```

3.  앞에서부터 확인하므로 **처음 찾은 자리가 가장 이른 시각**이다. 따로 비교할 필요가 없다.

4.  `sum(time_table[i])` 는 (시작 + 길이), 즉 그 시험이 끝나는 시각이다.

5.  세 군데 모두 안 되면 -1을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, s = map(int, stdin.readline().split())
time_table = []

for _ in range(n):
    a, b = map(int, stdin.readline().split())
    time_table.append((a, b))

time_table.sort()


def solve():
    if time_table[0][0] >= m:
        return 0

    for i in range(len(time_table) - 1):
        data = sum(time_table[i])
        if time_table[i+1][0] - data >= m:
            return data

    data = sum(time_table[-1])
    if  data + m <= s:
        return data

    return -1


print(solve())
```

<br>

### 💾 느낀점

"빈틈 찾기"를 정렬 한 번으로 정리할 수 있는 문제였다.
경계 세 군데(앞·사이·뒤)를 빠짐없이 보는 것이 전부라, 빠뜨리기 쉬운 쪽은 오히려 양 끝이었다.
