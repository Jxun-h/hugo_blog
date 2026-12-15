---
author: ["Jxun-h"]
title: "[BOJ] 2268 수들의 합 7 with Python"
date: "2026-12-15 21:51:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2268" target="_blank">BOJ 2268 수들의 합 7</a>

<br>

### 💡 조건

1.  수 N개가 모두 0인 상태에서 시작한다.

2.  **구간 합을 묻는 연산**과 **값을 바꾸는 연산**이 섞여 들어온다.

3.  구간 합 질의마다 답을 출력한다. N과 M은 1,000,000 이하다.

4.  **세그먼트 트리 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3 5
0 1 3
1 1 2
1 2 3
0 2 3
0 1 3
```

#### 실행결과 1

```py
0
3
5
```

<br>

### ⌨️ 문제 풀이

1.  2042(구간 합 구하기)와 같은 구조다. **세그먼트 트리**로 푼다.

2.  값을 바꿀 때는 해당 리프에서 **루트까지 올라가며** 부모를 다시 계산한다.

3.  구간 합은 양 끝에서 위로 올라가며 필요한 노드만 더한다.

    ```py
    if l % 2 == 1:
        res += tree[l]
    if r % 2 == 0:
        res += tree[r]
    ```

4.  질의에서 **i > j로 주어질 수 있다.** 그때는 두 값을 바꿔서 처리해야 한다.
    이 조건을 놓치면 빈 구간으로 계산돼 0이 나온다.

5.  처음 값이 모두 0이므로 트리를 따로 채울 필요 없이 0으로 시작한다.

6.  N과 M이 100만이라 입력을 `sys.stdin` 으로 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m = map(int, stdin.readline().split())
tree = [0 for _ in range(n * 4)]
x = 1
while x < n:
    x *= 2


def change(f, t):
    f += x
    tree[f] = t
    f //= 2
    while f > 0:
        tree[f] = tree[f * 2] + tree[f * 2 + 1]
        f //= 2


def get_value(l, r):
    l += x
    r += x
    res = 0

    while l <= r:
        if l % 2 == 1:
            res += tree[l]

        if r % 2 == 0:
            res += tree[r]

        l = (l + 1) // 2
        r = (r - 1) // 2

    return res


for _ in range(m):
    a, b, c = map(int, stdin.readline().split())
    if a == 1:
        change(b - 1, c)

    else:
        if b <= c:
            print(get_value(b - 1, c - 1))
        else:
            print(get_value(c - 1, b - 1))
```

<br>

### 💾 느낀점

앞서 푼 구간 합 문제와 같은 틀이라 트리 부분은 그대로 가져왔다.
i와 j의 순서가 뒤집혀 들어올 수 있다는 조건이 이 문제에서 추가된 유일한 함정이었다.
