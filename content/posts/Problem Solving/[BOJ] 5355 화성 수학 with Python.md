---
author: ["Jxun-h"]
title: "[BOJ] 5355 화성 수학 with Python"
date: "2026-12-15 18:28:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "문자열", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5355" target="_blank">BOJ 5355 화성 수학</a>

<br>

### 💡 조건

1.  식은 **맨 앞의 수 하나와 그 뒤의 연산자들**로 이루어진다.

2.  `@` 는 3을 곱하고, `%` 는 5를 더하며, `#` 은 7을 뺀다.

3.  계산 결과를 **소수점 둘째 자리까지** 출력한다.

4.  수는 0 이상 100 이하이고 소수 첫째 자리까지 주어지며, 연산자는 최대 3개다.

5.  **구현, 문자열 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3 @ %
10.4 # % @
8 #
```

#### 실행결과 1

```py
14.00
25.20
1.00
```

<br>

### ⌨️ 문제 풀이

1.  연산자가 **앞에서부터 차례대로** 적용되므로, 읽는 순서대로 계산하면 된다.

2.  수는 소수일 수 있으므로 `float` 으로 받는다.

    ```py
    n = float(data[0])
    ```

3.  나머지 토큰을 돌면서 기호마다 정해진 연산을 적용한다.

    ```py
    if i == '@':
        n *= 3
    elif i == '#':
        n -= 7
    elif i == '%':
        n += 5
    ```

4.  우선순위를 따지는 문제가 아니라 **쓰인 순서가 곧 계산 순서**다.

5.  출력은 `'%.2f'` 로 소수점 둘째 자리까지 맞췄다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
for _ in range(int(stdin.readline())):
    data = list(stdin.readline().split())
    n = float(data[0])
    for i in data[1:]:
        if i == '@':
            n *= 3
        elif i == '#':
            n -= 7
        elif i == '%':
            n += 5
    print('%.2f' % n)
```

<br>

### 💾 느낀점

연산자 우선순위를 생각할 필요가 없어서, 문자열을 왼쪽부터 훑는 것이 그대로 풀이가 됐다.
기호와 연산을 딕셔너리로 묶어 두면 조건문 없이 쓸 수 있겠다는 생각이 들었다.
