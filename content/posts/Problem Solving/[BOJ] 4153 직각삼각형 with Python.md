---
author: ["Jxun-h"]
title: "[BOJ] 4153 직각삼각형 with Python"
date: "2026-12-15 20:36:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4153" target="_blank">BOJ 4153 직각삼각형</a>

<br>

### 💡 조건

1.  세 변의 길이가 주어질 때 **직각삼각형**인지 판정한다.

2.  맞으면 `right`, 아니면 `wrong` 을 출력한다.

3.  `0 0 0` 이 나오면 입력이 끝난다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 8 10
25 52 60
5 12 13
0 0 0
```

#### 실행결과 1

```py
right
wrong
right
```

<br>

### ⌨️ 문제 풀이

1.  **정렬**해 두면 가장 긴 변이 맨 뒤로 온다. 그 변이 빗변 후보다.

2.  피타고라스 정리로 `a² + b² == c²` 인지 확인한다.

    ```py
    arr.sort()
    if arr[0] ** 2 + arr[1] ** 2 == arr[2] ** 2:
        print('right')
    ```

3.  **제곱한 채로 비교**하므로 제곱근을 쓰지 않아 오차가 없다.

4.  세 수의 합이 0이면 끝이다. 모두 양수이므로 합으로 판정해도 된다.

5.  어느 변이 빗변인지 모르므로 정렬이 꼭 필요하다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    arr = list(map(int, stdin.readline().split()))
    if sum(arr) == 0:
        break
    arr.sort()
    if arr[0] ** 2 + arr[1] ** 2 == arr[2] ** 2:
        print('right')
    else:
        print('wrong')
```

<br>

### 💾 느낀점

정렬 한 번으로 빗변을 고정하면 조건이 한 줄로 끝나는 문제였다.
제곱근을 쓰지 않고 제곱한 상태로 비교하는 것이 정수 문제에서는 늘 안전하다.
