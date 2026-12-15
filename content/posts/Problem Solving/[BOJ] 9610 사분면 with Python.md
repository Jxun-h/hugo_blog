---
author: ["Jxun-h"]
title: "[BOJ] 9610 사분면 with Python"
date: "2026-12-15 18:55:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/9610" target="_blank">BOJ 9610 사분면</a>

<br>

### 💡 조건

1.  점의 좌표 (x, y)가 n개 주어진다.

2.  **각 사분면과 축**에 점이 몇 개 있는지 센다.

3.  x나 y가 0이면 축 위의 점이다.

4.  `Q1: 개수` 형식으로 사분면 네 줄과 `AXIS: 개수` 를 출력한다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
0 0
0 1
1 1
3 -3
2 2
```

#### 실행결과 1

```py
Q1: 2
Q2: 0
Q3: 0
Q4: 1
AXIS: 2
```

<br>

### ⌨️ 문제 풀이

1.  **축 위의 점을 가장 먼저** 걸러야 한다.
    x나 y가 0이면 어느 사분면에도 속하지 않는다.

    ```py
    if x == 0 or y == 0:
        axis += 1
    ```

2.  나머지는 두 좌표의 부호로 갈린다.
    x>0·y>0은 1사분면, x<0·y>0은 2사분면, 둘 다 음수면 3사분면, x>0·y<0은 4사분면이다.

3.  부호 비교는 `x < 0 < y` 처럼 이어 쓰면 한눈에 들어온다.

4.  세는 변수를 사분면마다 따로 두고 마지막에 형식에 맞춰 출력했다.

5.  리스트나 딕셔너리로 세면 출력도 반복으로 처리할 수 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

q1, q2, q3, q4, axis = 0, 0, 0, 0, 0
for step in range(int(stdin.readline().rstrip())):
    x, y = map(int, stdin.readline().rstrip().split())

    if x == 0 or y == 0:
        axis += 1

    elif x < 0 < y:
        q2 += 1

    elif y < 0 < x:
        q4 += 1

    elif x > 0 and y > 0:
        q1 += 1

    elif x < 0 and y < 0:
        q3 += 1

print('Q1:', q1)
print('Q2:', q2)
print('Q3:', q3)
print('Q4:', q4)
print('AXIS:', axis)
```

<br>

### 💾 느낀점

축 위의 점을 먼저 거르지 않으면 부호 비교에서 0이 어느 쪽으로도 가지 않아 빠진다.
조건의 순서가 결과를 바꾸는 문제라, 예외부터 처리하는 습관이 도움이 됐다.
