---
author: ["Jxun-h"]
title: "[BOJ] 10828 스택 with Python"
date: "2026-12-09 11:12:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/10828" target="_blank">BOJ 10828 스택</a>

<br>

### 💡 조건

1.  정수를 저장하는 **스택**을 구현한다.

2.  명령은 `push X`, `pop`, `size`, `empty`, `top` 다섯 가지다.

3.  `pop` 과 `top` 은 스택이 비어 있으면 **-1** 을 출력한다.

4.  `empty` 는 비어 있으면 1, 아니면 0을 출력한다.

5.  1 ≤ N ≤ 10,000 이다.

6.  **구현, 스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
14
push 1
push 2
top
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
top
```

#### 실행결과 1

```py
2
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
7
pop
top
push 123
top
pop
top
pop
```

#### 실행결과 2

```py
-1
-1
123
123
-1
-1
```

<br>

### ⌨️ 문제 풀이

1.  파이썬 리스트가 `append` 와 `pop` 으로 **그대로 스택**이 된다.
    따로 클래스를 만들 필요가 없다.

2.  명령을 `split()` 하면 `push` 만 조각이 두 개고 나머지는 하나다.
    그래서 **조각 수로 push 인지 아닌지를 가른다.**

    ```py
    k = list(stdin.readline().split())
    if len(k) == 1:
        ...
    else:
        stack.append(k[1])
    ```

3.  `pop` 과 `top` 은 비어 있을 때를 먼저 확인해야 한다.
    빈 리스트에서 `pop()` 이나 `[-1]` 을 하면 오류가 난다.

    ```py
    if stack:
        print(stack.pop())
    else:
        print(-1)
    ```

4.  `size` 는 `len`, `empty` 는 리스트가 참인지로 판단한다.
    빈 리스트는 거짓이므로 조건문에 그대로 쓸 수 있다.

5.  값을 정수로 바꾸지 않고 **문자열 그대로** 넣고 출력했다.
    계산을 하지 않고 그대로 돌려주기만 하므로 결과가 같다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

stack = []

for i in range(int(stdin.readline())):
    k = list(stdin.readline().split())
    if len(k) == 1:
        if k[0] == 'top':
            if stack:
                print(stack[-1])
            else:
                print(-1)
        elif k[0] == 'size':
            print(len(stack))

        elif k[0] == 'empty':
            if stack:
                print(0)
            else:
                print(1)
        elif k[0] == 'pop':
            if stack:
                print(stack.pop())
            else:
                print(-1)
    else:
        stack.append(k[1])
```

<br>

### 💾 느낀점

자료구조를 직접 만드는 문제처럼 보이지만, 실제로는 **명령을 어떻게 가르느냐**가 코드의 모양을 정했다.
조각 수로 구분하는 방식이 명령 이름을 일일이 비교하는 것보다 분기를 줄여 줬다.
