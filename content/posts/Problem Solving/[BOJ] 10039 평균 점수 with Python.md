---
author: ["Jxun-h"]
title: "[BOJ] 10039 평균 점수 with Python"
date: "2026-12-15 19:00:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10039" target="_blank">BOJ 10039 평균 점수</a>

<br>

### 💡 조건

1.  학생 5명의 점수가 한 줄에 하나씩 주어진다.

2.  **40점 미만은 40점으로 올린** 뒤 평균을 구한다.

3.  점수는 0 이상 100 이하의 5의 배수이며, 평균은 항상 정수다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10
65
100
30
95
```

#### 실행결과 1

```py
68
```

<br>

### ⌨️ 문제 풀이

1.  점수를 읽으면서 **40보다 작으면 40으로 바꿔** 담았다.

    ```py
    if y < 40:
        y = 40
    ```

2.  다섯 값을 더해 5로 나누면 평균이다.

3.  평균이 항상 정수라는 조건이 있어 나눗셈 뒤 `int` 로 바꿔도 값이 깎이지 않는다.
    `//` 를 써도 같다.

4.  `max(y, 40)` 으로 쓰면 조건문 없이 한 줄로 줄어든다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = []
for x in range(5):
    y = int(stdin.readline().rstrip())
    if y < 40:
        y = 40
    arr.append(y)

print(int(sum(arr) / 5))
```

<br>

### 💾 느낀점

조건이 "40점 미만은 40점"이라 `max` 한 번이면 되는 자리를 조건문으로 적었다.
평균이 항상 정수라는 조건이 있어서 나눗셈 처리를 고민하지 않아도 되는 점은 편했다.
