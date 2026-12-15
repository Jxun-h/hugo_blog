---
author: ["Jxun-h"]
title: "[BOJ] 12789 도키도키 간식드리미 with Python"
date: "2026-12-15 22:22:10+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "스택", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/12789" target="_blank">BOJ 12789 도키도키 간식드리미</a>

<br>

### 💡 조건

1.  사람들이 번호표를 들고 한 줄로 서 있는데 **순서가 뒤섞여** 있다.

2.  대기열 옆에 **1열 공간**이 있어, 맨 앞 사람을 그쪽으로 보낼 수 있다. 되돌아올 수는 없다.

3.  번호 순서대로 모두 통과할 수 있으면 `Nice`, 아니면 `Sad` 를 출력한다.

4.  **스택 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
5
5 4 1 3 2
```

#### 실행결과 1

```py
Nice
```

<br>

### ⌨️ 문제 풀이

1.  옆 공간은 **나중에 들어간 사람이 먼저 나오는** 구조이므로 **스택**이다.

2.  번호를 1부터 차례로 확인하며,
    스택 꼭대기가 그 번호면 꺼내고, 아니면 대기열에서 **그 번호가 나올 때까지** 스택에 밀어 넣는다.

    ```py
    if a[-1] == i:
        a.pop()
        continue
    ```

3.  대기열이 비었는데도 번호를 찾지 못하면 더 이상 방법이 없다.

4.  끝났을 때 **스택이 비어 있으면** 모두 통과한 것이다.

5.  1874(스택 수열)와 같은 구조이고, 입력이 수열이 아니라 대기열이라는 점만 다르다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
a = []
b = list(map(int, stdin.readline().split()))[::-1]

for i in range(1, n + 1):
    if a:
        if a[-1] == i:
            a.pop()
            continue

    while b:
        if b[-1] != i:
            a.append(b.pop())

        else:
            b.pop()
            break

print("Nice" if len(a) < 1 else "Sad")
```

<br>

### 💾 느낀점

"옆 공간"이 스택이라는 것만 알아차리면 1874와 같은 문제가 된다.
되돌아올 수 없다는 조건이 곧 후입선출이라는 점이 문제의 그림에 그대로 그려져 있었다.
