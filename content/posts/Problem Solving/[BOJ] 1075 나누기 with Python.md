---
author: ["Jxun-h"]
title: "[BOJ] 1075 나누기 with Python"
date: "2026-12-15 19:05:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1075" target="_blank">BOJ 1075 나누기</a>

<br>

### 💡 조건

1.  정수 N의 **뒤 두 자리를 바꿔** F로 나누어떨어지게 만든다.

2.  가능한 것이 여럿이면 **뒤 두 자리가 가장 작은 것**을 고른다.

3.  바꾼 뒤 두 자리를 출력한다. 한 자리면 앞에 0을 붙인다.

4.  N은 100 이상 20억 이하, F는 100 이하다.

5.  **수학 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
1000
3
```

#### 실행결과 1

```py
02
```

#### 예제 2

```py
2000000000
100
```

#### 실행결과 2

```py
00
```

#### 예제 3

```py
23442
75
```

#### 실행결과 3

```py
00
```

#### 예제 4

```py
428392
17
```

#### 실행결과 4

```py
15
```

<br>

### ⌨️ 문제 풀이

1.  뒤 두 자리를 00부터 99까지 바꿔 보는 문제다.
    앞부분은 그대로이므로 **N의 뒤 두 자리를 00으로 만든 값**에서 시작한다.

    ```py
    s = n // 100
    tmp = str(s) + '00'
    ```

2.  그 값 이상이면서 F로 나누어떨어지는 가장 작은 수를 찾는다.
    제출한 코드는 몫으로 한 번 맞춘 뒤 F씩 더해 가며 찾는다.

    ```py
    num = (int(tmp) // f) * f
    while 1:
        if int(tmp) <= num:
            print(str(num)[-2:])
            break
        num += f
    ```

3.  찾은 수의 **뒤 두 자리만** 잘라 출력한다.
    문자열 슬라이싱을 쓰면 앞의 0이 자동으로 살아 있어 두 자리로 나온다.

4.  00부터 99까지 100번만 확인하면 되므로, `for` 로 두 자리를 직접 돌려도 된다.

5.  N과 F가 같은 경우를 따로 처리했는데, 일반 경로로도 같은 답이 나온다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline().rstrip())
f = int(stdin.readline().rstrip())

if n == f:
    print(str(n)[-2:])
else:
    s = n // 100
    t = '00'

    tmp = str(s) + str(t)
    num = (int(tmp) // f) * f
    while 1:
        if int(tmp) <= num:
            print(str(num)[-2:])
            break
        else:
            num += f
```

<br>

### 💾 느낀점

"뒤 두 자리만 바꾼다"는 조건을 "앞부분을 고정한다"로 바꿔 읽으니 범위가 100가지로 줄었다.
출력에서 앞의 0을 살려야 하는 조건은 문자열로 자르면 저절로 해결됐다.
