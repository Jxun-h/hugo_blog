---
author: ["Jxun-h"]
title: "[BOJ] 6549 히스토그램에서 가장 큰 직사각형 with Python"
date: "2026-12-15 22:10:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "분할 정복", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/6549" target="_blank">BOJ 6549 히스토그램에서 가장 큰 직사각형</a>

<br>

### 💡 조건

1.  히스토그램에서 **가장 넓은 직사각형**의 넓이를 구한다.

2.  직사각형의 밑변은 히스토그램의 아랫변에 평행하다.

3.  0이 주어지면 입력이 끝난다.

4.  **스택, 분할 정복 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7 2 1 4 5 1 3 3
4 1000 1000 1000 1000
0
```

#### 실행결과 1

```py
8
4000
```

<br>

### ⌨️ 문제 풀이

1.  1725(히스토그램)와 같은 문제이고, 입력 형식과 범위만 다르다.

2.  **스택에 인덱스를 쌓아 두고**, 더 낮은 막대를 만나면 꺼내며 넓이를 계산한다.

    ```py
    while len(q) != 0 and data[q[-1]] > data[i]:
        temp = q.pop()
    ```

3.  꺼낸 막대가 뻗을 수 있는 **너비**는 스택에 남아 있는 바로 아래 인덱스와 현재 위치로 정해진다.

    ```py
    if len(q) == 0:
        w = i
    else:
        w = i - q[-1] - 1
    ```

4.  스택이 비면 **왼쪽 끝까지** 뻗을 수 있다는 뜻이라 너비가 현재 위치가 된다.

5.  마지막에 남은 막대들도 같은 방식으로 처리한다.

6.  각 막대가 한 번씩 들어갔다 나오므로 한 번 훑는 것으로 끝난다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

while 1:
    data = list(map(int, stdin.readline().split()))
    n = data.pop(0)
    if n == 0:
        break

    q = []
    ans = 0

    for i in range(n):
        while len(q) != 0 and data[q[-1]] > data[i]:
            temp = q.pop()

            if len(q) == 0:
                w = i

            else:
                w = i -  q[-1] - 1

            ans = max(ans, w * data[temp])
        q.append(i)

    while len(q) != 0:
        temp = q.pop()

        if len(q) == 0:
            w = n
        else:
            w = n - q[-1] - 1

        ans = max(ans, w * data[temp])

    print(ans)
```

<br>

### 💾 느낀점

1725와 같은 내용이지만 인덱스를 쌓는 방식이라 너비를 계산하는 식이 조금 달랐다.
스택이 비었을 때 왼쪽 끝까지 뻗는다는 점을 놓치면 가장 큰 직사각형을 놓치게 된다.
