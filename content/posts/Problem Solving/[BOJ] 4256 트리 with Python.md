---
author: ["Jxun-h"]
title: "[BOJ] 4256 트리 with Python"
date: "2026-12-15 22:03:15+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/4256" target="_blank">BOJ 4256 트리</a>

<br>

### 💡 조건

1.  이진 트리의 **프리오더(전위)** 와 **인오더(중위)** 가 주어진다.

2.  **포스트오더(후위)** 를 출력한다.

3.  테스트 케이스가 여러 개 주어진다.

4.  **트리, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
2
4
3 2 1 4
2 3 4 1
8
3 6 5 4 8 7 1 2
5 6 8 4 3 1 2 7
```

#### 실행결과 1

```py
2 4 1 3 
5 8 4 6 2 1 7 3 
```

<br>

### ⌨️ 문제 풀이

1.  전위 순회의 **첫 값이 루트**다.

2.  중위 순회에서 그 루트를 찾으면 **왼쪽과 오른쪽 서브트리**가 갈린다.

    ```py
    root_index = inorder.index(preorder[idx])
    ```

3.  후위 순회는 **왼쪽 → 오른쪽 → 루트** 순서이므로,
    두 서브트리를 먼저 처리한 뒤 루트를 출력한다.

    ```py
    solve(s, root_index - 1)
    solve(root_index + 1, e)
    print(inorder[root_index], end=' ')
    ```

4.  전위 순회의 인덱스를 전역으로 하나 두고 **왼쪽부터 차례로 소비**한다.

5.  2263(트리의 순회)과 짝이 되는 문제로, 주어지는 순회와 구하는 순회만 바뀐다.

6.  `index` 로 매번 찾으면 느려지므로, 값의 위치를 미리 표로 만들어 두면 좋다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


def solve(s, e):
    global idx

    if s == e:
        print(inorder[s], end=' ')
        idx += 1
        return

    elif s > e:
        return

    root_index = inorder.index(preorder[idx])

    idx += 1
    solve(s, root_index - 1)

    solve(root_index + 1, e)
    print(inorder[root_index], end=' ')


for _ in range(int(stdin.readline())):
    n = int(stdin.readline())
    preorder = list(map(int, stdin.readline().split()))
    inorder = list(map(int, stdin.readline().split()))
    visited = set()

    idx = 0
    solve(0, n - 1)
    print()
```

<br>

### 💾 느낀점

2263을 풀어 둔 덕분에 "루트를 찾고 양쪽으로 쪼갠다"는 틀을 그대로 가져올 수 있었다.
출력 시점만 바꾸면 전위가 후위가 된다는 점이 순회 세 가지의 관계를 잘 보여 준다.
