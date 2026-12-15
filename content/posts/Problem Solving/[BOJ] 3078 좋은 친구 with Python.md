---
author: ["Jxun-h"]
title: "[BOJ] 3078 좋은 친구 with Python"
date: "2026-12-15 21:56:30+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "큐", "자료 구조", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/3078" target="_blank">BOJ 3078 좋은 친구</a>

<br>

### 💡 조건

1.  학생 N명이 줄을 서 있고, 각자의 **이름 길이**가 등수를 나타낸다.

2.  두 학생이 친구가 되려면 **이름 길이가 같고**, 줄에서의 **거리가 K 이하**여야 한다.

3.  친구 쌍의 수를 출력한다.

4.  **큐, 자료구조 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
4 2
IVA
IVO
ANA
TOM
```

#### 실행결과 1

```py
5
```

#### 예제 2

```py
6 3
CYNTHIA
LLOYD
STEVIE
KEVIN
MALCOLM
DABNEY
```

#### 실행결과 2

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  이름 길이는 20 이하이므로, **길이마다 큐를 하나씩** 둔다.

    ```py
    grade_q = [deque() for _ in range(21)]
    ```

2.  학생을 앞에서부터 보면서, 같은 길이의 큐에서 **거리가 K를 넘는 학생을 앞에서 버린다.**

    ```py
    while grade_q[v] and i - grade_q[v][0] > k:
        grade_q[v].popleft()
    ```

3.  남아 있는 학생 수가 곧 **지금 학생과 친구가 되는 쌍의 수**다.

4.  그 수를 더한 뒤 현재 학생을 큐에 넣는다.

5.  각 학생이 큐에 한 번 들어갔다 나오므로 전체가 한 번 훑는 것으로 끝난다.

6.  모든 쌍을 확인하면 제곱이 되는데, 거리 조건을 큐로 관리해 선형으로 줄였다.

<br>

### 🖥 소스 코드

```py
from collections import deque
from sys import stdin

n, k = map(int, stdin.readline().split())
grade = [len(stdin.readline().rstrip()) for x in range(n)]
grade_q = [deque() for _ in range(21)]
ans = 0

for i, v in enumerate(grade):
    while grade_q[v] and i - grade_q[v][0] > k:
        grade_q[v].popleft()
    
    if grade_q[v]:
        ans += len(grade_q[v])
    
    grade_q[v].append(i)

print(ans)
```

<br>

### 💾 느낀점

"거리 K 이내"라는 조건을 큐에서 오래된 것을 버리는 방식으로 옮기는 틀이 이 문제의 핵심이었다.
이름 길이가 20 이하라 큐를 길이별로 나눌 수 있다는 점도 함께 봐야 보이는 구조였다.
