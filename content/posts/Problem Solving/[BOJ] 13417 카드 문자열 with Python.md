---
author: ["Jxun-h"]
title: "[BOJ] 13417 카드 문자열 with Python"
date: "2026-12-08 19:26:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "덱", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13417" target="_blank">BOJ 13417 카드 문자열</a>

<br>

### 💡 조건

1.  카드를 **가장 왼쪽부터 차례대로** 한 장씩 가져온다.

2.  가져온 카드는 앞에 놓인 카드들의 **가장 왼쪽 또는 가장 오른쪽**에 놓는다.
    첫 카드는 그냥 앞에 놓는다.

3.  다 놓은 뒤 이어 붙인 문자열 중 **사전 순으로 가장 빠른 것**을 출력한다.

4.  테스트 케이스가 T개 주어지고, N은 1,000 이하이며 알파벳 대문자만 나온다.

5.  **그리디 알고리즘, 덱 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
3
M K U
5
A S D F G
7
B A C A B A C
```

#### 실행결과 1

```py
KMU
ASDFG
AAABCBC
```

<br>

### ⌨️ 문제 풀이

1.  사전 순 비교는 **앞쪽 글자가 전부**다. 그래서 새 카드는 지금 맨 앞 글자와만 비교하면 된다.

2.  새 글자가 맨 앞 글자보다 **작거나 같으면 왼쪽**(`appendleft`), **크면 오른쪽**(`append`)이다.
    작으면 당연히 앞으로 보내야 하고, 같을 때도 앞에 두는 쪽이 손해가 아니다.

    ```py
    if q[0] >= data:
        q.appendleft(data)

    else:
        q.append(data)
    ```

3.  양쪽 끝에 넣고 빼야 하므로 `deque` 를 썼다. 리스트의 `insert(0, x)` 와 달리 O(1)이다.

4.  카드를 왼쪽부터 꺼내 쓰려고 입력을 `reverse()` 해 두고 `pop()` 으로 뽑았다.

5.  출력은 `''.join(q)` 로 덱을 그대로 이어 붙이면 된다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

for _ in range(int(stdin.readline())):
    n = int(stdin.readline())
    s = stdin.readline().split()
    s.reverse()

    q = deque()
    while s:
        if not q:
            q.append(s.pop())
            continue

        data = s.pop()
        if len(q) == 1:
            if q[-1] >= data:
                q.appendleft(data)
            else:
                q.append(data)

        else:
            if q[0] >= data:
                q.appendleft(data)

            else:
                q.append(data)

    print(''.join(q))
```

<br>

### 💾 느낀점

덱을 쓰는 이유가 명확한 문제였다. 양쪽에 넣는 연산이 그대로 문제의 규칙이다.
같은 글자일 때 어느 쪽에 넣을지가 유일한 고민거리였다.
