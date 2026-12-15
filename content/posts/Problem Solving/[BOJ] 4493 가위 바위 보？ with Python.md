---
author: ["Jxun-h"]
title: "[BOJ] 4493 가위 바위 보？ with Python"
date: "2026-12-15 18:18:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4493" target="_blank">BOJ 4493 가위 바위 보?</a>

<br>

### 💡 조건

1.  가위바위보를 n번 하고, 매번 두 사람이 낸 것이 **R(바위)·P(보)·S(가위)** 로 주어진다.

2.  바위는 가위를, 가위는 보를, 보는 바위를 이긴다.

3.  더 많이 이긴 사람을 **Player 1** 또는 **Player 2** 로 출력하고, 같으면 **TIE** 를 출력한다.

4.  테스트 케이스가 여러 개 주어진다.

5.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
2
R P
S R
3
P P
R S
S R
1
P R
```

#### 실행결과 1

```py
Player 2
TIE
Player 1
```

<br>

### ⌨️ 문제 풀이

1.  같은 것을 내면 비긴 것이라 아무 일도 하지 않는다.

2.  나머지는 **이기는 조합 세 가지**를 그대로 적어 판정했다.

    ```py
    elif (p == 'R' and pp == 'S') or (p == 'S' and pp == 'P') or (p == 'P' and pp == 'R'):
        p1.append(1)
    ```

3.  이긴 횟수는 리스트에 1을 쌓아 두고 마지막에 `sum` 으로 셌다.
    단순히 변수에 1씩 더해도 같다.

4.  두 사람의 승수를 비교해 결과를 출력한다. 같으면 TIE다.

5.  조합을 일일이 적는 대신 `(p, pp)` 쌍을 딕셔너리나 집합에 담아 비교하는 방법도 있다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

t = int(stdin.readline().rstrip())

for step in range(t):
    n = int(stdin.readline().rstrip())

    p1, p2= [0], [0]

    for i in range(n):
        p, pp = stdin.readline().rstrip().split()

        if p == pp:
            pass

        elif (p == 'R' and pp == 'P') or (p == 'S' and pp == 'R') or (p == 'P' and pp == 'S'):
            p2.append(1)

        elif (p == 'R' and pp == 'S') or (p == 'S' and pp == 'P') or (p == 'P' and pp == 'R'):
            p1.append(1)

    if sum(p1) > sum(p2):
        print('Player 1')

    elif sum(p1) < sum(p2):
        print('Player 2')

    else:
        print('TIE')
```

<br>

### 💾 느낀점

이기는 조합이 세 개뿐이라 조건을 그대로 늘어놓는 쪽이 오히려 확인하기 쉬웠다.
승수를 리스트에 담아 센 부분은 변수 하나로 충분해서, 지금이라면 그렇게 썼을 것 같다.
