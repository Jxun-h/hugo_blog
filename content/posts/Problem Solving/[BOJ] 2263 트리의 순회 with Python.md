---
author: ["Jxun-h"]
title: "[BOJ] 2263 트리의 순회 with Python"
date: "2026-12-15 21:51:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/2263" target="_blank">BOJ 2263 트리의 순회</a>

<br>

### 💡 조건

1.  이진 트리의 **인오더(중위)** 와 **포스트오더(후위)** 가 주어진다.

2.  **프리오더(전위)** 를 출력한다.

3.  정점은 100,000개 이하다.

4.  **트리, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 2 3
1 3 2
```

#### 실행결과 1

```py
2 1 3 
```

<br>

### ⌨️ 문제 풀이

1.  후위 순회의 **마지막 값이 루트**다.

2.  중위 순회에서 그 루트를 찾으면 **왼쪽이 왼쪽 서브트리, 오른쪽이 오른쪽 서브트리**다.

3.  양쪽의 크기를 알면 후위 순회도 같은 비율로 쪼갤 수 있으므로, **재귀로** 내려가면 된다.

    ```py
    parents = postorder[post_e]
    print(parents, end=" ")
    left = pos[parents] - in_s
    right = in_e - pos[parents]
    ```

4.  전위 순회는 **루트를 먼저 출력**하고 왼쪽, 오른쪽 순으로 들어가면 된다.
    트리를 실제로 만들지 않아도 된다.

5.  중위 순회에서 루트의 위치를 매번 찾으면 느리므로, **값 → 위치 표**를 미리 만들어 두었다.

    ```py
    pos[inorder[i]] = i
    ```

6.  정점이 10만 개라 재귀 깊이가 깊어질 수 있어 한도를 올려 두었다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit

setrecursionlimit(10 ** 6)

n = int(stdin.readline())
inorder = list(map(int, stdin.readline().split()))
postorder = list(map(int, stdin.readline().split()))


def solve(in_s, in_e, post_s, post_e):
    if (in_s > in_e) or (post_s > post_e):
        return

    parents = postorder[post_e]
    print(parents, end=" ")

    left = pos[parents] - in_s
    right = in_e - pos[parents]

    solve(in_s, in_s + left - 1, post_s, post_s + left - 1)
    solve(in_e - right + 1, in_e, post_e - right, post_e - 1)


pos = [0 for _ in range(n + 1)]
for i in range(n):
    pos[inorder[i]] = i

solve(0, n - 1, 0, n - 1)
```

<br>

### 💾 느낀점

트리를 만들지 않고 구간만 넘겨 가며 순회를 출력하는 구조가 이 문제의 핵심이었다.
루트 위치를 미리 표로 만들어 두는 처리가 없으면 그대로 제곱이 되어 느려진다.
