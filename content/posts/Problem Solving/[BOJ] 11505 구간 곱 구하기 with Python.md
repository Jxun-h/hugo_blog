---
author: ["Jxun-h"]
title: "[BOJ] 11505 구간 곱 구하기 with Python"
date: "2026-12-15 22:17:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11505" target="_blank">BOJ 11505 구간 곱 구하기</a>

<br>

### 💡 조건

1.  수가 자주 바뀌는 중에 **구간의 곱**을 묻는다.

2.  곱을 **1,000,000,007로 나눈 나머지**로 출력한다.

3.  N은 1,000,000 이하다.

4.  **세그먼트 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5 2 2
1
2
3
4
5
1 3 6
2 2 5
1 5 2
2 3 5
```

#### 실행결과 1

```py
240
48
```

#### 예제 2

```py
5 2 2
1
2
3
4
5
1 3 0
2 2 5
1 3 6
2 2 5
```

#### 실행결과 2

```py
0
240
```

<br>

### ⌨️ 문제 풀이

1.  2042(구간 합)와 같은 구조인데 **연산이 곱셈**이다.

2.  부모는 두 자식의 **곱**으로 채우고, 나머지를 취해 값이 커지지 않게 한다.

    ```py
    tree[i] = (tree[i * 2] * tree[i * 2 + 1]) % 1000000007
    ```

3.  곱셈의 항등원은 1이므로 **트리를 1로 초기화**한다. 합일 때의 0에 해당한다.

4.  값을 바꿀 때는 해당 리프에서 루트까지 올라가며 다시 곱한다.

5.  **0이 섞여 있을 수 있다.** 나눗셈으로 되돌릴 수 없으므로 반드시 다시 곱해 올라가야 한다.

6.  나머지 연산은 곱셈과 순서를 바꿔도 되므로 중간에 취해도 결과가 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().split())

tree = [1 for _ in range(n * 4)]

x = 1
while x < n:
    x *= 2

for i in range(n):
    tree[i + x] = int(stdin.readline())

for i in range(x - 1, 0, -1):
    tree[i] = (tree[i * 2] * tree[i * 2 + 1]) % 1000000007


def change(l, c):
    l += x
    tree[l] = c
    l //= 2

    while l > 0:
        tree[l] = (tree[l * 2] * tree[l * 2 + 1]) % 1000000007
        l //= 2


def mul(l, r):
    l += x
    r += x
    res = 1

    while l <= r:
        if l % 2 == 1:
            res *= tree[l]
            res %= 1000000007

        if r % 2 == 0:
            res *= tree[r]
            res %= 1000000007

        l = (l + 1) // 2
        r = (r - 1) // 2

    return res


for _ in range(m + k):
    a, b, c = map(int, stdin.readline().split())
    if a == 1:
        change(b - 1, c)
    else:
        print(mul(b - 1, c - 1))
```

<br>

### 💾 느낀점

합에서 곱으로 바뀌면 항등원과 초기값이 달라진다는 점이 이 문제에서 가장 중요한 차이였다.
0이 있으면 나눗셈으로 복원할 수 없다는 것도, 왜 트리를 다시 올라가야 하는지의 이유가 된다.
