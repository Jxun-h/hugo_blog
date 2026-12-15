---
author: ["Jxun-h"]
title: "[BOJ] 11134 쿠키애호가 with Python"
date: "2026-12-15 19:11:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11134" target="_blank">BOJ 11134 쿠키애호가</a>

<br>

### 💡 조건

1.  쿠키 **N개**를 가지고 날마다 **C개씩** 먹는다.

2.  C개보다 적게 남으면 남은 것을 전부 먹는다.

3.  **며칠 동안** 먹을 수 있는지 출력한다.

4.  N은 10억 미만이다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
6 2
10 3
```

#### 실행결과 1

```py
3
4
```

<br>

### ⌨️ 문제 풀이

1.  나누어떨어지면 몫이 곧 날수다.

2.  나머지가 있으면 **마지막 날 하루가 더** 필요하다.

    ```py
    result = n // c
    if n % c == 0:
        print(result)
    else:
        print(result + 1)
    ```

3.  올림 나눗셈이므로 `-(-n // c)` 나 `(n + c - 1) // c` 로도 한 줄에 쓸 수 있다.

4.  N이 10억이어도 나눗셈 한 번이라 크기는 상관없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

for step in range(int(stdin.readline().rstrip())):
    n, c = map(int, stdin.readline().rstrip().split())
    result = n // c
    if n % c == 0:
        print(result)
    else:
        print(result + 1)
```

<br>

### 💾 느낀점

올림 나눗셈을 조건문으로 적었는데, 식 하나로 끝낼 수 있다는 걸 알고 나면 더 짧아진다.
"남은 것을 전부 먹는다"가 곧 올림이라는 해석만 하면 되는 문제였다.
