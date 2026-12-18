---
author: ["Jxun-h"]
title: "[BOJ] 27110 특식 배부 with Python"
date: "2026-12-18 11:10:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "사칙연산", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/27110" target="_blank">BOJ 27110 특식 배부</a>

<br>

### 💡 조건

1.  세 종류의 치킨을 각각 **N마리**씩 주문했다. (1 ≤ N ≤ 1,000)

2.  각 치킨을 가장 선호하는 병사 수 **A, B, C**가 주어질 때, 본인이 선호하는 치킨을 받을 수 있는 **최대 인원수**를 출력한다.

3.  **수학, 사칙연산 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 7 6
```

#### 실행결과 1

```py
11
```

#### 예제 2

```py
10
9 8 7
```

#### 실행결과 2

```py
24
```

#### 예제 3

```py
5
5 5 5
```

#### 실행결과 3

```py
15
```

#### 예제 4

```py
10
100 200 300
```

#### 실행결과 4

```py
30
```

<br>

### ⌨️ 문제 풀이

1.  각 종류별로 배부할 수 있는 인원은 선호 인원 `i` 와 준비된 치킨 수 `n` 중 작은 값(`min(i, n)`)이다.

2.  `A, B, C` 를 순회하며 `i < n` 이면 `i` 를, 아니면 `n` 을 `ans` 에 누적한다.

    ```py
    for i in list(map(int, stdin.readline().split())):
        if i < n:
            ans += i
        else:
            ans += n
    ```

3.  세 종류의 합 `ans` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
ans = 0

for i in list(map(int, stdin.readline().split())):
    if i < n:
        ans += i
    else:
        ans += n

print(ans)
```

<br>

### 💾 느낀점

세 종류의 치킨이 서로 독립이라 각각 `min(선호 인원, N)` 을 구해 더하면 되는 문제였다.
반복문 안에서 `i < n` 여부로 나눠 합산해 직관적으로 정리했다.
