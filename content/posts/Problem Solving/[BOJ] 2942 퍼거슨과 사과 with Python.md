---
author: ["Jxun-h"]
title: "[BOJ] 2942 퍼거슨과 사과 with Python"
date: "2026-12-15 20:25:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "정수론", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2942" target="_blank">BOJ 2942 퍼거슨과 사과</a>

<br>

### 💡 조건

1.  빨간 사과 **R개**, 초록 사과 **G개**를 선수들에게 **똑같이** 나눠 준다.

2.  사과가 남으면 안 된다.

3.  가능한 **(선수 수, 빨간 사과, 초록 사과)** 조합을 모두 출력한다.

4.  출력 순서는 **아무래도 상관없다.**

5.  **수학, 정수론 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 8
```

#### 실행결과 1

```py
1 4 8
4 1 2
2 2 4
```

#### 예제 2

```py
15 12
```

#### 실행결과 2

```py
1 15 12
3 5 4
```

#### 예제 3

```py
42 105
```

#### 실행결과 3

```py
1 42 105
21 2 5
3 14 35
7 6 15
```

<br>

### ⌨️ 문제 풀이

1.  선수 수 N으로 두 사과를 모두 나눠야 하므로, **N은 R과 G의 공약수**다.

2.  공약수는 **최대공약수의 약수**와 같다. 그래서 최대공약수를 먼저 구한다.

    ```py
    temp = gcd(r, g)
    ```

3.  그 약수를 **제곱근까지만 돌며 짝으로** 모은다.

    ```py
    for i in range(1, int(sqrt_temp) + 1):
        if temp % i == 0:
            l.append(i)
            if temp // i != i:
                l.append(temp // i)
    ```

4.  약수마다 `R // i` 와 `G // i` 를 함께 출력한다.

5.  짝으로 모으기 때문에 **출력 순서가 뒤섞이는데**, 문제에서 순서를 따지지 않는다고 해서 그대로 두었다.
    실행결과가 예제와 순서만 다른 이유가 이것이다.

6.  제곱수인 경우 같은 약수를 두 번 넣지 않도록 조건을 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from math import gcd, sqrt

r, g = map(int, stdin.readline().split())

l = []
temp = gcd(r, g)
sqrt_temp = sqrt(temp)

for i in range(1, int(sqrt_temp) + 1):
    if temp % i == 0:
        l.append(i)
        if temp // i == i:
            continue
        l.append(temp // i)

for i in l:
    print(i, r // i, g // i)
```

<br>

### 💾 느낀점

공약수가 최대공약수의 약수와 같다는 성질 덕분에 한 번의 약수 구하기로 끝났다.
출력 순서를 따지지 않는다는 조건을 미리 읽어 두면 정렬 한 줄을 아낄 수 있다.
