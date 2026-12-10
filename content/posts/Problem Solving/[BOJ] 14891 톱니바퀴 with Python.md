---
author: ["Jxun-h"]
title: "[BOJ] 14891 톱니바퀴 with Python"
date: "2026-12-10 09:18:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "시뮬레이션", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/14891" target="_blank">BOJ 14891 톱니바퀴</a>

<br>

### 💡 조건

1.  톱니 8개짜리 톱니바퀴 4개가 일렬로 놓여 있고, 각 톱니는 N극(0) 또는 S극(1)이다.

2.  회전시킬 톱니바퀴 번호와 방향(1: 시계, -1: 반시계)이 K번 주어진다.

3.  맞닿은 톱니의 **극이 다르면** 옆 톱니바퀴가 **반대 방향으로** 함께 돌고, 같으면 돌지 않는다.

4.  모두 돌린 뒤 **12시 방향이 S극인 톱니바퀴**의 점수를 더해 출력한다. (1번 1점, 2번 2점, 3번 4점, 4번 8점)

5.  **구현, 시뮬레이션 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10101111
01111101
11001110
00000010
2
3 -1
1 1
```

#### 실행결과 1

```py
7
```

#### 예제 2

```py
11111111
11111111
11111111
11111111
3
1 1
2 1
3 1
```

#### 실행결과 2

```py
15
```

#### 예제 3

```py
10001011
10000011
01011011
00111101
5
1 1
2 1
3 1
4 1
1 -1
```

#### 실행결과 3

```py
6
```

#### 예제 4

```py
10010011
01010011
11100011
01010101
8
1 1
2 1
3 1
4 1
1 -1
2 -1
3 -1
4 -1
```

#### 실행결과 4

```py
5
```

<br>

### ⌨️ 문제 풀이

1.  회전은 **연쇄적으로** 일어나므로, 돌리기 전에 **어느 바퀴가 어느 방향으로 돌지 먼저 정해** 두어야 한다.
    하나씩 돌리면서 옆을 보면 이미 바뀐 극을 보게 된다.

    ```py
    isRotate = [False for i in range(4)]
    direction = [0 for i in range(4)]
    ```

2.  맞닿는 자리는 정해져 있다. 왼쪽 바퀴의 **2번 칸**과 오른쪽 바퀴의 **6번 칸**이 서로 닿는다.

3.  오른쪽으로 한 칸씩 나아가며 극이 다르면 방향을 뒤집어 기록하고, 같으면 거기서 멈춘다.

    ```py
    for i in range(n + 1, 4):
        if s[tempn][2] != s[i][6]:
            isRotate[i] = True
            tempd = -tempd
    ```

4.  왼쪽으로도 같은 방식으로 훑는다. 이때는 비교하는 칸이 반대가 된다.

5.  돌 바퀴가 모두 정해지면 그때 실제로 돌린다.
    시계 방향은 맨 뒤를 떼어 앞에 붙이고, 반시계 방향은 맨 앞을 떼어 뒤에 붙인다.

6.  마지막에 각 바퀴의 0번 칸이 S극이면 `2의 번호 제곱` 을 더해 점수를 구한다.

    ```py
    if s[i][0] == "1":
        result += 2 ** i
    ```

<br>

### 🖥 소스 코드

```py
import sys
input = sys.stdin.readline
def rotation(n, d):
    isRotate = [False for i in range(4)]
    direction = [0 for i in range(4)]
    isRotate[n] = True
    direction[n] = d
    tempn = n
    tempd = d
    for i in range(n + 1, 4):
        if s[tempn][2] != s[i][6]:
            isRotate[i] = True
            tempd = -tempd
            direction[i] = tempd
            tempn = i
        else:
            break
    tempn = n
    tempd = d
    for i in range(n - 1, -1, -1):
        if s[tempn][6] != s[i][2]:
            isRotate[i] = True
            tempd = -tempd
            direction[i] = tempd
            tempn = i
        else:
            break
    for i in range(4):
        if isRotate[i]:
            if direction[i] == 1:
                temp = s[i].pop()
                s[i] = [temp] + s[i]
            else:
                temp = s[i][0]
                del s[i][0]
                s[i].append(temp)
s = []
r = []
for i in range(4):
    s.append(list(input().strip()))
k = int(input())
for i in range(k):
    a, b = map(int, input().split())
    r.append([a - 1, b])
for n, d in r:
    rotation(n, d)
result = 0
for i in range(4):
    if s[i][0] == "1":
        result += 2 ** i
print(result)
```

<br>

### 💾 느낀점

연쇄 회전을 다루는 문제라, 판정과 실행을 분리하는 것이 가장 중요했다.
맞닿는 칸이 2번과 6번으로 고정이라는 점만 정리해 두면 나머지는 리스트를 돌리는 일뿐이었다.
