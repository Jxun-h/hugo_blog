---
author: ["Jxun-h"]
title: "[BOJ] 10845 큐 with Python"
date: "2026-12-15 22:10:35+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "큐", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10845" target="_blank">BOJ 10845 큐</a>

<br>

### 💡 조건

1.  정수를 저장하는 **큐**를 구현한다.

2.  `push`, `pop`, `size`, `empty`, `front`, `back` 여섯 가지 명령을 처리한다.

3.  큐가 비어 있을 때 꺼내거나 들여다보면 **-1** 을 출력한다.

4.  **큐, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
push 1
push 2
front
back
size
empty
pop
pop
pop
size
empty
pop
push 3
empty
front
```

#### 실행결과 1

```py
1
2
2
0
1
2
-1
0
1
-1
0
3
```

<br>

### ⌨️ 문제 풀이

1.  `collections.deque` 를 쓰면 앞뒤 연산이 모두 빠르다.

2.  명령을 공백으로 나눠 **길이가 2면 push**, 아니면 나머지 명령으로 갈랐다.

    ```py
    if len(command) == 2:
        q.append(int(command[1]))
    ```

3.  `pop`·`front`·`back` 은 **비어 있는지 먼저 확인**하고 -1을 출력한다.

4.  `empty` 는 비었으면 1, 아니면 0이다. `size` 는 길이다.

5.  리스트로 구현하면 `pop(0)` 이 느리므로 덱을 쓰는 것이 맞다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

q = deque()

for i in range(int(stdin.readline())):
    command = list(stdin.readline().split())
    if len(command) == 2:
        q.append(int(command[1]))

    else:
        if command[0] == 'front':
            if not q:
                print(-1)
            else:
                print(q[0])

        elif command[0] == 'back':
            if not q:
                print(-1)
            else:
                print(q[-1])

        elif command[0] == 'empty':
            print(0) if q else print(1)

        elif command[0] == 'size':
            print(len(q))

        elif command[0] == 'pop':
            if not q:
                print(-1)
            else:
                print(q.popleft())
```

<br>

### 💾 느낀점

자료구조의 기본 연산을 그대로 옮기는 문제라, 비어 있을 때의 처리만 빠짐없이 적으면 끝났다.
명령을 길이로 구분하는 방식은 짧지만, 명령 이름으로 갈랐다면 더 읽기 쉬웠을 것 같다.
