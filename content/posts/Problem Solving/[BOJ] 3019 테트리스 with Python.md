---
author: ["Jxun-h"]
title: "[BOJ] 3019 테트리스 with Python"
date: "2026-12-15 18:12:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3019" target="_blank">BOJ 3019 테트리스</a>

<br>

### 💡 조건

1.  C열짜리 테트리스 필드의 **각 칸 높이**와 떨어뜨릴 **블록 번호**가 주어진다.

2.  블록은 회전(90·180·270도)과 좌우 이동이 가능하다.

3.  블록이 놓였을 때 **블록과 바닥(또는 다른 블록) 사이에 빈 칸이 생기면 안 된다.**

4.  블록을 놓는 **서로 다른 방법의 수**를 출력한다.

5.  **구현, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
6 5
2 1 1 1 0 1
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
5 1
0 0 0 0 0
```

#### 실행결과 2

```py
7
```

#### 예제 3

```py
9 4
4 3 5 4 6 5 7 6 6
```

#### 실행결과 3

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  빈 칸이 생기면 안 되므로, 블록이 놓일 수 있는지는 **닿는 칸들의 높이 관계**로만 정해진다.
    블록 번호마다 가능한 회전 모양이 정해져 있으니, 모양별로 조건을 적으면 된다.

2.  1번(길이 4 막대)은 세로로 세우면 **어느 칸에나** 놓을 수 있어 C가지,
    눕히면 **연속한 네 칸의 높이가 모두 같을 때**만 놓을 수 있다.

    ```py
    if b == 1:
        answer += n
        for i in range(n - 3):
            if block[i] == block[i + 1] == block[i + 2] == block[i + 3]:
                answer += 1
    ```

3.  2번(정사각형)은 회전해도 모양이 같고, **이웃한 두 칸의 높이가 같을 때**만 놓인다.

4.  3·4번(ㄴ 모양)은 회전이 네 가지다.
    두 칸짜리 조건은 높이가 1 차이 나야 하고, 세 칸짜리 조건은 두 칸이 같고 나머지가 1 높아야 한다.

    ```py
    if block[i] == block[i + 1] == block[i + 2] - 1:
    ```

5.  5·6·7번도 같은 방식으로, 회전 모양마다 **높이 패턴**을 조건문으로 옮겼다.

6.  C가 100 이하라 모든 위치를 훑어도 금방 끝난다.
    어려운 부분은 속도가 아니라 **일곱 블록의 회전 모양을 빠짐없이 적는 것**이다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, b = map(int, stdin.readline().split())
block = list(map(int, stdin.readline().split()))
answer = 0

if b == 1:
    answer += n
    for i in range(n - 3):
        if block[i] == block[i + 1] == block[i + 2] == block[i + 3]:
            answer += 1

elif b == 2:
    for i in range(n - 1):
        if block[i] == block[i + 1]:
            answer += 1

elif b == 3:
    for i in range(n - 2):
        if block[i] == block[i + 1] == block[i + 2] - 1:
            answer += 1

    for i in range(n - 1):
        if block[i] - 1 == block[i + 1]:
            answer += 1
    
elif b == 4:
    for i in range(n - 2):
        if block[i] - 1 == block[i + 1] == block[i + 2]:
            answer += 1

    for i in range(n - 1):
        if block[i] == block[i + 1] - 1:
            answer += 1

elif b == 5:
    for i in range(n - 2):
        if block[i] == block[i + 1] == block[i + 2]:
            answer += 1

        if block[i] == block[i + 1] + 1 == block[i + 2]:
            answer += 1

    for i in range(n - 1):
        if block[i] == block[i + 1] - 1:
            answer += 1

        if block[i] - 1 == block[i + 1]:
            answer += 1

elif b == 6:
    for i in range(n - 2):
        if block[i] == block[i + 1] == block[i + 2]:
            answer += 1

        if block[i] + 1 == block[i + 1] == block[i + 2]:
            answer += 1

    for i in range(n - 1):
        if block[i] == block[i + 1]:
            answer += 1

        if block[i] == block[i + 1] + 2:
            answer += 1

elif b == 7:
    for i in range(n - 2):
        if block[i] == block[i + 1] == block[i + 2]:
            answer += 1

        if block[i] == block[i + 1] == block[i + 2] + 1:
            answer += 1

    for i in range(n - 1):
        if block[i] == block[i + 1]:
            answer += 1

        if block[i] + 2 == block[i + 1]:
            answer += 1

print(answer)
```

<br>

### 💾 느낀점

알고리즘보다 경우를 빠뜨리지 않는 것이 전부인 문제였다. 블록 모양을 종이에 그려 가며 조건을 적었다.
조건문이 길게 늘어져 보기 좋지는 않지만, 모양 하나하나를 눈으로 확인할 수 있어서 오히려 고치기는 쉬웠다.
