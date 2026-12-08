---
author: ["Jxun-h"]
title: "[BOJ] 11000 강의실 배정 with Python"
date: "2026-12-08 16:30:00+09:00"
description: ""
summary: ""
tags: ["자료구조", "PS", "그리디 알고리즘", "정렬", "우선순위 큐", "백준", "BOJ"]
categories: ["Algorithm"]
series: ["BOJ"]
ShowToc: false
---

<br>

## 📌 <a href="https://www.acmicpc.net/problem/11000" target="_blank">BOJ 11000 강의실 배정</a>

<br>

### 💡 조건

1.  Si에 시작해서 Ti에 끝나는 N개의 수업이 주어진다.

2.  **최소의 강의실**을 사용해 모든 수업을 할 수 있게 한다.

3.  수업이 끝난 직후에 다음 수업을 시작할 수 있다. 즉 **Ti ≤ Sj 이면 같은 강의실**을 쓸 수 있다.

4.  N은 200,000 이하이고, 0 ≤ Si < Ti ≤ 10^9 이다.

5.  **그리디 알고리즘, 정렬, 우선순위 큐 유형의 문제**

<br>

### 🔖 예제 및 실행결과

#### 예제 1

```py
3
1 3
2 4
3 5
```

#### 실행결과 1

```py
2
```

<br>

### ⌨️ 문제 풀이

1.  수업을 **시작 시간 순서로** 정렬해 두고 하나씩 배정한다.

2.  새 수업을 넣을 때 확인할 것은 **가장 빨리 끝나는 강의실** 하나뿐이다.
    거기가 안 되면 다른 강의실은 더 늦게 끝나므로 볼 필요가 없다.

3.  그래서 강의실의 종료 시각만 최소 힙 `room` 에 담는다. `room[0]` 이 가장 빨리 비는 강의실이다.

    ```py
    for i in range(1, n):
        if q[i][0] < room[0]:
            heapq.heappush(room, q[i][1])
        else:
            heapq.heappop(room)
            heapq.heappush(room, q[i][1])
    ```

4.  시작 시각이 `room[0]` 보다 **빠르면** 겹치는 것이므로 강의실을 하나 늘린다(push).
    그렇지 않으면 그 강의실을 비우고(pop) 새 종료 시각을 넣는다.

5.  `Ti ≤ Sj` 면 이어서 쓸 수 있으므로 비교가 `<` 이어야 한다.
    `<=` 로 두면 딱 붙어 있는 수업에 강의실을 하나 더 쓰게 된다.

6.  끝나면 힙에 남아 있는 개수가 곧 강의실 수다.

<br>

### 🖥 소스 코드

```py
import heapq
n = int(input())

q = []

for i in range(n):
    start, end = map(int, input().split())
    q.append([start, end])

q.sort()

room = []
heapq.heappush(room, q[0][1])

for i in range(1, n):
    if q[i][0] < room[0]: 
        heapq.heappush(room, q[i][1])
    else:
        heapq.heappop(room)
        heapq.heappush(room, q[i][1])

print(len(room))
```

<br>

### 💾 느낀점

강의실마다 무슨 수업이 들어 있는지는 전혀 필요 없고 **언제 비는지**만 있으면 되는 문제였다.
들고 있어야 할 정보를 줄이고 나니 힙 하나로 끝났다.
