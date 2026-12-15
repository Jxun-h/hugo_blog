---
author: ["Jxun-h"]
title: "[BOJ] 2531 회전 초밥 with Python"
date: "2026-12-15 21:51:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "투 포인터", "슬라이딩 윈도우", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2531" target="_blank">BOJ 2531 회전 초밥</a>

<br>

### 💡 조건

1.  **원형 벨트**에 초밥 N개가 놓여 있고, 연속한 **k개**를 먹는다.

2.  쿠폰으로 초밥 **c번**을 하나 더 먹을 수 있다.

3.  먹을 수 있는 **초밥 종류의 최대 수**를 출력한다.

4.  **투 포인터, 슬라이딩 윈도우 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
8 30 4 30
7
9
7
30
2
7
9
25
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
8 50 4 7
2
7
9
25
7
9
7
30
```

#### 실행결과 2

```py
4
```

<br>

### ⌨️ 문제 풀이

1.  원형이므로 배열을 **두 번 이어 붙여** 직선처럼 다룬다.

    ```py
    sushi *= 2
    ```

2.  창(윈도우)을 한 칸씩 옮기며 **빠지는 초밥과 들어오는 초밥**만 갱신한다.
    매번 세면 N × k가 되는데, 이 방식은 한 번 훑는 것으로 끝난다.

    ```py
    sushi_cnt[sushi[l - 1]] -= 1
    if sushi_cnt[sushi[l - 1]] == 0:
        total -= 1
    ```

3.  종류 수는 **개수가 0에서 1이 될 때 늘고, 1에서 0이 될 때 줄어든다.**

4.  쿠폰 초밥이 창 안에 없으면 종류가 하나 늘어난다.

    ```py
    answer = total if sushi_cnt[c] >= 1 else total + 1
    ```

5.  창의 시작 위치마다 그 값을 구해 최댓값을 고른다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, d, k, c = map(int, stdin.readline().split())
sushi = []
for _ in range(n):
    sushi.append(int(stdin.readline()))

sushi *= 2
sushi_cnt = [0 for _ in range(1, d + 2)]
total = 0

""" 0번째부터 k - 1번 째까지 고려해서 먹을 수 있는 스시의 가짓수"""
for i in range(k):
    sushi_cnt[sushi[i]] += 1
    if sushi_cnt[sushi[i]] == 1:
        total += 1

answer = total if sushi_cnt[c] >= 1 else total + 1


""" 여기서 최대 가짓수"""
for l in range(1, n):
    sushi_cnt[sushi[l - 1]] -= 1
    if sushi_cnt[sushi[l - 1]] == 0:
        total -= 1

    sushi_cnt[sushi[l + k - 1]] += 1
    if sushi_cnt[sushi[l + k - 1]] == 1:
        total += 1

    if sushi_cnt[c] == 0:
        answer = max(total + 1, answer)
    else:
        answer = max(total, answer)

print(answer)
```

<br>

### 💾 느낀점

원형을 두 배로 이어 붙여 직선으로 바꾸는 처리가 이런 문제의 정석이라는 걸 다시 확인했다.
종류 수를 개수가 0이 되는 순간으로만 갱신하면, 매번 세지 않아도 되는 점이 핵심이었다.
