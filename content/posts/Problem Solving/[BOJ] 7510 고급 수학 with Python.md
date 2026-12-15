---
author: ["Jxun-h"]
title: "[BOJ] 7510 고급 수학 with Python"
date: "2026-12-15 20:54:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "기하학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/7510" target="_blank">BOJ 7510 고급 수학</a>

<br>

### 💡 조건

1.  삼각형 세 변의 길이가 주어진다.

2.  **직각삼각형인지** 판정해 `yes` 또는 `no` 를 출력한다.

3.  출력에 `Scenario #i:` 와 빈 줄이 들어간다.

4.  **수학, 기하 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
36 77 85
40 55 69
```

#### 실행결과 1

```py
Scenario #1:
yes

Scenario #2:
no
```

<br>

### ⌨️ 문제 풀이

1.  어느 변이 빗변인지 모르므로 **세 경우를 모두** 확인한다.

    ```py
    elif (a ** 2) == ((b ** 2) + (c ** 2)):
        print('yes')
    ```

2.  정렬해 두고 가장 긴 변만 빗변으로 보면 조건이 하나로 줄어든다.
    4153(직각삼각형)에서 쓴 방법이다.

3.  제곱한 상태로 비교하므로 오차가 없다.

4.  제출한 코드에는 `a == b == c == 1` 을 따로 걸러 내는 가지가 있는데,
    그 경우도 아래 조건들에서 `no` 가 나오므로 **없어도 결과는 같다.**

5.  출력 형식에 빈 줄이 포함되므로 마지막에 `print()` 를 넣었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())

for step in range(n):
    a, b, c = map(int, stdin.readline().rstrip().split())
    print('Scenario #{}:'.format(step + 1))

    if a == b == c == 1:
        print('no')

    elif (a ** 2) == ((b ** 2) + (c ** 2)):
        print('yes')

    elif (b ** 2) == ((c ** 2) + (a ** 2)):
            print('yes')

    elif (c ** 2) == ((b ** 2) + (a ** 2)):
        print('yes')

    else:
        print('no')

    print()
```

<br>

### 💾 느낀점

세 경우를 모두 적는 대신 정렬 한 번이면 된다는 걸 앞선 문제에서 배웠는데, 여기서는 그대로 적었다.
없어도 되는 분기가 하나 남아 있는 것도 보여서, 같은 유형을 반복해 풀면 코드가 정리되는 과정이 보인다.
