---
author: ["Jxun-h"]
title: "[BOJ] 2042 구간 합 구하기 with Python"
date: "2026-12-15 21:45:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "세그먼트 트리", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2042" target="_blank">BOJ 2042 구간 합 구하기</a>

<br>

### 💡 조건

1.  수 N개가 주어지고, **중간에 값이 바뀌는 연산**과 **구간 합을 묻는 연산**이 섞여 들어온다.

2.  구간 합 질의마다 답을 출력한다.

3.  **세그먼트 트리 유형의 문제**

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
17
12
```

<br>

### ⌨️ 문제 풀이

1.  값이 자주 바뀌므로 누적 합으로는 안 된다. **세그먼트 트리**를 쓴다.

2.  리프에 값을 넣고 **부모는 두 자식의 합**으로 채워 올라간다.

    ```py
    for i in range(x - 1, 0, -1):
        tree[i] = tree[i * 2] + tree[i * 2 + 1]
    ```

3.  값을 바꿀 때는 **그 리프에서 루트까지** 올라가며 부모를 다시 계산한다.

    ```py
    while f > 0:
        tree[f] = tree[f * 2] + tree[f * 2 + 1]
        f //= 2
    ```

4.  구간 합은 양 끝에서 위로 올라가며 **필요한 노드만** 더한다.

5.  두 연산 모두 **로그 시간**이라 질의가 많아도 견딘다.

6.  리프 개수를 2의 거듭제곱으로 맞춰 두면 인덱스 계산이 단순해진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n, m, k = map(int, stdin.readline().split())
tree = [0 for _ in range(n * 4)]
x = 1

while x < n:
    x *= 2

for i in range(n):
    tree[x + i] = int(stdin.readline())

for i in range(x - 1, 0, -1):
    tree[i] = tree[i * 2] + tree[i * 2 + 1]


def change(f, t):
    f += x
    tree[f] = t
    f //= 2
    while f > 0:
        tree[f] = tree[f * 2] + tree[f * 2 + 1]
        f //= 2


def deohagi(l, r):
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


for _ in range(m + k):
    a, b, c = map(int, stdin.readline().split())

    if a == 1:
        change(b-1, c)

    else:
        print(deohagi(b-1, c-1))
```

<br>

### 💾 느낀점

세그먼트 트리의 가장 기본이 되는 문제라, 갱신과 질의 두 연산을 함께 정리하기 좋았다.
1306(달려라 홍준)에서는 최댓값을 올렸는데, 여기서는 합이라 같은 틀에 연산만 바뀐다.
