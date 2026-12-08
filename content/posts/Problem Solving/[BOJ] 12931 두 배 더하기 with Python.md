---
author: ["Jxun-h"]
title: "[BOJ] 12931 두 배 더하기 with Python"
date: "2026-12-08 19:24:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12931" target="_blank">BOJ 12931 두 배 더하기</a>

<br>

### 💡 조건

1.  길이가 N이고 모든 값이 0인 배열 A가 있다. 쓸 수 있는 연산은 두 가지다.
    **값 하나를 1 증가**시키거나, **모든 값을 두 배**로 만든다.

2.  배열 B가 주어질 때 A를 B로 만드는 **연산의 최소 횟수**를 구한다.

3.  N은 50 이하이고, B의 원소는 0 이상 1,000 이하이다.

4.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
2 1
```

#### 실행결과 1

```py
3
```

#### 예제 2

```py
3
16 16 16
```

#### 실행결과 2

```py
7
```

#### 예제 3

```py
1
100
```

#### 실행결과 3

```py
9
```

#### 예제 4

```py
5
0 0 1 0 1
```

#### 실행결과 4

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  0에서 B로 올라가는 길을 찾기보다 **B에서 0으로 내려오는 길**을 보는 편이 쉽다.
    두 배의 반대는 절반, 1 증가의 반대는 1 빼기다.

2.  내려올 때는 **절반이 가능하면 무조건 절반**이다. 한 번에 모든 값을 줄이기 때문이다.
    홀수가 하나라도 있으면 절반으로 못 내려가므로, 그 홀수들을 먼저 1씩 빼야 한다.

3.  그래서 매 바퀴마다 모든 원소가 짝수인지 센다.
    전부 짝수면(`cnt == n`) 미리 만들어 둔 `temp` 로 갈아 끼우고 연산 횟수를 **1만** 더한다.

    ```py
    if chk:
        B = temp
        res += 1
    ```

4.  홀수가 있으면 `bad` 에 모아 둔 자리들을 1씩 깎고, 깎은 **개수만큼** 연산 횟수를 더한다.

    ```py
    for i in bad:
        B[i] -= 1
        res += 1
    ```

5.  B가 전부 0이 되면 `A != B` 가 거짓이 되어 반복이 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
A = [0 for _ in range(n)]
B = list(map(int, stdin.readline().split()))
res = 0
bad = []

# 두 배
while A != B:
    cnt = 0
    chk = False
    temp = B[:]
    for j in range(n):
        if B[j] % 2 == 0:
            temp[j] //= 2
            cnt += 1
            continue

        bad.append(j)

    if cnt == n:
        chk = True

    if chk:
        B = temp
        res += 1
    else:
        for i in bad:
            B[i] -= 1
            res += 1
        bad = []
        chk = True

print(res)
```

<br>

### 💾 느낀점

거꾸로 내려오는 발상으로 바꾸니 "홀수를 깎고 절반"이라는 규칙 하나로 정리됐다.
연산 횟수를 더하는 지점이 두 군데라 세는 단위를 헷갈리지 않게 적는 게 중요했던 것 같다.
