---
author: ["Jxun-h"]
title: "[BOJ] 13133 Aurora Princess with Python"
date: "2026-12-18 11:54:05+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "구현", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/13133" target="_blank">BOJ 13133 Aurora Princess</a>

<br>

### 💡 조건

1.  사람 수 **N** (2 ≤ N ≤ 500)과 각 사람 `1..N` 의 어머니·아버지 번호가 주어진다. (`0` 은 행방불명)

2.  사건에 휘말려 사망하거나 미국에 간 **M명** (0 ≤ M ≤ N)의 번호가 주어질 때, **본인과 어머니·아버지가 모두 한국에서 살아있는 행복한 사람의 수**를 출력한다.

3.  **구현 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
17
0 0
0 0
0 0
2 1
0 0
2 1
0 0
2 1
2 1
0 0
0 0
0 0
0 0
0 0
14 0
14 0
14 0
11
1 2 3 4 5 6 7 8 13 14 17
```

#### 실행결과 1

```py
0
```

<br>

### ⌨️ 문제 풀이

1.  모두 행복하다고 가정한 배열 `happy = [1] * (n + 1)` (단 `happy[0] = 0`)과, 각 부모에 연결된 자식 목록을 담는 `p_c` 를 만든다.

2.  각 사람 `i` 의 부모 `a, b` 를 읽을 때 둘 중 하나라도 행방불명(`0`)이면 즉시 `happy[i] = 0` 으로 표시하고, 아니면 `p_c[a][0]` 과 `p_c[b][1]` 에 자식 `i` 를 기록한다.

    ```py
    for i in range(1, n + 1):
        a, b = map(int, stdin.readline().split())
        if a == 0 or b == 0:
            happy[i] = 0
        else:
            p_c[a][0].append(i)
            p_c[b][1].append(i)
    ```

3.  사건에 휘말린 인원 `m > 0` 이면 해당 번호 `i` 들을 순회하며 본인 `happy[i] = 0` 과, `p_c[i]` 에 연결된 모든 자식 `j` 의 `happy[j] = 0` 을 처리한다.

4.  최종적으로 남아 있는 `happy.count(1)` 을 출력한다.

<br>

### 🖥 소스 코드

```py
from sys import stdin

n = int(stdin.readline())
happy = [1 for _ in range(n + 1)]
happy[0] = 0 
p_c = [[[], []] for _ in range(n + 1)]

for i in range(1, n + 1):
    a, b = map(int, stdin.readline().split())
    if a == 0 or b == 0:
        happy[i] = 0
    else:
        p_c[a][0].append(i)
        p_c[b][1].append(i)

m = int(stdin.readline())
if m > 0:
    arr = list(map(int, stdin.readline().split()))
    for i in arr:
        happy[i] = 0 
        for fm in p_c[i]:
            for j in fm:
                happy[j] = 0

print(happy.count(1))
```

<br>

### 💾 느낀점

부모가 행방불명이거나 사건에 휘말리면 그 자식까지 행복하지 않게 되는 관계를 역방향(부모 → 자식) 목록 `p_c` 로 정리해 풀었다.
`m == 0` 인 경우 입력 줄이 비어 있을 수 있어 `if m > 0:` 분기로 안전하게 처리했다.
