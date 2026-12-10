---
author: ["Jxun-h"]
title: "[BOJ] 1952 달팽이2 with Python"
date: "2026-12-10 10:05:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1952" target="_blank">BOJ 1952 달팽이2</a>

<br>

### 💡 조건

1.  M줄 N칸인 표 위에 **달팽이 모양**으로 선을 그린다. (2 ≤ M, N ≤ 100)

2.  표의 모든 칸이 채워질 때까지 **선이 꺾이는 횟수**를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 3
```

#### 실행결과 1

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  실제로 달팽이를 그리지 않고 **M과 N의 관계로 횟수를 바로 구하는** 식을 썼다.

2.  세로가 가로보다 길면 꺾이는 횟수가 `N × 2 - 1`, 그렇지 않으면 `(짧은 쪽 - 1) × 2` 가 된다.

    ```py
    if m > n:
        print(n * 2 - 1)
    elif m < n:
        print((m-1) * 2)
    elif n == m:
        print((n-1) * 2)
    ```

3.  바깥을 한 바퀴 돌 때마다 꺾이는 횟수가 정해져 있고, 안쪽으로 들어갈수록 같은 규칙이 반복되기 때문에 식으로 접힌다.

4.  M이 2인 경우는 따로 두어 2를 출력하도록 했다.

5.  직접 격자를 채우며 방향이 바뀌는 횟수를 세는 방법도 있는데, 100×100이라 그 방법도 충분히 돌아간다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

m, n = map(int, stdin.readline().rstrip().split())

if m == 2:
    print(2)
else:
    if m > n:
        print(n * 2 - 1)
    elif m < n:
        print((m-1) * 2)
    elif n == m:
        print((n-1) * 2)
```

<br>

### 💾 느낀점

규칙을 찾아 식으로 접은 풀이라 코드는 짧지만, 식이 왜 그렇게 되는지는 작은 표를 몇 개 그려 보고서야 납득이 됐다.
격자를 직접 채우는 풀이와 결과를 맞춰 보는 과정이 필요한 유형이라고 생각한다.
