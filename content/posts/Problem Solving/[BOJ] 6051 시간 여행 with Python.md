---
author: ["Jxun-h"]
title: "[BOJ] 6051 시간 여행 with Python"
date: "2026-12-18 11:46:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "연결 리스트", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6051" target="_blank">BOJ 6051 시간 여행</a>

<br>

### 💡 조건

1.  **N개** (1 ≤ N ≤ 80,000)의 쿼리가 주어진다. (`a K`: 문제 K 추가, `s`: 가장 최근 문제 삭제, `t K`: K번째 쿼리 직전 상태로 복원)

2.  각 쿼리를 처리한 뒤 목록에서 **가장 최근에 푼 문제 번호**를 출력하고, 목록이 비어 있으면 `-1` 을 출력한다.

3.  **스택, 연결 리스트 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
12
a 5
a 3
a 7
s
t 2
a 2
t 4
a 4
s
t 7
s
s
```

#### 실행결과 1

```py
5
3
7
3
5
2
7
4
7
2
5
-1
```

<br>

### ⌨️ 문제 풀이

1.  매 시점의 목록을 통째로 복사하면 시간과 메모리가 초과되므로, 이전 노드를 가리키는 `pre` 포인터를 가진 `Node` 로 **영속 스택(트리 형태 연결 리스트)** 을 구성한다.

2.  `node_list[i]` 는 `i` 번째 쿼리 직후의 스택 최상단 노드를 가리키며, 빈 상태를 나타내는 더미 노드 `node_list[0] = Node(-1)` 로 시작한다.

3.  각 쿼리는 `O(1)` 에 처리된다.  
    - `a K`: 새 `Node(k)` 를 만들고 `node.pre = node_list[i - 1]` 로 연결한 뒤 `node_list[i] = node` 로 저장한다.  
    - `t K`: `K` 번째 쿼리 직전 상태는 `node_list[k - 1]` 이므로 그대로 `node_list[i]` 에 참조를 복사한다.  
    - `s`: 직전 노드의 `pre` 가 있으면 한 칸 뒤로 이동하고, 더미 노드(`pre is None`)면 그대로 유지한다.

    ```py
    elif command == 't':
        k = int(input_data[1])
        node = node_list[k - 1]
        node_list[i] = node
        print(node.data)
    ```

4.  매 쿼리마다 현재 `node.data` 를 출력하면 빈 목록일 때도 더미 노드의 `-1` 이 자연스럽게 출력된다.

<br>

### 🖥 소스 코드

```py
from sys import stdin


class Node:
    def __init__(self, data):
        self.data = data
        self.pre = None


n = int(stdin.readline())
node_list = [None] * (n + 1)

node_list[0] = Node(-1)

for i in range(1, n + 1):
    input_data = stdin.readline().split()
    command = input_data[0]

    if command == 'a':
        k = int(input_data[1])
        node = Node(k)
        node.pre = node_list[i - 1]
        node_list[i] = node
        print(k)

    elif command == 't':
        k = int(input_data[1])
        node = node_list[k - 1]
        node_list[i] = node
        print(node.data)

    elif command == 's':
        if node_list[i - 1].pre is not None:
            node = node_list[i - 1].pre
        else:
            node = node_list[i - 1] 
        node_list[i] = node
        print(node.data)
```

<br>

### 💾 느낀점

과거 시점으로 되돌아가도 기존 노드를 수정하지 않고 포인터만 공유하는 영속 스택 구조 덕분에 모든 쿼리가 O(1)에 끝났다.
0번 시점에 `Node(-1)` 더미를 두니 빈 스택 예외 처리까지 깔끔하게 통합됐다.
