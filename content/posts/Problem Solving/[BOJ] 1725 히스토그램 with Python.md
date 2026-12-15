---
author: ["Jxun-h"]
title: "[BOJ] 1725 히스토그램 with Python"
date: "2026-12-15 21:23:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1725" target="_blank">BOJ 1725 히스토그램</a>

<br>

### 💡 조건

1.  히스토그램의 각 칸 높이가 주어진다.

2.  히스토그램 안에 들어가는 **가장 넓은 직사각형의 넓이**를 출력한다.

3.  직사각형의 밑변은 아랫변에 평행하다.

4.  **스택, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
2
1
4
5
1
3
3
```

#### 실행결과 1

```py
8
```

<br>

### ⌨️ 문제 풀이

1.  어떤 막대를 **높이로 삼는 직사각형**은, 그 막대보다 낮은 막대를 만날 때까지 양옆으로 넓어진다.

2.  **스택**에 (시작 위치, 높이)를 쌓아 두고, 더 낮은 막대를 만나면 꺼내면서 넓이를 계산한다.

    ```py
    while stack and stack[-1][1] > graph[i]:
        cursor, height = stack.pop()
        result = max(result, height * (i - cursor))
    ```

3.  꺼낼 때의 **시작 위치부터 현재 위치까지**가 그 높이로 뻗을 수 있는 구간이다.

4.  꺼낸 뒤에는 가장 왼쪽 시작 위치를 이어받아 새 막대를 넣는다.
    그래야 같은 높이로 더 넓게 뻗을 수 있는 경우를 놓치지 않는다.

5.  마지막에 남은 막대를 모두 처리하려고 **높이 0인 막대**를 끝에 붙여 두었다.

    ```py
    graph.append(0)
    ```

6.  스택에 각 막대가 한 번씩만 들어갔다 나오므로 전체를 한 번 훑는 것으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
graph = []
result = 0
cursor = 0
a = 0

for _ in range(n):
    graph.append(int(stdin.readline()))
    
graph.append(0)
stack = [(0, graph[0])]

for i in range(1, n + 1):
    cursor = i
    while stack and stack[-1][1] > graph[i]:
        cursor, height = stack.pop()

        # (i - cursor) = 가로 길이
        # height = 높이
        result = max(result, height * (i - cursor))
    stack.append((cursor, graph[i]))

print(result)
```

<br>

### 💾 느낀점

막대마다 "어디까지 뻗을 수 있는지"를 스택으로 관리하는 구조가 처음에는 잘 그려지지 않았다.
끝에 높이 0을 붙여 남은 것을 모두 비우는 요령까지 알고 나니, 한 번 훑는 것으로 끝나는 이유가 분명해졌다.
