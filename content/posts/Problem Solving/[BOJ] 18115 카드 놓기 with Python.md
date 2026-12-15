---
author: ["Jxun-h"]
title: "[BOJ] 18115 카드 놓기 with Python"
date: "2026-12-15 23:38:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "덱", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/18115" target="_blank">BOJ 18115 카드 놓기</a>

<br>

### 💡 조건

1.  카드 N장을 손에 들고, 기술 세 가지로 한 장씩 바닥에 내려놓는다.
    **1은 맨 위**, **2는 위에서 두 번째**, **3은 맨 아래** 카드를 내려놓는다.

2.  사용한 기술의 순서가 주어질 때, **바닥에 쌓인 카드의 순서**를 출력한다.

3.  **덱, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
1 1 1 1 1
```

#### 실행결과 1

```py
5 4 3 2 1
```

#### 예제 2

```py
5
2 3 3 2 1
```

#### 실행결과 2

```py
1 5 2 3 4
```

<br>

### ⌨️ 문제 풀이

1.  앞에서부터 따라가려면 손에 든 카드를 계속 뒤섞어야 해서 복잡하다.

2.  대신 **기술을 거꾸로 되짚으면**, 바닥에 쌓인 결과를 만들어 가는 방향이 된다.

    ```py
    data = d.pop()
    num = front.popleft()
    ```

3.  거꾸로 보면 기술 1은 **맨 앞에 넣기**, 2는 **두 번째에 넣기**, 3은 **맨 뒤에 넣기**가 된다.

    ```py
    if data == 1:
        ans.appendleft(num)
    elif data == 2:
        ans.insert(1, num)
    elif data == 3:
        ans.append(num)
    ```

4.  양쪽 끝에서 넣고 빼므로 **덱**이 맞는 자료구조다.

5.  정방향으로 흉내 내려 하면 카드가 매번 밀려 느려진다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
from collections import deque

n = int(stdin.readline())
d = list(map(int, stdin.readline().split()))
front, ans = deque(range(1, n + 1)), deque()

while d:
    data = d.pop()
    num = front.popleft()

    if data == 1:
        ans.appendleft(num)

    elif data == 2:
        ans.insert(1, num)

    elif data == 3:
        ans.append(num)

print(*ans)
```

<br>

### 💾 느낀점

순서를 거꾸로 되짚으면 복잡한 동작이 단순한 삽입으로 바뀌는 문제였다.
"앞에서 보면 어렵고 뒤에서 보면 쉬운" 경우가 있다는 걸 보여 주는 좋은 예였다.
