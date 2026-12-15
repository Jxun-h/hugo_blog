---
author: ["Jxun-h"]
title: "[BOJ] 16099 Larger Sport Facility with Python"
date: "2026-12-15 19:47:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16099" target="_blank">BOJ 16099 Larger Sport Facility</a>

<br>

### 💡 조건

1.  두 학교의 운동장 **가로와 세로**가 각각 주어진다.

2.  **넓이가 더 큰 쪽**의 학교 이름을 출력한다.

3.  같으면 `Tie` 를 출력한다.

4.  각 변은 10^9 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
3 2 4 2
536874368 268792221 598 1204
```

#### 실행결과 1

```py
Eurecom
TelecomParisTech
```

<br>

### ⌨️ 문제 풀이

1.  넓이는 가로 × 세로이므로 두 곱을 비교하면 된다.

    ```py
    if c * d > a * b:
        print("Eurecom")
    ```

2.  각 변이 10^9이라 곱하면 10^18이 된다.
    C나 자바라면 **64비트 정수**를 써야 하지만 파이썬은 그대로 둬도 된다.

3.  입력 순서가 TelecomParisTech 먼저이므로, 변수 짝을 헷갈리지 않게 맞춰야 한다.

4.  같을 때는 `Tie` 를 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for _ in range(int(stdin.readline())):
    a, b, c, d = map(int, stdin.readline().split());

    if c * d > a * b:
        print("Eurecom")
    elif c * d < a * b:
        print("TelecomParisTech")
    else:
        print("Tie")
```

<br>

### 💾 느낀점

비교 한 번이지만 곱한 값의 크기가 자료형을 넘기는, 전형적인 "범위 확인" 문제였다.
학교 이름을 그대로 출력해야 해서 철자를 옮겨 적는 데 더 신경 썼다.
