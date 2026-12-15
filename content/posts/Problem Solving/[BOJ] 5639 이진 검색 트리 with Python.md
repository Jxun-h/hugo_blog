---
author: ["Jxun-h"]
title: "[BOJ] 5639 이진 검색 트리 with Python"
date: "2026-12-15 22:10:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "트리", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/5639" target="_blank">BOJ 5639 이진 검색 트리</a>

<br>

### 💡 조건

1.  **이진 검색 트리**의 전위 순회 결과가 주어진다.

2.  **후위 순회** 결과를 출력한다.

3.  입력은 파일 끝까지 한 줄에 하나씩 주어진다.

4.  **트리, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
50
30
24
5
28
45
98
52
60
```

#### 실행결과 1

```py
5
28
24
45
30
60
52
98
50
```

<br>

### ⌨️ 문제 풀이

1.  전위 순회의 **첫 값이 루트**다.

2.  이진 검색 트리이므로 **루트보다 작은 값들이 왼쪽**, **큰 값들이 오른쪽**이다.
    전위 순회에서는 그 두 묶음이 연달아 나온다.

3.  그래서 **루트보다 처음으로 큰 값이 나오는 위치**가 오른쪽 서브트리의 시작이다.

    ```py
    for i in range(start + 1, end + 1):
        if nodes[start] < nodes[i]:
            div = i
            break
    ```

4.  양쪽을 재귀로 처리한 뒤 **루트를 마지막에 출력**하면 후위 순회가 된다.

5.  경계를 찾는 데 선형 탐색을 쓰면 한쪽으로 치우친 트리에서 느려진다.
    이분 탐색으로 찾으면 더 빠르다.

6.  입력 끝을 알리는 표시가 없어 빈 줄이 올 때까지 읽는다.

<br>

### 🖥 소스 코드

```py
from sys import stdin, setrecursionlimit
setrecursionlimit(10 ** 6)


def solve(start, end):
    if start > end:
        return

    div = end + 1
    for i in range(start + 1, end + 1):
        if nodes[start] < nodes[i]:
            div = i
            break

    solve(start + 1, div - 1)
    solve(div, end)
    print(nodes[start])


nodes = []

while 1:
    node = stdin.readline().rstrip()
    if not node:
        break
    else:
        nodes.append(int(node))

solve(0, len(nodes) - 1)
```

<br>

### 💾 느낀점

이진 검색 트리라는 조건이 "작은 값 묶음과 큰 값 묶음이 나뉜다"는 뜻이라는 점이 핵심이었다.
2263이나 4256과 달리 중위 순회를 주지 않아도 되는 이유가 바로 그 성질이다.
