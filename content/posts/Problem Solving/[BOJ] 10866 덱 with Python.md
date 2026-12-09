---
author: ["Jxun-h"]
title: "[BOJ] 10866 덱 with Python"
date: "2026-12-09 11:17:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10866" target="_blank">BOJ 10866 덱</a>

<br>

### 💡 조건

1.  정수를 저장하는 **덱(Deque)** 을 구현한다.

2.  명령은 `push_front X`, `push_back X`, `pop_front`, `pop_back`,
    `size`, `empty`, `front`, `back` 여덟 가지다.

3.  `pop_front`·`pop_back`·`front`·`back` 은 덱이 비어 있으면 **-1** 을 출력한다.

4.  1 ≤ N ≤ 10,000 이다.

5.  **구현, 덱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
15
push_back 1
push_front 2
front
back
size
empty
pop_front
pop_back
pop_front
size
empty
pop_back
push_front 3
empty
front
```

#### 실행결과 1

```py
2
1
2
0
2
1
-1
0
1
-1
0
3
```

#### 예제 2

```py
22
front
back
pop_front
pop_back
push_front 1
front
pop_back
push_back 2
back
pop_front
push_front 10
push_front 333
front
back
pop_back
pop_back
push_back 20
push_back 1234
front
back
pop_back
pop_back
```

#### 실행결과 2

```py
-1
-1
-1
-1
1
1
2
2
333
10
10
333
20
1234
1234
20
```

<br>

### ⌨️ 문제 풀이

1.  `collections` 의 `deque` 가 **앞뒤 양쪽에서 넣고 빼는** 연산을 모두 제공한다.
    리스트로 앞쪽을 다루면 느리지만 덱은 양쪽이 빠르다.

2.  명령을 `split()` 했을 때 **조각이 두 개면 넣는 명령**이다.
    그중 어느 쪽에 넣을지만 가르면 된다.

    ```py
    if command[0] == 'push_back':
        q.append(int(command[1]))
    else:
        q.appendleft(int(command[1]))
    ```

3.  조각이 하나면 나머지 여섯 명령이다. 이름을 그대로 비교한다.

4.  비어 있을 때 -1 을 내는 명령이 네 개라, **조건식 형태**로 한 줄씩 적었다.

    ```py
    print(-1) if not q else print(q.popleft())
    ```

5.  `front` 와 `back` 은 빼지 않고 보기만 하므로 `q[0]` 과 `q[-1]` 을 쓴다.

6.  `empty` 는 덱이 비어 있으면 1, 아니면 0이므로 참·거짓을 뒤집어 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

q = deque()
n = int(stdin.readline())

for _ in range(n):
    command = list(stdin.readline().split())
    if len(command) == 2:
        if command[0] == 'push_back':
            q.append(int(command[1]))

        else:
            q.appendleft(int(command[1]))

    else:
        if command[0] == 'pop_front':
            print(-1) if not q else print(q.popleft())

        if command[0] == 'pop_back':
            print(-1) if not q else print(q.pop())

        if command[0] == 'size':
            print(len(q))

        if command[0] == 'empty':
            print(1) if not q else print(0)

        if command[0] == 'front':
            print(-1) if not q else print(q[0])

        if command[0] == 'back':
            print(-1) if not q else print(q[-1])
```

<br>

### 💾 느낀점

스택 문제와 구조가 거의 같고, 바뀐 것은 **양쪽을 모두 쓴다**는 점뿐이었다.
자료구조를 직접 만들지 않아도 되는 대신, 표준 라이브러리에 어떤 연산이 있는지 아는 것이 풀이가 된다.
