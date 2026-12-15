---
author: ["Jxun-h"]
title: "[BOJ] 1717 집합의 표현 with Python"
date: "2026-12-15 21:23:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "분리 집합", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1717" target="_blank">BOJ 1717 집합의 표현</a>

<br>

### 💡 조건

1.  처음에 **{0}, {1}, ..., {n}** 집합이 있다.

2.  **합집합 연산(0 a b)** 과 **같은 집합인지 확인(1 a b)** 을 수행한다.

3.  확인 연산마다 `YES` 또는 `NO` 를 출력한다.

4.  **분리 집합 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 8
0 1 3
1 1 7
0 7 6
1 7 1
0 3 7
0 4 2
0 1 1
1 1 1
```

#### 실행결과 1

```py
NO
NO
YES
```

<br>

### ⌨️ 문제 풀이

1.  **유니온 파인드**(분리 집합)의 기본 문제다.

2.  각 원소의 **대표(부모)** 를 배열로 들고, 합칠 때는 한쪽 대표를 다른 쪽에 붙인다.

    ```py
    def union_parent(parent, a, b):
        a = find_parent(parent, a)
        b = find_parent(parent, b)
        if a > b:
            parent[a] = b
        else:
            parent[b] = a
    ```

3.  확인은 **두 원소의 대표가 같은지** 보면 된다.

4.  대표를 찾을 때 **경로 압축**을 하면 다음 탐색이 빨라진다.

    ```py
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])
    ```

5.  재귀로 구현해 깊이가 깊어질 수 있어 재귀 한도를 올려 두었다.
    반복문으로 바꾸면 그 설정이 필요 없다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)


def find_parent(parent, x):
    if parent[x] != x:
        parent[x] = find_parent(parent, parent[x])

    return parent[x]


def union_parent(parent, a, b):
    a = find_parent(parent, a)
    b = find_parent(parent, b)

    if a > b:
        parent[a] = b
    else:
        parent[b] = a


n, m = map(int, stdin.readline().split())
parent = [i for i in range(n + 1)]

for _ in range(m):
    k, a, b = map(int, stdin.readline().split())

    if k == 0:
        union_parent(parent, a, b)
    else:
        if find_parent(parent, a) != find_parent(parent, b):
            print('NO')
        else:
            print('YES')
```

<br>

### 💾 느낀점

유니온 파인드를 그대로 묻는 문제라, 경로 압축이 왜 필요한지 확인하기에 좋았다.
재귀 깊이를 올려 두는 처리가 들어간 걸 보면 한 번 걸렸던 흔적이 남아 있다.
