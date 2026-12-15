---
author: ["Jxun-h"]
title: "[BOJ] 1655 가운데를 말해요 with Python"
date: "2026-12-15 21:23:20+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/1655" target="_blank">BOJ 1655 가운데를 말해요</a>

<br>

### 💡 조건

1.  수가 하나씩 주어질 때마다 **지금까지 수의 중간값**을 출력한다.

2.  개수가 짝수면 **가운데 두 수 중 작은 쪽**을 출력한다.

3.  N은 100,000 이하다.

4.  **우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
7
1
5
2
10
-99
7
5
```

#### 실행결과 1

```py
1
1
2
2
2
2
5
```

<br>

### ⌨️ 문제 풀이

1.  매번 정렬하면 너무 느리다.
    대신 **최대 힙과 최소 힙 두 개**로 수를 절반씩 나눠 들고 있는다.

2.  왼쪽(작은 수들)은 **최대 힙**, 오른쪽(큰 수들)은 **최소 힙**에 넣는다.
    그러면 중간값은 항상 왼쪽 힙의 꼭대기다.

3.  두 힙의 크기를 같게 유지하려고, **개수가 같으면 왼쪽에, 다르면 오른쪽에** 넣는다.

    ```py
    if len(q[0]) == len(q[1]):
        heapq.heappush(q[0], (-data, data))
    else:
        heapq.heappush(q[1], (data, data))
    ```

4.  넣은 뒤 **왼쪽 꼭대기가 오른쪽 꼭대기보다 크면** 둘을 바꿔 순서를 바로잡는다.

5.  파이썬의 `heapq` 는 최소 힙뿐이라, 최대 힙은 **부호를 뒤집어** 넣는 방식으로 만들었다.

6.  짝수일 때 작은 쪽을 말해야 한다는 조건이 왼쪽 힙을 먼저 채우는 이유다.

<br>

### 🖥 소스 코드

```py
from sys import stdin
import heapq

q = [[], []]
answer = []
for i in range(int(stdin.readline())):
    data = int(stdin.readline())
    if len(q[0]) == len(q[1]):
        heapq.heappush(q[0], (-data, data))

    else:
        heapq.heappush(q[1], (data, data))

    if q[1] and q[0][0][1] > q[1][0][0]:
        min_value = heapq.heappop(q[1])[0]
        max_value = heapq.heappop(q[0])[1]
        heapq.heappush(q[0], (-min_value, min_value))
        heapq.heappush(q[1], (max_value, max_value))

    answer.append(q[0][0][1])

for j in answer:
    print(j)
```

<br>

### 💾 느낀점

중간값을 유지하는 문제는 힙 두 개로 나눠 드는 틀이 거의 정해져 있어서, 그 구조를 익히는 데 좋았다.
파이썬에 최대 힙이 없어 부호를 뒤집는 요령도 여기서 자연스럽게 쓰게 된다.
