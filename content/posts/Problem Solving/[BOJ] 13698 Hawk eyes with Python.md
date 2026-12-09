---
author: ["Jxun-h"]
title: "[BOJ] 13698 Hawk eyes with Python"
date: "2026-12-09 17:24:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13698" target="_blank">BOJ 13698 Hawk eyes</a>

<br>

### 💡 조건

1.  컵 네 개가 일렬로 놓여 있고, **가장 왼쪽 컵에 작은 공**, **가장 오른쪽 컵에 큰 공**이 들어 있다.

2.  컵 두 개의 위치를 바꾸는 방법 여섯 가지가 `A`부터 `F`까지로 주어진다.

3.  섞는 순서가 주어질 때 **작은 공과 큰 공의 최종 위치**를 차례로 출력한다. 위치는 왼쪽부터 1, 2, 3, 4다.

4.  컵은 최대 200번 섞는다.

5.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
AB
```

#### 실행결과 1

```py
2
4
```

<br>

### ⌨️ 문제 풀이

1.  컵이 네 개뿐이라 **리스트 하나로 상태를 들고** 순서대로 바꿔 주면 된다.

2.  시작 상태는 양 끝에 공이 하나씩 있는 모양이다.

    ```py
    cups = ['s', 0, 0, 'b']
    ```

3.  `A`~`F` 는 각각 바꿀 두 자리가 정해져 있으므로, 문자마다 해당하는 두 칸을 맞바꾼다.

    ```py
    if step == 'A':
        tmp = cups[0]
        cups[0] = cups[1]
        cups[1] = tmp
    ```

4.  섞기가 끝나면 두 공의 위치를 찾아 **1부터 세는 번호**로 바꿔 출력한다.

    ```py
    print(cups.index('s')+1)
    print(cups.index('b')+1)
    ```

5.  공이 어디 있는지 따로 추적하지 않고 컵 전체를 그대로 섞은 뒤 마지막에 찾는 방식이라, 규칙을 옮겨 적기만 하면 된다.

6.  최대 200번이라 매번 자리를 바꾸는 비용은 생각할 필요가 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

shuffle = list(stdin.readline().rstrip())
cups = ['s', 0, 0, 'b']

for step in shuffle:
    if step == 'A':
        tmp = cups[0]
        cups[0] = cups[1]
        cups[1] = tmp

    elif step == 'B':
        tmp = cups[0]
        cups[0] = cups[2]
        cups[2] = tmp

    elif step == 'C':
        tmp = cups[0]
        cups[0] = cups[3]
        cups[3] = tmp

    elif step == 'D':
        tmp = cups[1]
        cups[1] = cups[2]
        cups[2] = tmp

    elif step == 'E':
        tmp = cups[1]
        cups[1] = cups[3]
        cups[3] = tmp

    elif step == 'F':
        tmp = cups[2]
        cups[2] = cups[3]
        cups[3] = tmp

print(cups.index('s')+1)
print(cups.index('b')+1)
```

<br>

### 💾 느낀점

바꿀 자리가 정해진 여섯 가지를 그대로 옮기는 문제라, 조건문이 길어졌을 뿐 어려운 부분은 없었다.
공의 위치를 따로 쫓는 대신 상태 전체를 들고 가는 쪽이 실수할 여지가 적다고 생각한다.
