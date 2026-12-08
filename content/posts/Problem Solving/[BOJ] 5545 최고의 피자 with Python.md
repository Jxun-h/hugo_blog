---
author: ["Jxun-h"]
title: "[BOJ] 5545 최고의 피자 with Python"
date: "2026-12-08 16:20:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5545" target="_blank">BOJ 5545 최고의 피자</a>

<br>

### 💡 조건

1.  도우의 가격은 A원, 토핑의 가격은 모두 B원이다.
    토핑을 k종류 고르면 피자의 가격은 **A + B × k원**이 된다.

2.  같은 종류의 토핑을 두 개 이상 고를 수 없고, 하나도 고르지 않아도 된다.

3.  피자의 열량은 도우와 고른 토핑의 열량의 합이다.

4.  **1원당 열량이 가장 높은** 피자의 1원당 열량을 출력한다. 소수점 이하는 버린다.

5.  N은 100 이하, A와 B는 1000 이하, 도우와 토핑의 열량은 10,000 이하이다.

6.  **그리디 알고리즘, 정렬 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
12 2
200
50
300
100
```

#### 실행결과 1

```py
37
```

#### 예제 2

```py
4
20 3
900
300
100
400
1300
```

#### 실행결과 2

```py
100
```

<br>

### ⌨️ 문제 풀이

1.  토핑을 k개 올리기로 했다면 **열량이 큰 토핑부터** 고르는 것이 무조건 이득이다.
    가격은 몇 번째 토핑이든 똑같이 B원이기 때문이다. 그래서 `d` 를 내림차순으로 정렬한다.

2.  `answer` 는 토핑을 하나도 올리지 않은 상태인 `kal_d // a` 에서 시작한다.

3.  토핑을 하나씩 늘려 가며 그때의 열량과 가격으로 1원당 열량을 계산한다.

    ```py
    for i in range(1, len(d) + 1):
        cal = kal_d + sum(d[0:i])
        price = a + b * i

        if cal / price > answer:
            answer = cal / price
        else:
            break
    ```

4.  더 나아지지 않는 순간 **`break`** 한다.
    큰 토핑부터 넣고 있기 때문에 한 번 꺾이면 그 뒤로는 나빠지기만 한다.

5.  마지막에 `int()` 로 소수점 이하를 버려서 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
a, b = map(int, stdin.readline().split())
kal_d = int(stdin.readline())

d = []
for _ in range(n):
    d.append(int(stdin.readline()))

d.sort(reverse=True)
answer = kal_d // a
cnt = 0

for i in range(1, len(d) + 1):
    cal = kal_d + sum(d[0:i])
    price = a + b * i

    if cal / price > answer:
        answer = cal / price
    else:
        break

print(int(answer))
```

<br>

### 💾 느낀점

토핑을 넣을수록 좋아지다가 어느 순간부터 나빠지는 모양이라, 꺾이는 지점만 찾으면 되는 문제였다.
"큰 것부터 넣는다"가 정렬로, "꺾이면 멈춘다"가 `break` 로 그대로 옮겨져서 코드가 짧았다.
