---
author: ["Jxun-h"]
title: "[BOJ] 15921 수찬은 마린보이야!! with Python"
date: "2026-12-15 19:42:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/15921" target="_blank">BOJ 15921 수찬은 마린보이야!!</a>

<br>

### 💡 조건

1.  연습 기록 N개가 주어진다.

2.  **(기록들의 평균) / (기록 하나를 균일한 확률로 뽑을 때의 기댓값)** 을 소수점 둘째 자리까지 출력한다.

3.  N이 0이면 `divide by zero` 를 출력한다.

4.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
5 10 10 15 20
```

#### 실행결과 1

```py
1.00
```

#### 예제 2

```py
0
```

#### 실행결과 2

```py
divide by zero
```

<br>

### ⌨️ 문제 풀이

1.  균일한 확률로 하나를 뽑을 때의 **기댓값은 곧 평균**이다.
    그래서 분자와 분모가 같고, 답은 항상 **1.00** 이다.

2.  제출한 코드는 평균과 기댓값을 각각 구해 나눴다.
    정의대로 계산해도 결과는 같다.

    ```py
    print("%.2f" % ((average / n) / hwak))
    ```

3.  진짜 조건은 **N이 0인 경우**다. 그때는 나눌 수 없으므로 정해진 문구를 출력한다.

4.  기록이 양수라 0으로 나뉘는 다른 경우는 없다.

5.  출력 형식이 소수점 둘째 자리까지이므로 `%.2f` 로 맞췄다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
arr = list(map(int, stdin.readline().rstrip().split()))
average = 0
hwak = 0
if n != 0:
    for x in arr:
        average += x
        hwak += x / n

    print("%.2f" % ((average / n) / hwak))
else:
    print('divide by zero')
```

<br>

### 💾 느낀점

문제 설명이 길지만 평균과 기댓값이 같다는 것만 알면 답이 1로 정해진다.
진짜 확인하려는 것이 예외 처리(N이 0)라는 점이 분명해지는 문제였다.
