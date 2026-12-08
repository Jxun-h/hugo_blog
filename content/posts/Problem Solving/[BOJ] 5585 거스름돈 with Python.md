---
author: ["Jxun-h"]
title: "[BOJ] 5585 거스름돈 with Python"
date: "2026-12-08 16:22:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5585" target="_blank">BOJ 5585 거스름돈</a>

<br>

### 💡 조건

1.  잔돈으로 500엔, 100엔, 50엔, 10엔, 5엔, 1엔이 충분히 있다.

2.  가게는 **언제나 거스름돈의 개수가 가장 적게** 잔돈을 준다.

3.  1000엔을 냈을 때 받는 잔돈의 개수를 출력한다.

4.  지불할 돈은 1 이상 1000 미만의 정수이다.

5.  **그리디 알고리즘 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
380
```

#### 실행결과 1

```py
4
```

#### 예제 2

```py
1
```

#### 실행결과 2

```py
15
```

<br>

### ⌨️ 문제 풀이

1.  거스름돈은 `1000 - pay` 다.

2.  동전 단위가 500, 100, 50, 10, 5, 1로 **서로 배수 관계**이기 때문에
    큰 단위부터 최대한 쓰는 그리디가 그대로 최소 개수가 된다.

3.  `coin_list` 를 큰 것부터 돌면서 `changes // coin` 을 더하고 나머지를 남긴다.

    ```py
    for coin in coin_list:
        if changes == 0:
            break
        elif coin > changes:
            continue
        else:
            coin_count += changes // coin
            changes %= coin
    ```

4.  거스름돈이 0이 되면 더 볼 것이 없으므로 `break` 한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

ipt = stdin.readline()

pay = int(ipt.rstrip())

changes = 1000 - pay

coin_list = [500, 100, 50, 10, 5, 1]
coin_count = 0


for coin in coin_list:
    if changes == 0:
        break
    elif coin > changes:
        continue
    else:
        coin_count += changes // coin
        changes %= coin

print(coin_count, end='')
```

<br>

### 💾 느낀점

동전 문제의 기본형이라 고민할 것이 거의 없었다.
배수 관계가 아니면 이 방식이 깨진다는 것만 기억해 두면 될 것 같다.
