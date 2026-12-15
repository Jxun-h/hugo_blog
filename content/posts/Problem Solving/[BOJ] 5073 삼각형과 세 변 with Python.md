---
author: ["Jxun-h"]
title: "[BOJ] 5073 삼각형과 세 변 with Python"
date: "2026-12-15 18:22:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5073" target="_blank">BOJ 5073 삼각형과 세 변</a>

<br>

### 💡 조건

1.  세 변의 길이가 주어진다.

2.  세 변이 모두 같으면 **Equilateral**, 두 변만 같으면 **Isosceles**, 모두 다르면 **Scalene** 이다.

3.  **가장 긴 변이 나머지 두 변의 합보다 짧지 않으면** 삼각형이 아니므로 `Invalid` 를 출력한다.

4.  마지막 줄 `0 0 0` 은 계산하지 않는다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 7 7
6 5 4
3 2 5
6 2 6
0 0 0
```

#### 실행결과 1

```py
Equilateral
Scalene
Invalid
Isosceles
```

<br>

### ⌨️ 문제 풀이

1.  먼저 **정렬**해 두면 가장 긴 변이 맨 뒤로 온다. 삼각형 조건을 확인하기 쉬워진다.

    ```py
    if arr[-1] >= sum(arr[:2]):
        print('Invalid')
    ```

2.  삼각형 조건을 **가장 먼저** 확인해야 한다.
    길이가 같아도 삼각형이 아닐 수 있으므로 순서를 바꾸면 틀린다.

3.  세 변이 모두 같은지는 `==` 를 이어 쓰면 된다.

4.  두 변만 같은 경우는 `Counter` 의 값에 2가 있는지로 확인했다.
    정렬돼 있으므로 이웃한 두 변을 비교해도 된다.

5.  `0 0 0` 은 정렬해도 세 값이 0이므로 그대로 확인해 멈춘다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import Counter as cc

while 1:
    arr = sorted(list(map(int, stdin.readline().rstrip().split())))

    if arr[0] == 0 and arr[1] == 0 and arr[2] == 0:
        break

    else:
        if arr[-1] >= sum(arr[:2]):
            print('Invalid')

        elif arr[0] == arr[1] == arr[2]:
            print('Equilateral')

        elif 2 in cc(arr).values():
            print('Isosceles')

        else:
            print('Scalene')
```

<br>

### 💾 느낀점

분기 자체는 쉬운데 삼각형 조건을 뒤에 두면 조용히 틀리는 문제라 순서가 핵심이었다.
정렬 한 번으로 "가장 긴 변"을 고정해 두면 조건식이 단순해진다는 걸 다시 확인했다.
