---
author: ["Jxun-h"]
title: "[BOJ] 13496 The Merchant of Venice with Python"
date: "2026-12-09 17:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13496" target="_blank">BOJ 13496 The Merchant of Venice</a>

<br>

### 💡 조건

1.  첫 줄에 데이터 세트의 수 K가 주어진다.

2.  각 데이터 세트의 첫 줄에 배의 수 n, 배의 속도 s, 남은 날짜 d가 주어진다. (0 ≤ n ≤ 200, 1 ≤ s ≤ 100, 1 ≤ d ≤ 365)

3.  이어서 n개의 줄에 배의 **거리 d<sub>i</sub>** 와 **화물의 가치 v<sub>i</sub>** 가 주어진다.

4.  d일 안에 도착할 수 있는 배의 화물 가치를 모두 더해 출력한다. **정확히 d일에 도착하는 배도 포함**한다.

5.  각 데이터 세트마다 `Data Set x:` 를 먼저 출력한다.

6.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 20 31
42 70
1000 2000
512 121
3 10 3
29 1
30 2
31 4
```

#### 실행결과 1

```py
Data Set 1:
191

Data Set 2:
3
```

<br>

### ⌨️ 문제 풀이

1.  배가 d일 동안 갈 수 있는 거리는 `s × d` 로 고정이다. 이를 먼저 구해 두고 비교에 쓴다.

    ```py
    temp = s * d
    ```

2.  각 배의 거리가 그 값 **이하면** 제때 도착한다. 정확히 같은 경우도 포함되므로 `<=` 로 비교한다.

3.  도착하는 배의 가치만 더해 나간다.

    ```py
    if di <= temp:
        answer += vi
    ```

4.  출력은 데이터 세트 번호 줄과 값 줄 두 줄이고, 세트 사이에 빈 줄을 하나 둔다.

5.  배가 한 척도 없는 경우(n = 0)에는 반복이 돌지 않아 0이 그대로 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for i in range(int(stdin.readline())):
    n, s, d = map(int, stdin.readline().split())
    temp = s * d
    answer = 0

    for _ in range(n):
        di, vi = map(int, stdin.readline().split())
        if di <= temp:
            answer += vi

    print("Data Set {}:\n{}".format(i + 1, answer))
    print()
```

<br>

### 💾 느낀점

문제의 배경 설명이 길지만, 실제로는 거리 비교와 합산만 남는 문제였다.
출력 형식에 빈 줄이 끼어 있어 그 부분을 예제와 맞춰 보는 데 시간이 더 걸렸다.
