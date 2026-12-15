---
author: ["Jxun-h"]
title: "[BOJ] 2975 Transactions with Python"
date: "2026-12-15 18:05:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2975" target="_blank">BOJ 2975 Transactions</a>

<br>

### 💡 조건

1.  거래가 여러 줄 주어진다. 각 줄은 **잔액, W 또는 D, 금액** 으로 이루어진다.

2.  **W는 출금, D는 입금**이다. 거래 후의 잔액을 한 줄에 하나씩 출력한다.

3.  출금 후 잔액이 **-200보다 작아지면** 거래를 막고 `Not allowed` 를 출력한다.

4.  `0 W 0` 이 나오면 입력이 끝난다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
10000 W 10
-200 D 300
50 W 300
0 W 0
```

#### 실행결과 1

```py
9990
100
Not allowed
```

<br>

### ⌨️ 문제 풀이

1.  입력이 몇 줄인지 알려 주지 않고 **끝을 알리는 줄**이 따로 있다.
    그래서 무한 반복으로 읽다가 그 줄을 만나면 멈춘다.

    ```py
    if a == '0' and b == 'W' and c == '0':
        break
    ```

2.  종료 조건을 **문자열 그대로** 비교했다. 숫자로 바꾼 뒤 비교해도 된다.

3.  출금이면 빼고, 그 결과가 -200보다 작으면 거래가 막힌다.

    ```py
    if temp < -200:
        print('Not allowed')
    ```

4.  입금이면 더해서 그대로 출력한다.

5.  거래마다 잔액이 새로 주어지므로 **앞 거래의 결과를 들고 다닐 필요가 없다.**
    줄마다 독립적으로 계산하면 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    a, b, c = map(str, stdin.readline().rstrip().split())
    if a == '0' and b == 'W' and c == '0':
        break

    if b == 'W':
        temp = int(a) - int(c)
        if temp < -200:
            print('Not allowed')
        else:
            print(temp)

    elif b == 'D':
        temp = int(a) + int(c)
        print(temp)
```

<br>

### 💾 느낀점

입력 끝을 표시하는 줄이 따로 있는 형식은 처음엔 낯설지만 종료 조건만 정확히 적으면 된다.
잔액이 줄마다 새로 주어진다는 점을 놓치면 이전 결과를 이어 가는 코드를 쓰게 되니 조건을 먼저 확인했다.
