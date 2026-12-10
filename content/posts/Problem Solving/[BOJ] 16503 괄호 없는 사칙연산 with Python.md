---
author: ["Jxun-h"]
title: "[BOJ] 16503 괄호 없는 사칙연산 with Python"
date: "2026-12-10 09:40:25+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/16503" target="_blank">BOJ 16503 괄호 없는 사칙연산</a>

<br>

### 💡 조건

1.  `수 연산자 수 연산자 수` 형태의 식이 주어진다. 연산자는 `+`, `-`, `*`, `/` 다.

2.  네 연산자의 **우선순위가 모두 같다고** 할 때, 괄호 없이 계산 순서만 달리한 결과를 구한다.

3.  가능한 결과 중 **최솟값과 최댓값**을 한 줄에 하나씩 출력한다.

4.  **구현, 수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2 + 3 * 4
```

#### 실행결과 1

```py
14
20
```

#### 예제 2

```py
6 / 2 * 3
```

#### 실행결과 2

```py
1
9
```

#### 예제 3

```py
5 + 10 + 10
```

#### 실행결과 3

```py
25
25
```

#### 예제 4

```py
7 / 3 - 9
```

#### 실행결과 4

```py
-7
-1
```

<br>

### ⌨️ 문제 풀이

1.  수가 셋이므로 계산 순서는 **왼쪽부터와 오른쪽부터** 두 가지뿐이다. 두 값을 모두 구해 비교하면 된다.

2.  문제는 **나눗셈의 방향**이다. 음수가 섞이면 파이썬의 `//` 는 0이 아니라 아래쪽으로 내림한다.

3.  그래서 나눗셈만 따로 처리했다. 부호가 다르면 **절댓값으로 나눈 뒤 음수를 붙인다.**

    ```py
    if (int(k1) < 0 and int(k2) > 0) or (int(k1) > 0 and int(k2) < 0):
        r1 = abs(int(k1)) // abs(int(k2)) * -1
    else:
        r1 = int(k1) // int(k2)
    ```

4.  이렇게 하면 0 방향으로 버리는 나눗셈이 되어 다른 언어의 정수 나눗셈과 같아진다.

5.  나머지 연산자는 `eval` 로 그대로 계산했다.

6.  두 계산 순서를 각각 함수로 두고, 결과의 최솟값과 최댓값을 차례로 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def sol1(k1, o1, k2, o2, k3):
    if o1 == '/':
        if (int(k1) < 0 and int(k2) > 0) or (int(k1) > 0 and int(k2) < 0):
            r1 = abs(int(k1)) // abs(int(k2)) * -1
        else:
            r1 = int(k1) // int(k2)
    else:
        r1 = eval(k1 + o1 + k2)

    if o2 == '/':
        if (r1 < 0 and int(k3) > 0) or (r1 > 0 and int(k3) < 0):
            r2 = abs(r1) // abs(int(k3)) * -1
        else:
            r2 = r1 // int(k3)
    else:
        r2 = eval(str(r1) + o2 + k3)

    return r2


def sol2(k1, o1, k2, o2, k3):
    if o2 == '/':
        if (int(k2) < 0 and int(k3) > 0) or (int(k2) > 0 and int(k3) < 0):
            r1 = abs(int(k2)) // abs(int(k3)) * -1
        else:
            r1 = int(k2) // int(k3)
    else:
        r1 = eval(k2 + o2 + k3)

    if o1 == '/':
        if (r1 < 0 and int(k1) > 0) or (r1 > 0 and int(k1) < 0):
            r2 = abs(int(k1)) // abs(r1)  * -1
        else:
            r2 = int(k1) // r1
    else:
        r2 = eval(k1 + o1 + str(r1))

    return r2


k1, o1, k2, o2, k3 = list(stdin.readline().rstrip().split())
a = sol1(k1, o1, k2, o2, k3)
b = sol2(k1, o1, k2, o2, k3)

print(min([a, b]))
print(max([a, b]))
```

<br>

### 💾 느낀점

계산 순서가 두 가지뿐이라 쉬워 보였는데, 음수 나눗셈의 방향 때문에 코드가 길어졌다.
언어마다 정수 나눗셈이 다르게 동작한다는 점을 실제로 마주친 문제였다.
