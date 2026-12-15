---
author: ["Jxun-h"]
title: "[BOJ] 11109 괴짜 교수 with Python"
date: "2026-12-15 19:11:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11109" target="_blank">BOJ 11109 괴짜 교수</a>

<br>

### 💡 조건

1.  병렬 버전 개발 시간 **d**, 실행 횟수 **n**, 직렬 실행 시간 **s**, 병렬 실행 시간 **p** 가 주어진다.

2.  병렬화했을 때 총 작업량은 **d + n×p**, 하지 않으면 **n×s** 다.

3.  병렬화가 유리하면 `parallelize`, 불리하면 `do not parallelize`,
    같으면 `does not matter` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
10 2 3 2
20 5 8 2
0 2 1 1
```

#### 실행결과 1

```py
do not parallelize
parallelize
does not matter
```

<br>

### ⌨️ 문제 풀이

1.  두 경우의 총 시간을 각각 계산해 비교하면 된다.

    ```py
    b = d+n*p
    j = n*s
    ```

2.  병렬 쪽에는 **개발 시간이 한 번만** 더해진다.
    실행 횟수에 곱하지 않도록 주의해야 한다.

3.  세 가지 결과를 조건문으로 갈랐다. 같을 때를 먼저 확인하면 나머지가 깔끔해진다.

4.  값이 커 보이지만 d가 100만, n이 10만, s·p가 1000 이하라 곱해도 파이썬에서는 문제없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    d, n, s, p = map(int, stdin.readline().rstrip().split())
    b = d+n*p
    j = n*s
    if b == j:
        print('does not matter')
    elif b > j:
        print('do not parallelize')
    else:
        print('parallelize')
```

<br>

### 💾 느낀점

문제 설명이 길지만 식 두 개를 비교하는 것이 전부였다.
개발 시간을 실행 횟수에 곱하지 않는다는 점만 확인하면 바로 풀리는 문제였다.
