---
author: ["Jxun-h"]
title: "[BOJ] 3028 창영마을 with Python"
date: "2026-12-09 10:09:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3028" target="_blank">BOJ 3028 창영마을</a>

<br>

### 💡 조건

1.  컵 세 개가 일렬로 놓여 있고 **가장 왼쪽 컵**에 공이 들어 있다.

2.  섞는 방법은 세 가지다.
    `A` 는 첫 번째와 두 번째, `B` 는 두 번째와 세 번째, `C` 는 첫 번째와 세 번째를 바꾼다.

3.  섞은 순서가 주어지면 **공이 몇 번째 컵에 있는지** 출력한다.

4.  컵은 최대 50번 섞는다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
AB
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
CBABCACCC
```

#### 실행결과 2

```py
1
```

<br>

### ⌨️ 문제 풀이

1.  컵이 세 개뿐이고 섞는 횟수도 50번 이하라 **그대로 따라 해 보면** 된다.

2.  컵 상태를 참·거짓 세 칸으로 두고, 공이 있는 칸만 참으로 시작한다.

    ```py
    cups = [True, False, False]
    ```

3.  글자마다 해당하는 두 칸의 값을 서로 바꾼다.
    공이 어디 있든 신경 쓸 필요 없이 **칸 자체를 맞바꾸면** 공도 따라 움직인다.

    ```py
    if step == 'A':
        tmp = cups[0]
        cups[0] = cups[1]
        cups[1] = tmp
    ```

4.  `B` 는 두 번째와 세 번째, 나머지(`C`)는 첫 번째와 세 번째를 바꾼다.

5.  끝난 뒤 참인 칸의 위치를 찾아 1을 더해 출력한다.

    ```py
    print(cups.index(True)+1)
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

arr = list(stdin.readline().rstrip())
cups = [True, False, False]

for step in arr:
    if step == 'A':
        tmp = cups[0]
        cups[0] = cups[1]
        cups[1] = tmp

    elif step == 'B':
        tmp = cups[1]
        cups[1] = cups[2]
        cups[2] = tmp

    else:
        tmp = cups[0]
        cups[0] = cups[2]
        cups[2] = tmp

print(cups.index(True)+1)
```

<br>

### 💾 느낀점

공의 위치를 숫자 하나로 들고 다니며 조건문으로 옮기는 방법도 있었지만, 칸을 통째로 맞바꾸는 쪽이 생각할 거리가 적었다.
상태가 작을 때는 요령을 찾기보다 그대로 흉내 내는 편이 빠른 것 같다.
