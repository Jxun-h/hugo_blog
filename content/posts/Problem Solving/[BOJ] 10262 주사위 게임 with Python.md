---
author: ["Jxun-h"]
title: "[BOJ] 10262 주사위 게임 with Python"
date: "2026-12-09 11:02:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10262" target="_blank">BOJ 10262 주사위 게임</a>

<br>

### 💡 조건

1.  두 사람이 각자 **주사위 두 개**를 굴려 합이 큰 쪽이 이긴다.

2.  주사위는 a부터 b까지의 숫자가 한 면에 하나씩 적힌 b-a+1 면체다.

3.  승률이 높은 쪽을 출력하고, 같으면 `Tie` 를 출력한다.

4.  1 ≤ a ≤ b ≤ 100 이고 면은 최소 4개다.

5.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1 4 1 4
1 6 1 6
```

#### 실행결과 1

```py
Emma
```

#### 예제 2

```py
1 8 1 8
1 10 2 5
```

#### 실행결과 2

```py
Tie
```

#### 예제 3

```py
2 5 2 7
1 5 2 5
```

#### 실행결과 3

```py
Gunnar
```

<br>

### ⌨️ 문제 풀이

1.  주사위 눈이 100 이하라 **두 수의 합은 200 이하**다.
    그래서 합마다 확률을 담는 배열을 두고 전부 세어 볼 수 있다.

2.  먼저 꿍의 두 주사위로 나올 수 있는 모든 조합을 돌며 **합의 확률**을 쌓는다.

    ```py
    pr[j + l] += 1 / sz
    ```

3.  그다음 그 배열을 **누적합**으로 바꾼다.
    그러면 `pr[x]` 가 "합이 x 이하일 확률"이 된다.

    ```py
    for j in range(1, len(pr)):
        pr[j] += pr[j - 1]
    ```

4.  이제 석의 조합을 돌면서, 자기 합보다 **작은 경우의 확률**을 더하면 석이 이길 확률이 나온다.

    ```py
    win += pr[j + l - 1] / sz
    tie += (pr[j + l] - pr[j + l - 1]) / sz
    ```

5.  비기는 확률은 누적합의 **차이**로 구한다.

6.  마지막에 `win * 2 + tie` 를 1과 비교한다.
    두 사람의 승률이 같으면 이 값이 정확히 1이 되기 때문이다.

7.  실수 비교라 바로 같은지 보지 않고 **아주 작은 오차 범위**를 둔다.

    ```py
    if abs(suma - 1) < 1e-9:
        print("Tie")
    ```

<br>

### 🖥 소스 코드

```py

from sys import stdin

pr = [0.0] * 210
win, tie = 0.0, 0.0

for i in range(2):
    x = list(map(int, stdin.readline().split()))

    sz = float(x[1] - x[0] + 1) * (x[3] - x[2] + 1)
    for j in range(x[0], x[1] + 1):
        for l in range(x[2], x[3] + 1):
            if i == 1:
                win += pr[j + l - 1] / sz
                tie += (pr[j + l] - pr[j + l - 1]) / sz
            else:
                pr[j + l] += 1 / sz

    if i == 0:
        for j in range(1, len(pr)):
            pr[j] += pr[j - 1]

suma = win * 2 + tie
if abs(suma - 1) < 1e-9:
    print("Tie")
else:
    print("Emma" if suma > 1 else "Gunnar")
```

<br>

### 💾 느낀점

확률을 하나하나 세는 대신 **누적합으로 바꿔 두면** "내 합보다 작을 확률"이 조회 한 번이 된다는 점이 좋았다.
실수를 그대로 `==` 로 비교하지 않고 오차 범위를 두는 것도, 확률을 다루는 문제에서는 거의 필수라고 느꼈다.
