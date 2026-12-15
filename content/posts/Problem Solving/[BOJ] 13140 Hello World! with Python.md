---
author: ["Jxun-h"]
title: "[BOJ] 13140 Hello World! with Python"
date: "2026-12-15 19:21:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "수학", "브루트포스", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13140" target="_blank">BOJ 13140 Hello World!</a>

<br>

### 💡 조건

1.  **hello + world = N** 이 되도록 서로 다른 한 자리 숫자 d, e, h, l, o, r, w를 찾는다.

2.  **h와 w는 0이 될 수 없다.**

3.  찾으면 덧셈식 모양으로 출력하고, 없으면 `No Answer` 를 출력한다.

4.  답이 여럿이면 아무거나 출력해도 된다.

5.  **수학, 브루트포스 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
66971
```

#### 실행결과 1

```py
  12334
+ 54637
-------
  66971
```

#### 예제 2

```py
199991
```

#### 실행결과 2

```py
No Answer
```

<br>

### ⌨️ 문제 풀이

1.  글자가 **7종류**뿐이므로 0~9에서 7개를 고르는 **순열**을 모두 확인하면 된다.

    ```py
    for x in permutations(range(10), 7):
        h, e, l, o, w, r, d = x
    ```

2.  순열을 쓰면 "서로 다른 숫자"라는 조건이 자동으로 지켜진다.

3.  맨 앞자리가 0이 될 수 없으므로 h나 w가 0인 경우는 건너뛴다.

4.  글자를 숫자로 조립해 두 수를 만들고 합이 N이면 출력한다.
    `hello` 는 l이 두 번 들어가므로 자릿값을 각각 곱해 더한다.

    ```py
    res1 = (h * 10000 + e * 1000 + l * 100 + l * 10 + o)
    ```

5.  출력 형식에서 **합이 여섯 자리가 되면 앞 공백이 하나 줄어든다.**
    자리를 맞추기 위해 길이에 따라 공백 수를 다르게 찍었다.

6.  경우의 수가 10×9×8×...×4 로 60만 정도라 전부 확인해도 된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from itertools import permutations


n = int(stdin.readline())


for x in permutations(range(10), 7):

    h, e, l, o, w, r, d = x
    if h == 0 or w == 0:
        continue

    res1 = (h * 10000 + e * 1000 + l * 100 + l * 10 + o)
    res2 = (w * 10000 + o * 1000 + r * 100 + l * 10 + d)

    if (res1 + res2) == n:
        print("  %d" % res1)
        print("+ %d" % res2)
        print("-------")
        if res1 + res2 >= 100000:
            print(" %d" % (res1 + res2))
        else:
            print("  %d" % (res1 + res2))
        exit()

print('No Answer')
```

<br>

### 💾 느낀점

복면산은 조건을 어떻게 줄이느냐가 관건인데, 글자가 7개뿐이라 순열을 그대로 돌릴 수 있었다.
출력 자리를 맞추는 부분이 오히려 더 손이 갔고, 예제 그림과 눈으로 맞춰 가며 공백을 세었다.
