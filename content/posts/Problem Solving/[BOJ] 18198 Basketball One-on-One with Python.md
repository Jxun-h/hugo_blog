---
author: ["Jxun-h"]
title: "[BOJ] 18198 Basketball One-on-One with Python"
date: "2026-12-09 10:42:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "문자열", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18198" target="_blank">BOJ 18198 Basketball One-on-One</a>

<br>

### 💡 조건

1.  한 번 득점할 때마다 **1점 또는 2점**을 얻는다.

2.  **먼저 11점**에 도달한 쪽이 이긴다.

3.  단, **10-10 동점**이 되면 규칙이 바뀌어 **2점 이상 앞선 쪽**이 이긴다.

4.  기록은 `A` 또는 `B` 와 `1` 또는 `2` 가 번갈아 적힌 문자열이고 200글자 이하다.

5.  **문자열, 구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
A2B1A2B2A1A2A2A2
```

#### 실행결과 1

```py
A
```

#### 예제 2

```py
A2B2A1B2A2B1A2B2A1B2A1A1B1A1A2
```

#### 실행결과 2

```py
A
```

<br>

### ⌨️ 문제 풀이

1.  기록이 두 글자씩 한 쌍이므로 **2칸씩 건너뛰며** 읽는다.

    ```py
    for i in range(0, len(data), 2):
        team, score = data[i: i + 2]
    ```

2.  글자에 따라 해당 선수의 점수에 1이나 2를 더한다.

3.  **10-10 동점**이 되면 양쪽에서 2점씩 깎아 **8-8 로 되돌린다.**
    그러면 그 뒤로는 "먼저 11점"이라는 같은 판정을 그대로 쓸 수 있다.

    ```py
    if a == b == 10:
        a -= 2
        b -= 2
        continue
    ```

4.  동점이 다시 생겨도 같은 방식으로 또 되돌린다.

5.  11점에 닿은 쪽이 있으면 그 자리에서 출력하고 끝낸다.

6.  기록은 **경기가 끝나는 순간까지만** 주어진다.
    그래서 반복이 끝났다면 그 시점에 앞선 쪽이 승자다.

    ```py
    if a < b:
        print('B')
    elif a > b:
        print('A')
    ```

<br>

### 🖥 소스 코드

```py
from sys import stdin

data = stdin.readline().rstrip()
a, b = 0, 0
for i in range(0, len(data), 2):
    team, score = data[i: i + 2]
    score = int(score)
    if team == 'A':
        a += score
    elif team == 'B':
        b += score

    if a == b == 10:
        a -= 2
        b -= 2
        continue

    if a >= 11:
        print('A')
        exit()

    elif b >= 11:
        print('B')
        exit()


if a < b:
    print('B')

elif a > b:
    print('A')
```

<br>

### 💾 느낀점

"2점 차로 이긴다"는 규칙을 따로 구현하는 대신, 동점이 될 때마다 점수를 되돌려 **같은 판정을 재사용**한 점이 이 코드의 특징이다.
기록이 경기가 끝나는 순간까지만 주어진다는 조건 덕분에 마지막 판정이 간단해졌다.
