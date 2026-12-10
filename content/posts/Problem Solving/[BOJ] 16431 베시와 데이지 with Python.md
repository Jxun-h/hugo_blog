---
author: ["Jxun-h"]
title: "[BOJ] 16431 베시와 데이지 with Python"
date: "2026-12-10 09:40:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16431" target="_blank">BOJ 16431 베시와 데이지</a>

<br>

### 💡 조건

1.  1,000 × 1,000 격자에서 베시, 데이지, 농부 존의 좌표가 주어진다.

2.  **베시는 꼭짓점을 공유하는 여덟 방향**으로, **데이지는 변을 공유하는 네 방향**으로 1초에 한 칸 움직인다.

3.  두 소가 최단 경로로 갈 때 **누가 먼저 도착하는지** 출력한다.

4.  베시가 빠르면 `bessie`, 데이지가 빠르면 `daisy`, 같으면 `tie` 다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
1 1
2 3
```

#### 실행결과 1

```py
bessie
```

#### 예제 2

```py
13 13
11 11
11 12
```

#### 실행결과 2

```py
daisy
```

#### 예제 3

```py
4 5
5 4
4 4
```

#### 실행결과 3

```py
tie
```

<br>

### ⌨️ 문제 풀이

1.  탐색을 돌릴 필요 없이 **거리 계산으로 끝나는** 문제지만, 제출한 코드는 한 칸씩 직접 움직이는 방식으로 풀었다.

2.  베시는 대각선으로 갈 수 있으므로, 가로와 세로가 모두 남아 있으면 **대각선으로** 움직인다.

    ```py
    elif (bessie[0] < goal[0]) and (bessie[1] < goal[1]):
        bessie[0] += 1
        bessie[1] += 1
    ```

3.  한쪽 좌표가 맞으면 남은 방향으로만 직진한다. 결국 걸린 시간은 **두 좌표 차이 중 큰 값**이 된다.

4.  데이지는 네 방향뿐이라 가로와 세로를 따로 움직이고, 걸린 시간은 **두 차이의 합**이 된다.

5.  두 횟수를 비교해 작은 쪽을 출력하고, 같으면 `tie` 를 출력한다.

6.  좌표가 1,000까지라 한 칸씩 움직여도 최대 2,000번 정도라 부담이 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

bessie = list(map(int, stdin.readline().split()))
daisy = list(map(int, stdin.readline().split()))
goal = list(map(int, stdin.readline().split()))

cnt_b = 0
cnt_d = 0

while True:
    if bessie == goal:
        break

    elif (bessie[0] < goal[0]) and (bessie[1] < goal[1]):
        bessie[0] += 1
        bessie[1] += 1
        cnt_b += 1

    elif (bessie[0] > goal[0]) and (bessie[1] > goal[1]):
        bessie[0] -= 1
        bessie[1] -= 1
        cnt_b += 1

    elif (bessie[0] < goal[0]) and (bessie[1] > goal[1]):
        bessie[0] += 1
        bessie[1] -= 1
        cnt_b += 1

    elif (bessie[0] > goal[0]) and (bessie[1] < goal[1]):
        bessie[0] -= 1
        bessie[1] += 1
        cnt_b += 1

    elif bessie[0] < goal[0]:
        bessie[0] += 1
        cnt_b += 1

    elif bessie[0] > goal[0]:
        bessie[0] -= 1
        cnt_b += 1

    elif bessie[1] < goal[1]:
        bessie[1] += 1
        cnt_b += 1

    elif bessie[1] > goal[1]:
        bessie[1] -= 1
        cnt_b += 1

while True:
    if daisy == goal:
        break

    elif daisy[0] < goal[0]:
        daisy[0] += 1
        cnt_d += 1

    elif daisy[0] > goal[0]:
        daisy[0] -= 1
        cnt_d += 1

    elif daisy[1] < goal[1]:
        daisy[1] += 1
        cnt_d += 1

    elif daisy[1] > goal[1]:
        daisy[1] -= 1
        cnt_d += 1

if cnt_b < cnt_d:
    print('bessie')
elif cnt_b == cnt_d:
    print('tie')
else: print('daisy')
```

<br>

### 💾 느낀점

식으로 적으면 두 줄이면 끝나는 문제인데, 움직임을 그대로 흉내 내는 쪽으로 풀었다.
조건문이 길어지긴 했지만 각 소의 이동 규칙이 코드에 그대로 드러난다는 점은 나쁘지 않았다.
